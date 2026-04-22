# SPEC-CTX-01: Market Data

**ID**: SPEC-CTX-01
**Status**: Draft
**Versão**: 0.1.0-draft
**Autor**: Bruno Bracaioli / B2 Tech
**Data**: 2026-04-22
**Master refs**: SPEC-ada-v1.3 §2.1, §4.1 inteiro, §5.1 (`market_candles`), §11 (observability)
**Depends on**: SPEC-FND-01, SPEC-FND-02 (schema), SPEC-FND-03 (settings), SPEC-FND-05 (observability)
**Blocks**: SPEC-CTX-02 (signal precisa de candles), SPEC-ORC-01 (cycle consome este contexto), SPEC-BCK-01 (backtest precisa de candles históricos)

---

## 1. Propósito

Bounded context responsável por **aquisição, validação, normalização e persistência de candles 15min** dos 3 symbols (BTC/USDT, ETH/USDT, SOL/USDT) da Bybit spot. Expõe entidade `Candle` imutável e um protocolo `CandleFetcher` que isola o domínio do SDK da Bybit. Garante fail-fast em gaps temporais — nenhum ciclo roda sobre dados corrompidos ou incompletos.

Outcome: `await fetcher.fetch_last_n(symbol=BTCUSDT, n=70)` retorna lista de 69 candles fechados (descartado o último em formação), em ordem ascendente, todos com precisão decimal preservada, persistidos em `market_candles` idempotentemente.

---

## 2. Escopo

### 2.1 Dentro do escopo

- Entidades: `Candle`, `Symbol` (enum), `Timeframe` (enum, só `M15` no MVP).
- `CandleFetcher` Protocol (domain-level).
- `BybitCandleFetcher` implementação via `pybit` 5.x (REST `/v5/market/kline`).
- Token bucket rate limiter (600 req/min) respeitando Bybit.
- Retry com exponential backoff (1s, 2s, 4s), timeout 5s, max 3 tentativas.
- Descarte de candle em formação (N+1 requested → N fechados returned).
- Validação de continuidade temporal (gap detection).
- `CandleRepository` Protocol + implementação `PgCandleRepository` (SQLAlchemy async).
- Upsert idempotente (`INSERT ... ON CONFLICT DO UPDATE`).
- Métricas: `candles_fetched_total{symbol}`, `candle_fetch_duration_seconds`, `candle_gaps_detected_total{symbol}`.

### 2.2 Fora do escopo

- Candles históricos para backtest (18 meses de dados) → SPEC-BCK-01 (script de backfill).
- WebSocket live updates (Bybit v5 público WS) → pós-MVP; REST é suficiente em 15min.
- Normalização de gap fillers (forward fill, linear interp) → por design **não fazemos**, fail-fast é a regra (§4.1.2).
- Agregação de timeframes (1m → 15m) → usamos M15 nativo da Bybit.

---

## 3. Contratos e interfaces

### 3.1 Entidades

```python
# src/ada/domain/market_data/entities.py
from datetime import datetime
from decimal import Decimal
from enum import Enum

from pydantic import BaseModel, ConfigDict, field_validator, model_validator

class Symbol(str, Enum):
    BTCUSDT = "BTCUSDT"
    ETHUSDT = "ETHUSDT"
    SOLUSDT = "SOLUSDT"

class Timeframe(str, Enum):
    M15 = "15"  # string da API Bybit; mantemos convenção

class Candle(BaseModel):
    model_config = ConfigDict(frozen=True)  # imutável

    symbol: Symbol
    timeframe: Timeframe
    open_time: datetime     # UTC, inclusive
    close_time: datetime    # UTC, exclusive (= open_time + 15min)
    open: Decimal
    high: Decimal
    low: Decimal
    close: Decimal
    volume: Decimal
    quote_volume: Decimal
    trades_count: int
    fetched_at: datetime

    @model_validator(mode="after")
    def check_invariants(self) -> "Candle":
        if self.close_time - self.open_time != timedelta(minutes=15):
            raise ValueError("M15 candle must span exactly 15 minutes")
        if not (self.low <= self.open <= self.high):
            raise ValueError("open must be in [low, high]")
        if not (self.low <= self.close <= self.high):
            raise ValueError("close must be in [low, high]")
        if self.volume < 0 or self.quote_volume < 0:
            raise ValueError("volume cannot be negative")
        return self
```

### 3.2 `CandleFetcher` Protocol

```python
# src/ada/domain/market_data/fetcher.py
from typing import Protocol

class CandleFetcher(Protocol):
    async def fetch_last_n(self, symbol: Symbol, n: int) -> list[Candle]:
        """
        Retorna `n` candles fechados em ordem ascendente.
        Descarta o candle em formação. Raise se detectar gap.
        """
    async def fetch_range(
        self,
        symbol: Symbol,
        start: datetime,
        end: datetime,
    ) -> list[Candle]:
        """Para backfill histórico (usado por SPEC-BCK-01)."""
```

### 3.3 `CandleRepository` Protocol

```python
# src/ada/domain/market_data/repository.py
class CandleRepository(Protocol):
    async def save_batch(self, candles: list[Candle]) -> None:
        """Upsert idempotente — duplicatas não quebram, atualizam fetched_at."""
    async def fetch_recent(self, symbol: Symbol, n: int) -> list[Candle]:
        """Últimos N candles persistidos, ordem ascendente."""
```

### 3.4 Parâmetros do fetcher

Configurável via settings ou construtor:

| Parâmetro | Default | Razão |
|-----------|---------|-------|
| `max_rate_per_minute` | 600 | Bybit limit (§4.1.2) |
| `request_timeout_seconds` | 5 | §4.1.2 |
| `max_retries` | 3 | §4.1.2 |
| `backoff_base_seconds` | 1 | exponential: 1, 2, 4 |
| `client_session` | pybit HTTP | injetado; facilita teste |

### 3.5 Gap detection

Para uma lista ordenada `[c0, c1, ..., c_{n-1}]`:
- Para cada par `(c_i, c_{i+1})`: exigir `c_{i+1}.open_time == c_i.close_time`.
- Se violado: `raise MarketDataGapError(symbol, expected_open, actual_open)`.

---

## 4. Comportamento

### 4.1 Invariantes

- [ ] Nenhum `Candle` com valores negativos de preço ou volume.
- [ ] `close_time - open_time == 15 min` exato.
- [ ] Todos os campos `datetime` são **UTC timezone-aware** (nunca naive).
- [ ] Precisão: `Decimal` em todo o pipeline; conversão de string da API Bybit via `Decimal(str(value))`, nunca `Decimal(float)`.
- [ ] `fetch_last_n(symbol, n)` sempre retorna exatamente `n` candles ou raise.
- [ ] Upsert preserva PK `(symbol, timeframe, open_time)`; `fetched_at` é atualizado em conflict.

### 4.2 Fluxo de fetch

```
fetch_last_n(symbol, n):
    rate_limiter.acquire()
    for attempt in 1..3:
        try:
            response = bybit.get_kline(symbol, interval="15", limit=n+1)
            candles_raw = response["result"]["list"]  # ordem DESCendente pela Bybit
            candles = parse_candles(candles_raw)
            candles.sort(by=open_time, asc=True)
            candles = candles[:-1]  # descarta último (em formação)
            validate_continuity(candles)
            return candles
        except (BybitTransientError, TimeoutError) as e:
            if attempt == 3: raise
            backoff = 2 ** (attempt - 1)  # 1, 2, 4
            await asyncio.sleep(backoff)
        except MarketDataGapError:
            raise  # sem retry — problema de dados, não transiente
```

### 4.3 Razão de descartar o último candle

A Bybit retorna o candle atual (em formação) incompleto — `close`, `high`, `low`, `volume` mudam até o close. Usar esse candle para gerar sinal é **data leakage futura** (decisão baseada em dado que ainda pode mudar).

**Razão**: §4.1.2 da master explicita "Sempre busca N+1 candles e descarta o último (candle em formação)".

### 4.4 Rate limiter

Token bucket local (não por host/IP, mas por processo). Cada Cloud Run Job run tem seu próprio bucket — Cloud Scheduler dispara 1x/15min, então 600/min é folga de 2-3 ordens de grandeza. O rate limiter existe para:
1. Evitar spike durante backfill (SPEC-BCK-01 fará muitas requests).
2. Proteger contra bugs de retry loop.

---

## 5. Dados

### 5.1 Entidade → modelo de persistência

Conversão `Candle ↔ MarketCandleModel` em `infrastructure/persistence/repositories/candles.py` (SPEC-FND-02 stub agora implementado).

### 5.2 Upsert SQL

```sql
INSERT INTO market_candles (symbol, timeframe, open_time, close_time, open, high, low, close, volume, quote_volume, trades_count, fetched_at)
VALUES (...)
ON CONFLICT (symbol, timeframe, open_time)
DO UPDATE SET
    close_time = EXCLUDED.close_time,
    open = EXCLUDED.open,
    high = EXCLUDED.high,
    low = EXCLUDED.low,
    close = EXCLUDED.close,
    volume = EXCLUDED.volume,
    quote_volume = EXCLUDED.quote_volume,
    trades_count = EXCLUDED.trades_count,
    fetched_at = EXCLUDED.fetched_at;
```

### 5.3 Fixtures de teste

- `tests/fixtures/bybit_responses/kline_btcusdt_15m_71_candles.json` — payload real capturado da Bybit (sanitized, sem timestamps futuros).
- `tests/fixtures/bybit_responses/kline_btcusdt_15m_with_gap.json` — payload com gap proposital.
- `tests/fixtures/bybit_responses/kline_error_rate_limit.json` — erro de rate limit.
- `tests/fixtures/bybit_responses/kline_error_server.json` — 5xx.

---

## 6. Edge cases e modos de falha

| Cenário | Comportamento esperado | Observabilidade |
|---------|------------------------|-----------------|
| Bybit retorna < n+1 candles | Raise `InsufficientMarketDataError(symbol, expected, got)` | log ERROR + métrica |
| Bybit retorna candles fora de ordem | Ordenar antes de validar; sem raise | — |
| Gap temporal detectado | Raise `MarketDataGapError`; ciclo aborta; SPEC-ORC-01 captura e log CRITICAL | Sentry + métrica |
| Rate limit estourado | Token bucket bloqueia até slot; se retry não ajuda, raise após timeout | métrica `rate_limit_hits_total` |
| Bybit retorna 5xx transiente | Retry com backoff (1s, 2s, 4s); se 3 falham, raise | log WARN por retry, ERROR no final |
| Timeout de rede | Tratado como 5xx (retry); timeout por request = 5s | — |
| Bybit retorna 401/403 (API key revogada) | Raise sem retry; fail-fast | Sentry CRITICAL |
| Resposta JSON malformada | Raise `MarketDataParseError`; sem retry | Sentry + fixture capturada |
| Clock skew entre servidor e Bybit | Irrelevante — usamos timestamps da Bybit, não locais | — |
| symbol inválido/delistado | Bybit retorna erro específico; raise sem retry | Sentry |

---

## 7. Critérios de aceitação

- [ ] `pytest tests/unit/market_data/` passa com 100%.
- [ ] `pytest tests/integration/test_market_data_bybit_testnet.py` (marker `@pytest.mark.integration`) passa contra Bybit testnet.
- [ ] `pytest tests/property/test_candle_invariants.py` (hypothesis) passa.
- [ ] `mypy --strict src/ada/domain/market_data/ src/ada/infrastructure/persistence/repositories/candles.py` = 0 erros.
- [ ] Cobertura ≥ 85% em `src/ada/domain/market_data/`.
- [ ] `python -m ada.cli fetch-candles --symbol=BTCUSDT --n=10` imprime 10 candles JSON em ordem ascendente, último com close_time estritamente anterior ao agora-15min.
- [ ] Upsert do mesmo batch 2x → 1 linha por `(symbol, timeframe, open_time)`, `fetched_at` atualizado.
- [ ] Gap sintético em fixture → `MarketDataGapError` levantado com info acionável (qual open_time esperado, qual recebido).

---

## 8. Plano de testes

### 8.1 Unit

- `test_candle_invariants_valid`: candle válido passa.
- `test_candle_invariants_reject_high_lt_low`
- `test_candle_invariants_reject_negative_volume`
- `test_candle_invariants_reject_wrong_span`
- `test_parse_bybit_response_ok` (contra fixture)
- `test_parse_bybit_response_malformed_raises`
- `test_descarte_candle_em_formacao`
- `test_gap_detection_raises`
- `test_rate_limiter_blocks_at_600_per_min`
- `test_retry_on_transient_error`
- `test_no_retry_on_auth_error`
- `test_upsert_idempotent` (mock DB)

### 8.2 Integration

- `test_fetch_real_bybit_testnet` (marker `integration`, requer `BYBIT_TESTNET=true`): fetch 5 candles BTCUSDT, valida invariantes.
- `test_persist_and_fetch_recent_roundtrip`: contra docker-compose postgres.
- `test_gap_breaks_cycle`: inserção manual com gap + fetch_recent → raise.

### 8.3 Property-based

- `@given(decimals)`: candle com any Decimal válido preserva precisão em round-trip.
- `@given(datetimes UTC)`: open_time + 15min == close_time sempre.

### 8.4 E2E

- Parte de SPEC-ORC-01 (ciclo completo).

---

## 9. Notas de implementação

### 9.1 Arquivos a criar

- `src/ada/domain/market_data/__init__.py`
- `src/ada/domain/market_data/entities.py`
- `src/ada/domain/market_data/fetcher.py` (Protocol + exceções de domínio)
- `src/ada/domain/market_data/repository.py` (Protocol)
- `src/ada/domain/market_data/bybit_fetcher.py` (implementação)
- `src/ada/domain/market_data/rate_limiter.py` (token bucket)
- `src/ada/infrastructure/persistence/repositories/candles.py` (implementação CandleRepository)
- `tests/unit/market_data/test_entities.py`
- `tests/unit/market_data/test_bybit_fetcher.py`
- `tests/unit/market_data/test_rate_limiter.py`
- `tests/integration/test_market_data_bybit_testnet.py`
- `tests/integration/test_candle_repository.py`
- `tests/property/test_candle_invariants.py`
- Fixtures em `tests/fixtures/bybit_responses/`

### 9.2 Padrões a seguir

- **Decimal everywhere**: `Decimal(str(bybit_value))`, nunca `Decimal(float)`.
- **Timezone-aware UTC**: `datetime.fromtimestamp(ms / 1000, tz=timezone.utc)`.
- **Protocols no domain, implementações em infrastructure/domain impl**: `CandleFetcher` Protocol em domain; `BybitCandleFetcher` em domain (concreto Bybit), mas respeitando Protocol — facilita swap para mock/testnet.
- **Exceções de domínio**: `MarketDataError` base; `MarketDataGapError`, `InsufficientMarketDataError`, `MarketDataParseError` subtipos.
- **Decorator `@with_run_context(context="market_data")`** em todas as funções públicas.

### 9.3 Anti-padrões e pitfalls

- **Não usar `pybit.unified_trading.HTTP` no hot path do domain** — wrap em `BybitCandleFetcher` para testabilidade.
- **Não cachear candles indefinidamente** — cada ciclo refetchna os últimos 70 (release 69 após descarte). Redis não é cache de candles (DB é fonte).
- **Não assumir que Bybit respeita ordem** — sempre sort.
- **Não tentar "preencher" gaps** — fail-fast.
- **Não usar `time.time()` para comparação com `fetched_at` da Bybit** — use `datetime.now(timezone.utc)`.

### 9.4 Dependências

Já declaradas em SPEC-FND-01: `pybit>=5.7`. Nenhuma nova.

---

## 10. Open questions

- **OQ-01**: `pybit.unified_trading.HTTP` (REST) é thread-safe / async-safe? Proposta: wrap em `asyncio.to_thread(...)` se sync; aguardar confirmação do SDK.
- **OQ-02**: Persistência é responsabilidade do fetcher ou do trading_cycle? Proposta: **fetcher não persiste**; retorna lista, `TradingCycle` persiste via `CandleRepository.save_batch`. Razão: testabilidade, SRP.
- **OQ-03**: `fetch_range` para backfill deve paginar (Bybit limita 200/request)? Proposta: **sim**, iterando por janelas de 200 candles × 15min = 50h por request.
- **OQ-04**: Bybit v5 tem endpoint `/v5/market/mark-price-kline` e `/v5/market/index-price-kline`. Usar regular kline (preço de trade)? Proposta: **sim**, regular kline.
- **OQ-05**: Sanity check do `quote_volume` (deve ser ~= preço × volume)? Proposta: **sim**, validator com tolerância ±5% (flag como warning, não raise).

---

## 11. Changelog

| Versão | Data | Autor | Mudança |
|--------|------|-------|---------|
| 0.1.0-draft | 2026-04-22 | Bruno / Claude | Criação inicial da spec |
