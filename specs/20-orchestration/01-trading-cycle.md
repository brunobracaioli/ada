# SPEC-ORC-01: Trading Cycle (Use Case Principal)

**ID**: SPEC-ORC-01
**Status**: Draft
**Versão**: 0.1.0-draft
**Autor**: Bruno Bracaioli / B2 Tech
**Data**: 2026-04-22
**Master refs**: SPEC-ada-v1.3 §7 inteiro, §3.3 (`application/trading_cycle.py`, `entrypoints/`), §11 (observability), §14.2 (feature flags)
**Depends on**: SPEC-FND-01..05, SPEC-CTX-01..05 (todos os contextos)
**Blocks**: SPEC-ORC-02, SPEC-PAP-01, SPEC-LIV-02

---

## 1. Propósito

Use case principal da aplicação: orquestra o fluxo completo da §7 da master. Dispara a cada 15min (Cloud Scheduler → Cloud Run Job em prod; APScheduler em local), executa com lock global (evita overlap), itera sobre os 3 symbols, aplica pipeline `fetch → signal → risk → execute → persist → report`. É a única camada que "conhece" todos os bounded contexts; cada contexto em isolamento não conhece os outros.

Outcome: `await TradingCycle(deps).run(run_id)` executa um ciclo completo, deterministicamente, com idempotência garantida (mesmo run_id em mesmo candle → mesmo resultado). Exit code 0 em sucesso (inclusive quando lock não adquirido); exit code 1 em falha fatal; Sentry captura exceções não tratadas.

Também define os **entrypoints** (`cloud_run_job.py`, `local_worker.py`, `cli.py`) — a "ponta" da pirâmide hexagonal.

---

## 2. Escopo

### 2.1 Dentro do escopo

- `src/ada/application/trading_cycle.py` — classe `TradingCycle` executando o pseudocódigo §7 literal.
- `src/ada/entrypoints/cloud_run_job.py` — entry prod (Cloud Run Job).
- `src/ada/entrypoints/local_worker.py` — entry local (APScheduler 15/15min).
- `src/ada/entrypoints/cli.py` — comandos admin via Typer:
  - `ada force-cycle` — dispara ciclo manual
  - `ada fetch-candles --symbol=... --n=...` — diagnóstico
  - `ada cb status | reset --confirm` — circuit breaker
  - `ada positions list` — posições abertas
  - `ada flag set trading_enabled [true|false]`
  - `ada reports daily --date=YYYY-MM-DD`
  - `ada reports rolling --days=30`
  - `ada verify-anchor --date=YYYY-MM-DD` (stub, implementado em SPEC-ORC-02)
- Dependency injection: wiring único de todas as dependências (broker, repos, config) no `build_trading_cycle()` factory.
- Signal handling: SIGTERM → release lock + graceful shutdown.
- Métricas agregadas: `trading_cycle_duration_seconds` histogram, `trading_cycles_total{outcome}` counter.

### 2.2 Fora do escopo

- Multi-processo / multi-task sharded (`--task-count` no Cloud Run Job) — sequencial no MVP (OQ-03).
- Recuperação de estado pós-crash sofisticada (sagas, outbox) — reconciliação em SPEC-CTX-05 cobre divergências.
- Scheduler setup em IaC → SPEC-OPS-01.
- Dashboard / UI → fora do MVP.

---

## 3. Contratos e interfaces

### 3.1 `TradingCycle` class

```python
# src/ada/application/trading_cycle.py
from dataclasses import dataclass

@dataclass
class CycleDependencies:
    candle_fetcher: CandleFetcher
    candle_repo: CandleRepository
    signal_engine: SignalEngine
    signal_repo: SignalRepository
    risk_validator: RiskValidator
    risk_decision_repo: RiskDecisionRepository
    executor: Executor
    reporter: Reporter
    cb_manager: CircuitBreakerManager
    feature_flags: FeatureFlags
    broker: Broker  # para reconciliação de saldo
    lock_manager: LockManager
    position_state_repo: PositionStateRepo  # Redis
    alerter: Alerter

class TradingCycle:
    def __init__(self, deps: CycleDependencies, symbols: list[Symbol]) -> None: ...

    async def run(self, run_id: str) -> CycleResult: ...

class CycleResult(BaseModel):
    run_id: str
    started_at: datetime
    finished_at: datetime
    duration_seconds: float
    symbols_processed: list[str]
    orders_created: int
    lock_acquired: bool
    error: str | None = None
```

### 3.2 Factory de dependências

```python
# src/ada/application/bootstrap.py
async def build_trading_cycle(use_paper_broker: bool = False) -> TradingCycle:
    """
    Wiring único: instancia Redis, engine Postgres, broker (Bybit ou Paper),
    todos os repos, todos os services, retorna TradingCycle pronto.
    """
```

### 3.3 Entrypoints

```python
# src/ada/entrypoints/cloud_run_job.py
async def main() -> int:
    configure_logging()
    init_sentry()
    run_id = str(uuid4())
    set_run_id(run_id)

    try:
        cycle = await build_trading_cycle(use_paper_broker=settings.environment != PROD)
        result = await cycle.run(run_id)
        logger.info("cycle_completed", extras=result.model_dump())
        return 0
    except Exception:
        logger.exception("cycle_failed")
        sentry_sdk.capture_exception()
        return 1

if __name__ == "__main__":
    sys.exit(asyncio.run(main()))
```

```python
# src/ada/entrypoints/local_worker.py
# APScheduler rodando cycle a cada 15min em UTC
```

```python
# src/ada/entrypoints/cli.py
import typer
app = typer.Typer()

@app.command()
def force_cycle(): ...

@app.command("cb")
def circuit_breaker(action: str): ...

# etc
```

---

## 4. Comportamento

### 4.1 Invariantes

- [ ] Lock `lock:trading_cycle` é sempre released em `finally` — mesmo em exception ou SIGTERM.
- [ ] Se lock não adquirido, exit 0 com log WARN (não é falha; é comportamento esperado).
- [ ] Toda exceção não tratada é capturada pelo Sentry antes de propagar.
- [ ] Ordem de processamento de symbols é **fixa** (`[BTCUSDT, ETHUSDT, SOLUSDT]`) para reprodutibilidade.
- [ ] Falha no processamento de 1 symbol não impede os outros (catch local + log; continua para próximo).
- [ ] Daily stats update roda **apenas** no primeiro ciclo de cada dia UTC (evita recomputação 96×/dia). Detectado via chave Redis `daily_stats_computed:{date}`.
- [ ] Reconciliação roda **a cada ciclo** (§11.3 — precisão em alerta vale a latência de ~200ms).

### 4.2 Pseudocódigo literal §7

```
async def run(run_id):
    started = now_utc()
    result = CycleResult(run_id=run_id, started_at=started, ...)

    # 1. Lock
    try:
        async with lock_manager.acquire(owner_id=run_id, ttl=120):
            result.lock_acquired = True

            # 2. Feature flag
            if not await feature_flags.is_trading_enabled():
                logger.info("trading_disabled_flag_active_skipping_cycle")
                return result

            # 3. Circuit breaker check (early exit — economia de compute)
            if await cb_manager.is_tripped():
                logger.info("circuit_breaker_active_skipping_entries", continuing_for_exits=True)
                # Não abortamos: exits ainda devem processar (prioriza saída). Vamos filtrar no Risk.

            # 4. Por symbol
            for symbol in SYMBOLS:
                try:
                    await self._process_symbol(symbol, run_id)
                    result.symbols_processed.append(symbol.value)
                except Exception as e:
                    logger.exception("symbol_processing_failed", extras={"symbol": symbol.value})
                    sentry_sdk.capture_exception()
                    # continua para próximo symbol

            # 5. Daily stats (idempotente por data)
            await self._maybe_update_daily_stats()

            # 6. Reconciliation
            await self.reporter.reconcile_balance()

            result.finished_at = now_utc()
            result.duration_seconds = (result.finished_at - result.started_at).total_seconds()
            return result

    except LockAcquisitionFailed:
        result.lock_acquired = False
        logger.warning("lock_not_acquired_skipping_cycle")
        return result

async def _process_symbol(symbol, run_id):
    with bind_symbol(symbol):
        logger.info("processing_symbol_start")

        # a) Fetch candles (N+1 → descarta último)
        candles = await candle_fetcher.fetch_last_n(symbol, n=70)
        await candle_repo.save_batch(candles)

        # b) Generate signal
        current_state = await position_state_repo.get(symbol) or PositionState(side="flat")
        signal = await signal_engine.generate(symbol, candles, current_state)
        await signal_repo.save(signal)
        logger.info("signal_generated", extras={"type": signal.signal_type})

        if signal.signal_type == HOLD:
            return

        # c) Validate risk
        balance = await broker.get_balance("USDT")
        open_positions = await position_repo.find_all_open()
        decision = await risk_validator.validate(signal, balance, open_positions)
        await risk_decision_repo.save(decision)

        if decision.decision == REJECTED:
            logger.info("risk_rejected", extras={"reason": decision.reason})
            return

        # d) Execute
        order = await executor.execute(signal, decision)
        logger.info("order_processed", extras={"status": order.status})
```

### 4.3 Idempotência

- Mesmo `run_id` não roda 2x (lock previne + mesmo candle close_time).
- Mesmo candle fechado gera mesmo signal (determinístico).
- Signal já persistido em mesmo ciclo não gera Order duplicada (signal_id FK + validação).

### 4.4 SIGTERM handling

Cloud Run pode enviar SIGTERM em preemption. Handler:
```python
def _handle_sigterm(signum, frame):
    logger.warning("sigterm_received_releasing_lock")
    # graceful shutdown; release lock dentro do context manager
    # se em middle de order submission, deixa fluxo atual terminar (<10s)
```

---

## 5. Dados

Sem tabelas próprias. Consome: `market_candles`, `signals`, `risk_decisions`, `orders`, `positions`, `daily_stats`, `reconciliation_log` (se OQ-02 de SPEC-CTX-05 decidir criar).

### 5.1 Chave Redis auxiliar

- `daily_stats_computed:{YYYY-MM-DD}` — marca que daily stats já rodou hoje. TTL até próximo UTC midnight.

---

## 6. Edge cases e modos de falha

| Cenário | Comportamento esperado | Observabilidade |
|---------|------------------------|-----------------|
| Cloud Scheduler dispara 2x em <120s (edge case) | 2º falha no lock; exit 0 com WARN | — |
| Bybit outage no meio do ciclo | Retry em fetch (3x backoff); se falhar todos, symbol abortado, outros seguem | Sentry + métrica `symbol_cycle_errors_total` |
| Redis outage | Fail-fast: cycle não consegue adquirir lock → exit 1 | Sentry CRITICAL |
| Postgres outage | Fail-fast no primeiro repo call; cycle aborta após release de lock | Sentry CRITICAL |
| Signal engine raise para um symbol | catch local; log + continua próximo symbol | Sentry |
| Executor timeout em um symbol | Order CANCELLED; cycle prossegue | alerta WARN |
| Reconciliação falha | Log ERROR; não aborta ciclo (é observabilidade) | métrica |
| Daily stats update falha | Log ERROR; retry no próximo ciclo (key Redis só setada em sucesso) | Sentry |
| Memory leak após 1000 ciclos | Cloud Run Job é efêmero (cada run = processo novo); local worker rebooted semanal | — |
| Drift de relógio | Irrelevante — usamos timestamps Bybit e UTC | — |

---

## 7. Critérios de aceitação

- [ ] `pytest tests/integration/test_trading_cycle.py` passa (docker-compose Postgres + Redis + PaperBroker + Bybit testnet mock).
- [ ] Ciclo completo com signal HOLD para todos symbols → 0 orders criadas, cycle exit 0.
- [ ] Ciclo com signal ENTER_LONG fictício (injetado via fixture) → 1 Order FILLED + 1 Position OPEN + Redis state atualizado.
- [ ] Ciclo concorrente: 2 invocações simultâneas → 1 executa, 1 sai com `lock_acquired=False`.
- [ ] Ciclo idempotente: mesma invocação 2x no mesmo minuto → mesma quantidade de Orders no DB.
- [ ] CLI `ada force-cycle` executa e imprime CycleResult JSON.
- [ ] CLI `ada cb status` imprime estado Redis.
- [ ] `mypy --strict src/ada/application/ src/ada/entrypoints/` = 0 erros.
- [ ] SIGTERM: kill do processo em meio ao ciclo → lock é released (verificado no Redis).
- [ ] Docker run: `docker run --rm -e ENVIRONMENT=dev ada-trader:dev` executa ciclo em dev sem erro.
- [ ] Cobertura ≥ 70% em `src/ada/application/` (mais baixa que domain porque é glue).

---

## 8. Plano de testes

### 8.1 Unit

- `test_cycle_result_schema`
- `test_symbols_order_fixed`
- `test_symbol_failure_does_not_abort_cycle` (mock 1 symbol raise; outros processam)
- `test_trading_disabled_flag_early_exit`
- `test_lock_not_acquired_returns_gracefully`
- `test_daily_stats_runs_only_once_per_day`

### 8.2 Integration

- `test_full_cycle_hold_signals` (docker-compose)
- `test_full_cycle_enter_long_end_to_end`
- `test_full_cycle_exit_long_end_to_end`
- `test_concurrent_cycles_lock_serialization` (spawn 2 processes)
- `test_sigterm_releases_lock` (send signal mid-cycle via subprocess)
- `test_cli_force_cycle_happy_path`

### 8.3 Property-based

- `@given(random_market_conditions, random_state)`: cycle.run() sempre termina (não trava) em <60s.

### 8.4 E2E

- SPEC-PAP-01 valida 14+ dias de ciclos em staging.
- SPEC-LIV-01/02 valida contra Bybit testnet.

---

## 9. Notas de implementação

### 9.1 Arquivos a criar

- `src/ada/application/__init__.py`
- `src/ada/application/trading_cycle.py`
- `src/ada/application/bootstrap.py` (factory de deps)
- `src/ada/application/symbols.py` (`SYMBOLS = [Symbol.BTCUSDT, Symbol.ETHUSDT, Symbol.SOLUSDT]`)
- `src/ada/entrypoints/__init__.py`
- `src/ada/entrypoints/cloud_run_job.py`
- `src/ada/entrypoints/local_worker.py`
- `src/ada/entrypoints/cli.py`
- `src/ada/entrypoints/signal_handlers.py` (SIGTERM, SIGINT)
- Tests em `tests/unit/application/`, `tests/integration/test_trading_cycle.py`

### 9.2 Padrões a seguir

- **DI via construtor**, sem globals (exceto `settings` singleton).
- **Typer para CLI** — tipado, auto-help.
- **`bind_symbol(symbol)` em todo processamento per-symbol** — logs carregam symbol automaticamente.
- **Async top-to-bottom**; mesmo `apscheduler` em versão async.
- **Structured results** (`CycleResult` Pydantic) em vez de dict — tipado + serializável.

### 9.3 Anti-padrões e pitfalls

- **Não compartilhar estado mutável entre symbols** — cada `_process_symbol` é independente.
- **Não esquecer release de lock em panic** — `async with` garante, mas handlers de signal precisam cooperar.
- **Não processar mesmo candle 2x** — candle_close_time é PK lógica; dedupe no Risk via `find_by_signal_id`.
- **Não fazer `sys.exit()` dentro de task async** — retornar código do `main()` e `asyncio.run(main())` handles.
- **Não deixar orphan asyncio tasks** — `asyncio.create_task` + `await` ou `asyncio.gather`.

### 9.4 Dependências

Já declaradas. `typer` e `apscheduler` listadas em SPEC-FND-01.

---

## 10. Open questions

- **OQ-01**: Cloud Run Job `--task-count` (paralelismo por symbol) ou sequencial? Proposta: **sequencial no MVP**; 3 symbols × ~5s cada = 15s total, Cloud Run max 300s. Sobra folga.
- **OQ-02**: Cycle trigger local em dev — APScheduler ou crontab manual? Proposta: **APScheduler** (consistente com estrutura §3.3).
- **OQ-03**: Reconciliation em todo ciclo ou só a cada N ciclos (reduz custo)? Proposta: **todo ciclo** (1 call barata; valor de detecção rápida é alto).
- **OQ-04**: Graceful shutdown timeout em SIGTERM — aguarda quantos segundos? Proposta: **30s** (Cloud Run default).
- **OQ-05**: `CycleResult` persistido em tabela (auditoria) ou só em logs? Proposta: **só em logs** (Cloud Logging já faz retention). Tabela é overhead.
- **OQ-06**: Reset automático de CB ao rodar em dev? Proposta: **sim em dev**, flag `DEV_RESET_CB_ON_STARTUP=true`. Prod nunca.

---

## 11. Changelog

| Versão | Data | Autor | Mudança |
|--------|------|-------|---------|
| 0.1.0-draft | 2026-04-22 | Bruno / Claude | Criação inicial da spec |
