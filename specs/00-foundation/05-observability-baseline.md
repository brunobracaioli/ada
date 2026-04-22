# SPEC-FND-05: Observability Baseline

**ID**: SPEC-FND-05
**Status**: Draft
**Versão**: 0.1.0-draft
**Autor**: Bruno Bracaioli / B2 Tech
**Data**: 2026-04-22
**Master refs**: SPEC-ada-v1.3 §11 inteiro, §10.4 (auditoria)
**Depends on**: SPEC-FND-01, SPEC-FND-03 (Sentry DSN, log level)
**Blocks**: todos os contextos (dependem de logging estruturado)

---

## 1. Propósito

Estabelecer o substrato de observabilidade antes de qualquer código de domínio: logging estruturado (loguru → JSON com campos obrigatórios), Sentry para exceções, hooks de métricas para Cloud Monitoring, e um decorator `@with_run_context` que injeta `run_id`, `symbol`, `context` automaticamente em todo log do escopo. Sem isso, debug em produção é cego — o ciclo dispara a cada 15min, você não vai rodar com debugger attached.

Outcome: `logger.info("fetching_candles", symbol="BTCUSDT", count=70)` produz linha JSON em Cloud Logging com todos os campos obrigatórios + qualquer extra passado; exception não tratada vira Sentry event com contexto rico.

---

## 2. Escopo

### 2.1 Dentro do escopo

- `src/ada/infrastructure/observability/logging.py` — configuração loguru com sink JSON + enrichment de campos obrigatórios.
- `src/ada/infrastructure/observability/sentry.py` — init por ambiente, `before_send` para scrubbing.
- `src/ada/infrastructure/observability/metrics.py` — helpers tipados para counters/gauges/histograms (Cloud Monitoring via OpenCensus/OpenTelemetry ou push HTTP custom).
- `src/ada/infrastructure/observability/context.py` — contextvar `RunContext` com `run_id`, `symbol`, `context` (market_data|signal|risk|execution|reporting).
- Decorator `@with_run_context(context="...")` e helper `bind_symbol(symbol)`.
- Formatter que mascara valores sensíveis (API keys, DB URLs) nos logs.
- Docs em `docs/observability.md`: como consultar em Cloud Logging, como ver traces no Sentry.

### 2.2 Fora do escopo

- Alertas em Cloud Monitoring (configuração de policies) → SPEC-OPS-02 (Onda B).
- Grafana Cloud dashboards → SPEC-LIV-02 (Onda B).
- OpenTelemetry distributed tracing (spans cross-service) — fora do MVP (single-service).
- Log retention policy config — Terraform (SPEC-OPS-01).

---

## 3. Contratos e interfaces

### 3.1 Logger configurado

```python
# src/ada/infrastructure/observability/logging.py
from loguru import logger

def configure_logging() -> None:
    """Chamado na inicialização de qualquer entrypoint."""
    logger.remove()  # remove default
    logger.add(
        sys.stdout,
        serialize=True,  # JSON
        level=settings.log_level,
        filter=_enrich_record,
        format="{message}",  # Cloud Logging ignora, vai pelo serialize
    )
    logger.add(_sentry_breadcrumb_sink, level="INFO")  # breadcrumbs para Sentry
```

### 3.2 Campos obrigatórios em todo log

Enriquecidos via filter `_enrich_record`:

| Campo | Tipo | Fonte | Obrigatório |
|-------|------|-------|-------------|
| `timestamp` | ISO 8601 UTC | loguru built-in | sim |
| `level` | `DEBUG|INFO|WARNING|ERROR|CRITICAL` | loguru | sim |
| `message` | string | loguru | sim |
| `run_id` | UUID str | contextvar | sim quando dentro de ciclo |
| `symbol` | string | contextvar | sim quando aplicável |
| `context` | `market_data\|signal\|risk\|execution\|reporting` | contextvar | sim quando aplicável |
| `environment` | `dev\|staging\|prod` | settings | sim |
| `service` | `"ada-trader"` | const | sim |
| `version` | `__version__` | const | sim |

Campos extras passados via `logger.info("msg", **extras)` vão para `extras.*` no JSON.

### 3.3 Contextvar

```python
# src/ada/infrastructure/observability/context.py
from contextvars import ContextVar
from pydantic import BaseModel

class RunContext(BaseModel):
    run_id: str | None = None
    symbol: str | None = None
    context: str | None = None  # market_data, signal, risk, execution, reporting

_ctx: ContextVar[RunContext] = ContextVar("run_context", default=RunContext())

def current_context() -> RunContext: return _ctx.get()
def set_run_id(run_id: str) -> None: ...
def bind_symbol(symbol: str) -> ContextManager: ...  # restores on exit
```

### 3.4 Decorator

```python
# src/ada/infrastructure/observability/decorators.py
def with_run_context(context: str):
    """Marca função como executando em um bounded context.
    Uso:
        @with_run_context(context="market_data")
        async def fetch_candles(...): ...
    """
```

### 3.5 Sentry init

```python
# src/ada/infrastructure/observability/sentry.py
import sentry_sdk
from sentry_sdk.integrations.loguru import LoguruIntegration

def init_sentry() -> None:
    dsn = settings.resolve_sentry_dsn()
    if not dsn:
        return  # dev sem Sentry configurado é OK
    sentry_sdk.init(
        dsn=dsn,
        environment=settings.environment.value,
        release=f"ada-trader@{__version__}",
        traces_sample_rate=0.1,
        send_default_pii=False,
        before_send=_scrub_pii,
        integrations=[LoguruIntegration()],
    )
```

### 3.6 Métricas (§11.2 da master)

Counter/gauge/histogram tipados:

```python
# src/ada/infrastructure/observability/metrics.py
class Metrics:
    trading_cycle_duration_seconds: Histogram
    signals_generated_total: Counter  # labels: symbol, type
    orders_submitted_total: Counter   # labels: symbol, side
    orders_failed_total: Counter      # labels: symbol, error_type
    open_positions_count: Gauge       # labels: symbol
    daily_pnl_usdt: Gauge

metrics: Metrics  # singleton
```

Backend inicial: **Cloud Monitoring via OpenTelemetry push** (ou `google-cloud-monitoring` direto) — avaliar OQ-02.

---

## 4. Comportamento

### 4.1 Invariantes

- [ ] Toda linha de log emitida pelo processo contém os campos obrigatórios (§3.2).
- [ ] Nenhum log contém valores de secrets (API keys, DB URLs, tokens). Scrubbing obrigatório.
- [ ] `run_id` gerado uma vez por ciclo no entrypoint, propagado via contextvar por todo o fluxo.
- [ ] Exceção não tratada → Sentry event + log CRITICAL + exit code ≠ 0.
- [ ] Sentry `send_default_pii=False` — nunca enviamos dados de usuário (irrelevante no MVP; boa prática).
- [ ] Logs em `level < INFO` suprimidos em prod (configurável via `LOG_LEVEL`).

### 4.2 Fluxo de um ciclo com observability

```python
# entrypoints/cloud_run_job.py (SPEC-ORC-01 detalha)
run_id = str(uuid4())
set_run_id(run_id)

configure_logging()
init_sentry()

try:
    await TradingCycle().run(run_id)
except Exception:
    logger.exception("cycle_failed")
    sentry_sdk.capture_exception()
    sys.exit(1)
```

Dentro de `market_data.fetcher`:
```python
@with_run_context(context="market_data")
async def fetch_candles(symbol: str, n: int) -> list[Candle]:
    with bind_symbol(symbol):
        logger.info("fetching_candles", count=n)
        # ... logs internos herdam symbol + context automaticamente
```

### 4.3 Scrubbing

Lista de patterns para mascarar:
- Valores de qualquer env que termina em `_SECRET` ou `_KEY`.
- Strings que matcham `sk-[a-zA-Z0-9]{20,}` (secret patterns).
- URLs com `postgres://`, `redis://`, `rediss://` — mascarar query string e password.

Implementação: `before_send` do Sentry + filter do loguru.

---

## 5. Dados

Sem persistência. Logs vão para stdout → Cloud Logging auto-ingest.

### 5.1 Estrutura JSON de log (exemplo)

```json
{
  "timestamp": "2026-04-22T14:30:00.123Z",
  "level": "INFO",
  "message": "signal_generated",
  "run_id": "a1b2c3d4-...",
  "symbol": "BTCUSDT",
  "context": "signal",
  "environment": "prod",
  "service": "ada-trader",
  "version": "0.1.0",
  "extras": {
    "signal_type": "enter_long",
    "signal_strength": "strong",
    "price_zscore": -2.3,
    "volume_zscore": 1.8
  }
}
```

---

## 6. Edge cases e modos de falha

| Cenário | Comportamento esperado | Observabilidade |
|---------|------------------------|-----------------|
| Sentry DSN inválido | Init silently no-op, log WARN (não quebra processo) | stdout |
| Cloud Logging rate limit | loguru bufferiza e descarta linhas antigas ao invés de bloquear | métrica `logs_dropped_total` |
| Contextvar não setado (ex: script standalone) | Campos `run_id`, `symbol`, `context` ficam null; log ainda válido | N/A |
| Exceção dentro de `before_send` | Sentry SDK swallows e continua; não quebra fluxo | — |
| Log payload gigante (ex: candles list) | Truncar em 8KB por entry; loguru tem `max_size` | — |

---

## 7. Critérios de aceitação

- [ ] `configure_logging()` produz JSON parseável em stdout.
- [ ] `logger.info("x", a=1)` resulta em JSON com campo `extras.a == 1`.
- [ ] Dentro de `set_run_id(...)` + `bind_symbol(...)`, logs contêm ambos os campos.
- [ ] Raise exception dentro de try/except chamando `capture_exception()` → Sentry recebe event com breadcrumbs (verificado manual em staging).
- [ ] Secret presente em env mas **nunca** aparece em nenhum log (unit test automatizado).
- [ ] `mypy --strict src/ada/infrastructure/observability/` = 0 erros.
- [ ] `pytest tests/unit/observability/` passa 100%.
- [ ] Decorator `@with_run_context` restaura contextvar ao sair do escopo (não vaza entre funções).

---

## 8. Plano de testes

### 8.1 Unit

- `test_logger_produces_json_with_required_fields`
- `test_contextvar_enriches_log`
- `test_contextvar_restores_on_exit`
- `test_scrubbing_masks_secrets_in_logs`
- `test_scrubbing_masks_secrets_in_sentry_before_send`
- `test_sentry_init_with_no_dsn_is_noop`
- `test_decorator_sets_and_unsets_context`
- `test_log_without_run_id_outside_cycle`

### 8.2 Integration

- `test_real_loguru_sink_to_stringio`: captura stdout, valida parsing JSON + campos.

### 8.3 Property-based

- `test_random_extras_preserved`: hypothesis gera dicts arbitrários de extras, verify presença em JSON.

### 8.4 E2E

- Log emit em staging → aparece em Cloud Logging em <30s (manual em SPEC-OPS-02).

---

## 9. Notas de implementação

### 9.1 Arquivos a criar

- `src/ada/infrastructure/observability/__init__.py`
- `src/ada/infrastructure/observability/logging.py`
- `src/ada/infrastructure/observability/sentry.py`
- `src/ada/infrastructure/observability/metrics.py`
- `src/ada/infrastructure/observability/context.py`
- `src/ada/infrastructure/observability/decorators.py`
- `src/ada/infrastructure/observability/scrubbing.py`
- `tests/unit/infrastructure/observability/test_*.py`
- `docs/observability.md`

### 9.2 Padrões a seguir

- **Loguru `bind()`** não usar em cross-async-boundary — usar contextvar para propagação segura.
- **Log de exceções via `logger.exception(...)`** (auto-injeta traceback); não usar `logger.error` + `traceback.format_exc()` manual.
- **Nome de evento em snake_case**: `"candles_fetched"`, não `"Candles Fetched"`. Facilita queries.
- **Extras como kwargs**, não string interpolation: `logger.info("msg", count=5)`, não `f"msg count={count}"`.
- **Níveis semânticos**:
  - DEBUG: detalhe implementação
  - INFO: eventos normais de fluxo
  - WARNING: condição inesperada mas recuperável
  - ERROR: falha que afeta este ciclo/request
  - CRITICAL: estado do sistema comprometido

### 9.3 Anti-padrões e pitfalls

- **Nunca logar o próprio `settings` object** sem `public_dict()` — vaza secrets.
- **Não usar `print()`** em código de produção; sempre logger.
- **Não instanciar `logger` em cada módulo** — é singleton do loguru.
- **Não esquecer contextvar reset** em finally — garantido pelo context manager `bind_symbol`.
- **Não capturar exception silently** — sempre ao menos log + re-raise ou graceful degrade explícito.

### 9.4 Dependências

Já declaradas em SPEC-FND-01: `loguru`, `sentry-sdk`. Para métricas: avaliar OQ-02.

---

## 10. Open questions

- **OQ-01**: Métricas em **OpenTelemetry → Cloud Monitoring** ou **google-cloud-monitoring SDK direto** ou **StatsD/Prometheus exporter**? Proposta: OpenTelemetry (standard, evolui bem; há ADR implícito no master §11.2).
- **OQ-02**: Log sampling em prod (para reduzir volume e custo)? Proposta: sampling DEBUG=0%, INFO=100%, WARN+ERR+CRIT=100%.
- **OQ-03**: Breadcrumbs do Sentry capturam logs INFO ou só WARNING+? Proposta: INFO+ (contexto rico para debug post-mortem).
- **OQ-04**: Trace sample rate Sentry = 0.1 (10%)? Proposta: **0.1** (custo baixo, amostra representativa).
- **OQ-05**: PII scrubbing — lista pré-definida vs regex genérico? Proposta: ambos (lista de env names mascaradas por name; regex para tokens/UUIDs em valores).

---

## 11. Changelog

| Versão | Data | Autor | Mudança |
|--------|------|-------|---------|
| 0.1.0-draft | 2026-04-22 | Bruno / Claude | Criação inicial da spec |
