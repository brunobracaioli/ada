# SPEC-CTX-04: Execution (Broker Protocol + PaperBroker)

**ID**: SPEC-CTX-04
**Status**: Draft
**Versão**: 0.2.0-draft
**Autor**: Bruno Bracaioli / B2 Tech
**Data**: 2026-04-22
**Master refs**: SPEC-ada-v1.3 §2.4, §4.4 inteiro, §5.1 (`orders`, `positions`), §9 (paper trading)
**ADRs técnicos**: ADR-0103 (paper slippage fixo 0.03%)
**Depends on**: SPEC-FND-01..05, SPEC-CTX-03 (RiskDecision é input aqui)
**Blocks**: SPEC-ORC-01, SPEC-PAP-01 (paper precisa de PaperBroker), SPEC-LIV-01 (BybitBroker expande isto)

---

## 1. Propósito

Bounded context de execução: dado um `Signal` aprovado (`RiskDecision.decision == APPROVED` + `position_preview`), traduz em ordem market na exchange, gerencia ciclo de vida (PENDING → SUBMITTED → FILLED ou similar), e persiste `Order` + atualiza/cria `Position`. Define `Broker` Protocol que abstrai exchange; implementa `PaperBroker` (para Phase 2 — paper trading em staging) nesta spec. `BybitBroker` (live) vem em SPEC-LIV-01 (Onda B).

Outcome: `await executor.execute(signal, risk_decision)` retorna `Order` no estado final (FILLED, REJECTED, CANCELLED, PARTIALLY_FILLED), com efeitos colaterais garantidos (DB atualizado, Redis position state atualizado).

---

## 2. Escopo

### 2.1 Dentro do escopo

- Entidades: `Order`, `OrderStatus`, `Trade`, `Side`.
- `Broker` Protocol (§4.4.2).
- `PaperBroker` implementação (com preço de mercado real + slippage artificial 0.03% + fees 0.1%).
- `OrderLifecycle` / `Executor` — orquestra submit → wait_fill → persist.
- Idempotência via `client_order_id` UUID (persistido **antes** de submit).
- Timeout de fill: 10s; se não fillou → cancel + alert.
- Atualização de `Position` pós-fill (entry real da exchange).
- Schema/tabela `paper_balances` (migration nova em SPEC-FND-02 ou via migration de Phase 2).

### 2.2 Fora do escopo

- `BybitBroker` real (mainnet) → SPEC-LIV-01.
- Limit/stop-limit/post-only orders — só MARKET no MVP (§4.4.3).
- Margem/alavancagem.
- Partial fill handling **detalhado** — `PaperBroker` simula sempre FILLED integral; partial fill lifecycle completo fica em SPEC-LIV-01.
- WebSocket order updates — usamos polling no MVP.

---

## 3. Contratos e interfaces

### 3.1 Entidades

```python
# src/ada/domain/execution/entities.py
from decimal import Decimal
from enum import Enum
from uuid import UUID

class Side(str, Enum):
    BUY = "buy"
    SELL = "sell"

class OrderType(str, Enum):
    MARKET = "market"

class OrderStatus(str, Enum):
    PENDING = "pending"           # persistido no DB, ainda não submetido
    SUBMITTED = "submitted"       # enviado à exchange, aguarda fill
    FILLED = "filled"
    PARTIALLY_FILLED = "partially_filled"
    REJECTED = "rejected"
    CANCELLED = "cancelled"

class Order(BaseModel):
    id: UUID
    signal_id: UUID
    symbol: Symbol
    side: Side
    order_type: OrderType = OrderType.MARKET
    quantity: Decimal
    status: OrderStatus
    exchange_order_id: str | None = None
    client_order_id: UUID  # gerado por nós; UNIQUE constraint DB
    submitted_at: datetime | None = None
    filled_at: datetime | None = None
    avg_fill_price: Decimal | None = None
    filled_quantity: Decimal | None = None
    fees: Decimal | None = None
    error_message: str | None = None

class Trade(BaseModel):
    """Um fill individual (pode haver vários por Order em partial fills)."""
    order_id: UUID
    price: Decimal
    quantity: Decimal
    fee: Decimal
    timestamp: datetime
```

### 3.2 `Broker` Protocol (§4.4.2 literal)

```python
# src/ada/domain/execution/broker.py
from typing import Protocol

class Broker(Protocol):
    async def submit_market_order(
        self,
        symbol: Symbol,
        side: Side,
        quantity: Decimal,
        client_order_id: UUID,
    ) -> Order:
        """Submete ordem market. Retorna Order no estado inicial pós-submit."""

    async def get_order_status(self, exchange_order_id: str) -> OrderStatus: ...

    async def get_order(self, exchange_order_id: str) -> Order:
        """Retorna Order completo com fills, fees, status atual."""

    async def get_balance(self, asset: str) -> Decimal: ...

    async def get_lot_size(self, symbol: Symbol) -> LotSize: ...

    async def cancel_order(self, exchange_order_id: str) -> None: ...
```

### 3.3 `Executor` (orquestrador)

```python
# src/ada/domain/execution/executor.py
class Executor:
    def __init__(
        self,
        broker: Broker,
        order_repo: OrderRepository,
        position_repo: PositionRepository,
        position_state_repo: PositionStateRepo,  # Redis
        fill_timeout_seconds: int = 10,
    ) -> None: ...

    async def execute(
        self,
        signal: Signal,
        risk_decision: RiskDecision,
    ) -> Order:
        """
        Happy path:
        1. Cria Order(status=PENDING, client_order_id=uuid4()), persiste no DB
        2. broker.submit_market_order(...) → recebe exchange_order_id
        3. Polling de fill (max 10s, 500ms intervals)
        4. Se FILLED:
           - Atualiza Order (avg_fill_price, fees, etc.)
           - Se ENTER_LONG: cria Position, atualiza PositionStateRepo (Redis)
           - Se EXIT/STOP: fecha Position (exit_price, pnl, exit_reason), limpa Redis state
        5. Se timeout: cancel + status=CANCELLED + alert
        Retorna Order final.
        """
```

### 3.4 `PaperBroker`

```python
# src/ada/domain/execution/paper_broker.py
class PaperBroker(Broker):
    def __init__(
        self,
        price_source: PaperPriceSource,  # consulta preço market real
        slippage_rate: Decimal = Decimal("0.0003"),   # ADR-0103: fixo 0.03%, sem modulação RVOL
        fee_rate: Decimal = Decimal("0.001"),         # 0.1% taker (§9.1)
        balance_repo: PaperBalanceRepository,
    ) -> None: ...

    async def submit_market_order(...) -> Order:
        """
        Simula:
        - Lê preço market de price_source
        - avg_fill_price = price * (1 + slippage_rate) se BUY, * (1 - slippage_rate) se SELL
        - fee = quote_amount * fee_rate
        - Atualiza saldo em paper_balances
        - Retorna Order(status=FILLED, ...) imediatamente
        """
```

**Razão (slippage fixo)**: ADR-0103. Master §9.1 especifica 0.03% fixo; divergência intencional do modelo RVOL-dependente do backtest (§8.4). Paper valida bugs operacionais, não refino estatístico — acoplar PaperBroker a RVOL seria mistura de concerns indesejada.

`PaperPriceSource`: busca preço via `/v5/market/tickers` da Bybit (REST).

### 3.5 Interfaces de persistência

```python
# src/ada/domain/execution/repository.py
class OrderRepository(Protocol):
    async def create_pending(self, order: Order) -> None: ...
    async def update_submitted(self, order_id: UUID, exchange_order_id: str, submitted_at: datetime) -> None: ...
    async def update_filled(self, order_id: UUID, fill: FillDetails) -> None: ...
    async def update_cancelled(self, order_id: UUID, reason: str) -> None: ...
    async def find_by_client_order_id(self, client_order_id: UUID) -> Order | None: ...

class PositionRepository(Protocol):
    async def create_open(self, position: Position, entry_order_id: UUID) -> None: ...
    async def close(self, position_id: UUID, exit_order_id: UUID, exit_price: Decimal, ...) -> None: ...
    async def find_open(self, symbol: Symbol) -> Position | None: ...
```

---

## 4. Comportamento

### 4.1 Invariantes

- [ ] Toda `Order` tem `client_order_id` único (DB UNIQUE constraint).
- [ ] `client_order_id` é gerado **antes** de submit e persistido em PENDING state. Se submit falhar/timeout, retry usa o mesmo client_order_id (idempotência Bybit).
- [ ] `fees` lido da resposta da exchange, nunca estimado (ADR implícito §4.4.3).
- [ ] `Position.entry_price` é o `avg_fill_price` real do fill, não o `signal.price_reference`.
- [ ] `Position.quantity` pode diferir de `order.quantity` se houver partial fill (usa `filled_quantity`).
- [ ] Só MARKET orders no MVP.
- [ ] `Executor` é idempotente: ser executado 2x para o mesmo `signal` cria apenas 1 `Order` (bloqueado por `signal_id` FK + unique check lógico).
- [ ] `PositionStateRepo` (Redis) é atualizado **após** `Position` DB; falha na 2ª etapa dispara reconciliação (SPEC-CTX-05).

### 4.2 Fluxo de execução (PaperBroker)

```
execute(signal, risk_decision):
    # Sanity
    if risk_decision.decision != APPROVED: raise

    # Side (ENTER_LONG → BUY; EXIT_LONG/STOP_LONG → SELL)
    side = map_signal_to_side(signal.signal_type)
    quantity = (
        risk_decision.position_preview.quantity if ENTER_LONG
        else current_position.quantity  # vendendo toda a posição
    )

    # 1. Persistir PENDING
    client_oid = uuid4()
    order = Order(id=uuid4(), signal_id=signal.id, symbol=..., side=..., quantity=quantity,
                  status=PENDING, client_order_id=client_oid)
    await order_repo.create_pending(order)

    # 2. Submit
    try:
        submitted = await broker.submit_market_order(
            symbol=signal.symbol, side=side, quantity=quantity, client_order_id=client_oid,
        )
        await order_repo.update_submitted(order.id, submitted.exchange_order_id, now_utc())
    except BrokerError as e:
        await order_repo.update_cancelled(order.id, reason=str(e))
        raise

    # 3. Polling de fill
    deadline = now() + timedelta(seconds=fill_timeout_seconds)
    while now() < deadline:
        current = await broker.get_order(submitted.exchange_order_id)
        if current.status == FILLED:
            await order_repo.update_filled(order.id, FillDetails(...))
            if signal.signal_type == ENTER_LONG:
                await position_repo.create_open(position_preview, entry_order_id=order.id)
                await position_state_repo.set(symbol, PositionState(side=LONG, ...))
            else:
                current_pos = await position_repo.find_open(signal.symbol)
                await position_repo.close(current_pos.id, exit_order_id=order.id, ...)
                await position_state_repo.clear(signal.symbol)
            return current
        if current.status in (REJECTED, CANCELLED):
            await order_repo.update_cancelled(order.id, reason=current.error_message)
            return current
        await asyncio.sleep(0.5)

    # Timeout
    await broker.cancel_order(submitted.exchange_order_id)
    await order_repo.update_cancelled(order.id, reason="fill_timeout")
    logger.warning("fill_timeout", order_id=order.id)
    await alerter.send(severity=WARNING, text=f"fill timeout {signal.symbol}")
    return await order_repo.get(order.id)
```

### 4.3 Mapeamento Signal → Side

| SignalType | Side | Quantity source |
|------------|------|-----------------|
| ENTER_LONG | BUY | `risk_decision.position_preview.quantity` |
| EXIT_LONG | SELL | `current_position.quantity` |
| STOP_LONG | SELL | `current_position.quantity` |
| HOLD | N/A (não chega em execute) | — |

### 4.4 PaperBroker saldo

`paper_balances` table (nova):
```sql
CREATE TABLE paper_balances (
    asset       TEXT PRIMARY KEY,
    balance     NUMERIC(28,8) NOT NULL,
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
-- Seed: INSERT INTO paper_balances (asset, balance) VALUES ('USDT', 1000);
```

Cada fill simulado atualiza atomicamente:
- BUY: USDT -= quote_amount + fee; BTC += quantity
- SELL: BTC -= quantity; USDT += quote_amount - fee

---

## 5. Dados

### 5.1 Tabela `orders` (§5.1 — já criada)

### 5.2 Tabela `positions` (§5.1 — já criada)

### 5.3 Tabela `paper_balances` (nova)

Migration `alembic/versions/0002_paper_balances.py` introduz tabela e seed.

### 5.4 Fixtures

- `tests/fixtures/execution/signal_approved_enter_long_btc.json` — Signal + RiskDecision para entrar.
- `tests/fixtures/execution/signal_approved_exit_long_btc.json`
- `tests/fixtures/bybit_responses/order_fill_response.json`
- `tests/fixtures/bybit_responses/order_timeout_response.json` (status=SUBMITTED, fica em SUBMITTED)

---

## 6. Edge cases e modos de falha

| Cenário | Comportamento esperado | Observabilidade |
|---------|------------------------|-----------------|
| submit_market_order raise BrokerError (5xx) | Order status=CANCELLED com reason; SPEC-ORC-01 captura; **não cria Position** | Sentry + alerta |
| submit timeout (ex: rede lenta) | Retry 1x com mesmo client_order_id (idempotência Bybit); se falhar de novo, CANCEL + alerta | métrica |
| Fill demora >10s | Cancel + status=CANCELLED + alerta WARNING | — |
| Fill parcial no PaperBroker (não simula) | Sempre FILLED integral — nota nos tests | — |
| Fill parcial no BybitBroker | SPEC-LIV-01 trata; 10s grace period para completar, depois cancel remainder | — |
| `position_repo.create_open` falha após fill | Reconciliação SPEC-CTX-05 detecta; estado Postgres desatualizado mas Redis correto → divergência alerta | Sentry CRITICAL |
| `position_state_repo.set` falha após create_open | Contrário: Postgres correto, Redis desatualizado → próximo ciclo reconstrói state do DB. Graceful. | log WARN |
| `client_order_id` duplicado (bug de retry) | UNIQUE constraint no DB pega; Bybit rejeita 2ª submissão com mesmo id; Executor detecta e faz no-op | métrica |
| Saldo insuficiente retornado pela exchange (apesar de Risk ter aprovado) | Order REJECTED; SPEC-CTX-05 alerta discrepância | Sentry |

---

## 7. Critérios de aceitação

- [ ] `pytest tests/unit/execution/` passa 100%.
- [ ] `pytest tests/integration/test_paper_broker.py` passa contra docker-compose Postgres.
- [ ] `mypy --strict src/ada/domain/execution/` = 0 erros.
- [ ] PaperBroker retorna Order(status=FILLED) com `avg_fill_price` refletindo slippage correto.
- [ ] Submit com mesmo `client_order_id` 2x → 1 Order criada (idempotência).
- [ ] Timeout simulado (broker mock que nunca filla) → status=CANCELLED, reason="fill_timeout".
- [ ] Fluxo ENTER_LONG completo: Order FILLED → Position OPEN persisted + Redis state atualizado.
- [ ] Fluxo EXIT_LONG completo: Order FILLED → Position CLOSED (pnl computado) + Redis cleared.
- [ ] `paper_balances` atualizado atomicamente em fill simulado (teste de concorrência com 2 orders).
- [ ] Cobertura ≥ 85% em `src/ada/domain/execution/`.

---

## 8. Plano de testes

### 8.1 Unit

- `test_map_signal_to_side`
- `test_executor_happy_path_enter_long`
- `test_executor_happy_path_exit_long`
- `test_executor_idempotent_same_client_order_id`
- `test_executor_timeout_cancels_order`
- `test_executor_broker_error_marks_cancelled`
- `test_executor_updates_redis_position_state_after_fill`
- `test_paper_broker_slippage_applied_buy`
- `test_paper_broker_slippage_applied_sell`
- `test_paper_broker_fee_deducted`
- `test_paper_broker_balance_updated_atomic`
- `test_order_pending_persisted_before_submit` (ordem das operações)

### 8.2 Integration

- `test_paper_broker_with_real_price_source_bybit_testnet` (marker `integration`)
- `test_full_execute_cycle_with_postgres_redis` (testcontainers)

### 8.3 Property-based

- `@given(random_signal_approved)`: `execute()` sempre retorna Order com status terminal (FILLED, CANCELLED, REJECTED) ou levanta exceção explícita.

### 8.4 E2E

Parte de SPEC-ORC-01 e SPEC-PAP-01.

---

## 9. Notas de implementação

### 9.1 Arquivos a criar

- `src/ada/domain/execution/__init__.py`
- `src/ada/domain/execution/entities.py`
- `src/ada/domain/execution/broker.py` (Protocol)
- `src/ada/domain/execution/paper_broker.py`
- `src/ada/domain/execution/paper_price_source.py`
- `src/ada/domain/execution/paper_balance.py`
- `src/ada/domain/execution/executor.py`
- `src/ada/domain/execution/repository.py` (Protocols)
- `src/ada/domain/execution/exceptions.py`
- `src/ada/infrastructure/persistence/repositories/orders.py` (implementação)
- `src/ada/infrastructure/persistence/repositories/positions.py` (completa a de SPEC-CTX-03)
- `src/ada/infrastructure/persistence/repositories/paper_balances.py`
- `alembic/versions/0002_paper_balances.py`
- Tests e fixtures

### 9.2 Padrões a seguir

- **UUID gerado no app**, não no DB, para `client_order_id` — para poder persistir PENDING antes de submit.
- **Transactional outbox pattern** seria ideal (DB write + external call atomic) mas é overhead no MVP; usamos compensação via reconciliação.
- **Polling com `asyncio.sleep(0.5)`** em vez de loop tight.
- **Conversão de Decimal em fees**: Bybit retorna fees como string; `Decimal(str(fee))`.

### 9.3 Anti-padrões e pitfalls

- **Não chamar submit sem persistir PENDING antes** — perde audit trail em crash.
- **Não estimar fee** — sempre lê da resposta.
- **Não assumir que fill é instantâneo em live** — mesmo MARKET order pode levar segundos.
- **Não atualizar Redis antes de Postgres** — ordem importa para reconciliação.
- **Não misturar sync e async broker calls** — Broker Protocol é async; `pybit` sync vai via `asyncio.to_thread`.

### 9.4 Dependências

Já declaradas. Nenhuma nova.

---

## 10. Open questions

- **OQ-01**: `PaperPriceSource` usa `/v5/market/tickers` (último trade) ou `/v5/market/orderbook` (mid-price)? Proposta: **tickers** (simples, realista para market order).
- **OQ-02**: ~~Paper slippage fixa 0.03% ou varia com RVOL?~~ **RESOLVED** via ADR-0103 (2026-04-22): fixo 0.03%, sem modulação RVOL. Divergência metodológica backtest/paper é aceita e documentada.
- **OQ-03**: `paper_balances` em schema `paper` ou tabela na raiz? Proposta: raiz no MVP (simplicidade); schema `paper` se staging/prod compartilharem DB.
- **OQ-04**: Retry em submit — 1x ou mais? Proposta: **1x** (Bybit idempotência cobre; múltiplos retries podem mascarar problemas reais).
- **OQ-05**: Order polling interval — 500ms ou 1s? Proposta: **500ms** (10s / 20 iterações) — custo de rede ínfimo.

---

## 11. Changelog

| Versão | Data | Autor | Mudança |
|--------|------|-------|---------|
| 0.2.0-draft | 2026-04-22 | Bruno / Claude | Resolvida OQ-02 (ADR-0103: paper slippage fixo 0.03%). Comentário inline no PaperBroker atualizado. |
| 0.1.0-draft | 2026-04-22 | Bruno / Claude | Criação inicial da spec |
