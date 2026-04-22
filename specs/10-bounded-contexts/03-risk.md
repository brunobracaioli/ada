# SPEC-CTX-03: Risk Management

**ID**: SPEC-CTX-03
**Status**: Draft
**Versão**: 0.1.0-draft
**Autor**: Bruno Bracaioli / B2 Tech
**Data**: 2026-04-22
**Master refs**: SPEC-ada-v1.3 §2.3, §4.3 inteiro, §5.1 (`risk_decisions`, `positions`), §6 (circuit_breaker Redis)
**Depends on**: SPEC-FND-01..05, SPEC-CTX-02 (Signal entra aqui)
**Blocks**: SPEC-CTX-04 (execution só recebe sinais aprovados), SPEC-ORC-01

---

## 1. Propósito

Bounded context que intermedia entre Signal e Execution: recebe um `Signal`, valida contra **limites hard** (§4.3.2), calcula **position sizing** com lot rounding correto, e emite `RiskDecision` (approved ou rejected). Aprovação é mandatória antes de qualquer ordem ir para a exchange. Também gerencia **circuit breaker** diário: ao detectar loss ≥ limite, seta flag em Redis com TTL até próxima UTC midnight.

Outcome: `await validator.validate(signal, balance, open_positions)` retorna `RiskDecision` que, se `approved=True`, inclui `Position` provisional com `quantity` arredondada ao lot size da Bybit. Se `rejected=True`, inclui razão estruturada. Decision é persistida em `risk_decisions` com contexto completo.

---

## 2. Escopo

### 2.1 Dentro do escopo

- Entidades: `Position` (espelha §4.3.1), `RiskLimits`, `RiskDecision`.
- `RiskValidator` — aplica as regras da §4.3.2.
- `PositionSizer` — calcula quantity com lot rounding.
- `CircuitBreakerManager` — detecção e acionamento de CB diário.
- Reading de `LotSize` do cache Redis (populado por BybitBroker, SPEC-LIV-01).
- Persistência de `RiskDecision` e atualização de `Position` no DB.
- Regra chave: **EXIT_LONG e STOP_LONG nunca são rejeitados** (prioriza saída, §4.3.2).

### 2.2 Fora do escopo

- Dynamic position sizing (Kelly, fractional risk) — fixed em MVP (§4.3.2).
- Portfolio-level risk metrics (VaR, correlation) — fora do MVP.
- Leverage/margin — só spot long-only.
- Reconciliação pós-execução (saldo real vs esperado) → SPEC-CTX-05.

---

## 3. Contratos e interfaces

### 3.1 Entidades

```python
# src/ada/domain/risk/entities.py
from decimal import Decimal
from enum import Enum
from uuid import UUID

from pydantic import BaseModel, ConfigDict

class PositionSide(str, Enum):
    LONG = "long"

class PositionStatus(str, Enum):
    OPEN = "open"
    CLOSED = "closed"

class ExitReason(str, Enum):
    MEAN_REVERSION = "mean_reversion"
    STOP_LOSS = "stop_loss"
    TIME_STOP = "time_stop"
    MANUAL = "manual"

class Position(BaseModel):
    """Espelha §4.3.1 e tabela positions da §5.1."""
    id: UUID
    symbol: Symbol
    side: PositionSide
    status: PositionStatus
    entry_price: Decimal
    entry_time: datetime
    quantity: Decimal
    quote_amount: Decimal
    stop_loss_zscore: Decimal | None = None
    exit_price: Decimal | None = None
    exit_time: datetime | None = None
    pnl_quote: Decimal | None = None
    pnl_percent: Decimal | None = None
    fees_paid: Decimal = Decimal("0")
    exit_reason: ExitReason | None = None

class RiskDecisionType(str, Enum):
    APPROVED = "approved"
    REJECTED = "rejected"

class RejectionReason(str, Enum):
    POSITION_ALREADY_OPEN_FOR_SYMBOL = "position_already_open_for_symbol"
    MAX_TOTAL_POSITIONS_REACHED = "max_total_positions_reached"
    MAX_ALLOCATION_REACHED = "max_allocation_reached"
    CIRCUIT_BREAKER_ACTIVE = "circuit_breaker_active"
    INSUFFICIENT_BALANCE = "insufficient_balance"
    BELOW_MIN_ACCOUNT_BALANCE = "below_min_account_balance"
    TRADING_DISABLED_FLAG = "trading_disabled_flag"
    SYMBOL_DISABLED_FLAG = "symbol_disabled_flag"

class RiskDecision(BaseModel):
    id: UUID | None = None
    signal_id: UUID
    decision: RiskDecisionType
    reason: RejectionReason | None = None
    position_preview: Position | None = None  # se approved, position a ser aberta
    decided_at: datetime
    context: dict  # balance snapshot, open_positions_count, limits snapshot
```

### 3.2 `RiskValidator` interface

```python
# src/ada/domain/risk/validator.py
from typing import Protocol

class RiskValidator(Protocol):
    async def validate(
        self,
        signal: Signal,
        account_balance_usdt: Decimal,
        open_positions: list[Position],
    ) -> RiskDecision: ...
```

### 3.3 `PositionSizer`

```python
# src/ada/domain/risk/sizer.py
from pydantic import BaseModel

class LotSize(BaseModel):
    step_size: Decimal  # ex: 0.00001 para BTC
    min_quantity: Decimal
    max_quantity: Decimal

def calculate_quantity(
    per_trade_quote_usdt: Decimal,
    price: Decimal,
    lot_size: LotSize,
) -> Decimal:
    """
    quantity_raw = per_trade_quote_usdt / price
    quantity_rounded = floor(quantity_raw / step_size) * step_size
    Valida min/max; raise ValueError se resultado < min.
    """
```

### 3.4 `CircuitBreakerManager`

```python
# src/ada/domain/risk/circuit_breaker.py
class CircuitBreakerManager:
    async def is_tripped(self) -> bool: ...
    async def maybe_trip(self, daily_pnl_usdt: Decimal) -> bool:
        """
        Se daily_pnl <= -daily_loss_limit_usdt, aciona CB.
        Retorna True se acionou (novo ou já ativo), False se não há trip.
        """
    async def reset(self) -> None: ...
```

Leitura/escrita via `CircuitBreakerRepo` do SPEC-FND-04.

---

## 4. Comportamento

### 4.1 Invariantes

- [ ] `EXIT_LONG` e `STOP_LONG` **nunca** são rejeitados. Se algum limite bloqueia, é bug — raise `InvariantViolation`.
- [ ] `HOLD` nunca deveria chegar em `validate()` — Signal engine filtra antes. Se chegar, retorna APPROVED imediatamente (no-op).
- [ ] `quantity` pós-sizing sempre múltiplo de `step_size` da Bybit (validar com modulo).
- [ ] `quantity * price <= per_trade_quote_usdt` sempre (nunca excede alocação).
- [ ] Circuit breaker setado só pode ser resetado manualmente (CLI admin) ou por expiração de TTL (UTC midnight).
- [ ] Soma de `quantity * price` de posições abertas nunca excede `max_total_allocation_usdt` (= 60 USDT por §4.3.2).
- [ ] Toda `RiskDecision` é persistida em `risk_decisions` antes de retornar (audit trail).

### 4.2 Ordem de avaliação de limites (para ENTER_LONG)

```
async def validate(signal, balance, open_positions):
    # Feature flag global
    if not await feature_flags.is_trading_enabled():
        return reject(TRADING_DISABLED_FLAG)

    # Feature flag por symbol
    if not await feature_flags.is_symbol_enabled(signal.symbol):
        return reject(SYMBOL_DISABLED_FLAG)

    # Circuit breaker
    if await cb_manager.is_tripped():
        return reject(CIRCUIT_BREAKER_ACTIVE)

    # Saldo mínimo
    if balance < params.min_account_balance_usdt:
        return reject(BELOW_MIN_ACCOUNT_BALANCE)

    # Só para ENTER_LONG (EXIT/STOP prossegue sem os próximos checks)
    if signal.signal_type == ENTER_LONG:
        # Já aberta neste symbol
        if any(p.symbol == signal.symbol and p.status == OPEN for p in open_positions):
            return reject(POSITION_ALREADY_OPEN_FOR_SYMBOL)

        # Limite total
        if len([p for p in open_positions if p.status == OPEN]) >= params.max_positions_total:
            return reject(MAX_TOTAL_POSITIONS_REACHED)

        # Alocação total
        current_allocation = sum(p.quote_amount for p in open_positions if p.status == OPEN)
        if current_allocation + params.per_trade_quote_usdt > params.max_total_allocation_usdt:
            return reject(MAX_ALLOCATION_REACHED)

        # Saldo suficiente (com folga de fees + slippage)
        required = params.per_trade_quote_usdt * Decimal("1.005")  # 0.5% folga
        if balance < required:
            return reject(INSUFFICIENT_BALANCE)

        # Sizing
        lot_size = await lot_size_cache.get(signal.symbol)
        quantity = calculate_quantity(
            params.per_trade_quote_usdt,
            signal.price_reference,
            lot_size,
        )
        position_preview = Position(
            id=uuid4(),
            symbol=signal.symbol,
            side=LONG,
            status=OPEN,
            entry_price=signal.price_reference,
            entry_time=now_utc(),
            quantity=quantity,
            quote_amount=quantity * signal.price_reference,
            stop_loss_zscore=-params.price_stop_threshold,
        )
        return approve(position_preview)

    # EXIT_LONG / STOP_LONG — sempre aprovados
    return approve(position_preview=None)
```

### 4.3 Circuit breaker trip

Chamado periodicamente por `Reporting` (SPEC-CTX-05) ou ao computar daily PnL no final do ciclo:

```
maybe_trip(daily_pnl):
    if daily_pnl <= -daily_loss_limit:  # ex: -5 USDT
        await cb_repo.trip(reason=f"daily_loss={daily_pnl}")
        logger.critical("circuit_breaker_tripped", extras={"daily_pnl": daily_pnl})
        await alerter.send(severity=CRITICAL, text="CB acionado")
        return True
    return False
```

### 4.4 Reset de CB

- Automático por TTL em Redis (até UTC midnight).
- Manual via `python -m ada.cli cb reset --confirm` (CLI em SPEC-ORC-01).
- Reset dispara log CRITICAL + alert (operacional precisa saber).

---

## 5. Dados

### 5.1 `risk_decisions` (§5.1)

Campos: `id`, `signal_id` (FK), `decision`, `reason`, `decided_at`, `context` (JSONB).

`context` JSONB inclui:
```json
{
  "account_balance_usdt": "95.23",
  "open_positions_count": 2,
  "allocated_usdt": "40.00",
  "limits_snapshot": {
    "max_positions_total": 3,
    "max_total_allocation_usdt": "60"
  },
  "circuit_breaker_active": false
}
```

### 5.2 `positions` table

Espelha `Position` entity. Criada em APPROVED ENTER_LONG (status=OPEN); atualizada em fill (entry_price, entry_time reais vindos da exchange); atualizada em EXIT/STOP (exit_price, pnl_*, exit_reason).

### 5.3 Fixtures

- `tests/fixtures/risk/lot_size_btc.json` — `step=0.00001, min=0.00001, max=100`.
- `tests/fixtures/risk/position_open_btc.json`, `tests/fixtures/risk/position_open_eth.json` — para cenários de "já aberta".

---

## 6. Edge cases e modos de falha

| Cenário | Comportamento esperado | Observabilidade |
|---------|------------------------|-----------------|
| Saldo negativo (impossível teoricamente) | Reject BELOW_MIN_ACCOUNT_BALANCE; alerta CRITICAL | Sentry |
| `price_reference` = 0 (bug do Signal engine) | Raise ValueError em sizer; fail-fast | Sentry |
| `step_size` = 0 (config Bybit inválida) | Raise ValueError em sizer | Sentry |
| `quantity_rounded` < min_quantity | Raise `QuantityBelowMinimum`; Reject com razão específica | log WARN + métrica |
| `lot_size` não está em cache (Redis vazio) | BybitBroker prefetch no startup; se ainda ausente, raise `LotSizeNotAvailable` | Sentry |
| Race: validate() ocorrendo enquanto outro ciclo também tenta | Prevenido por lock global do ciclo (SPEC-FND-04) | — |
| `daily_pnl` calculado errado → CB falso positivo | Reconciliação em SPEC-CTX-05 pega; alerta se drift | métrica |
| feature_flags.is_trading_enabled() indisponível (Redis down) | Fail-safe: considerar `False` (bloquear). Log CRITICAL | Sentry |
| EXIT_LONG chegando mas position não existe no DB | Inconsistência grave; raise `StateInconsistency`; cycle aborta | Sentry CRITICAL |

---

## 7. Critérios de aceitação

- [ ] `pytest tests/unit/risk/` passa 100%.
- [ ] Cada regra de rejeição testada isoladamente com fixture específica.
- [ ] EXIT_LONG / STOP_LONG sempre APPROVED (property test sobre qualquer estado).
- [ ] Sizing: 20 USDT / 70000 BTC price, step 0.00001 → quantity = 0.00028 (verificar math).
- [ ] Sizing produz `quantity * price ≤ 20 USDT` sempre (property test).
- [ ] CB trip persistido em Redis com TTL correto (teste com freezegun em 4 horários).
- [ ] `mypy --strict src/ada/domain/risk/` = 0 erros.
- [ ] Cobertura ≥ 85% em `src/ada/domain/risk/`.
- [ ] `risk_decisions` DB row criada para todo Signal que passa por `validate()`.
- [ ] CLI `ada cb status` mostra estado atual; `ada cb reset` funciona.

---

## 8. Plano de testes

### 8.1 Unit

- `test_reject_position_already_open_for_symbol`
- `test_reject_max_total_positions`
- `test_reject_max_allocation` (considerar edge: 2 abertas × 20 + nova 20 = 60 → limite == permite; 20.01 → reject)
- `test_reject_circuit_breaker_active`
- `test_reject_insufficient_balance`
- `test_reject_below_min_account_balance`
- `test_reject_trading_disabled_flag`
- `test_reject_symbol_disabled_flag`
- `test_approve_enter_long_happy_path`
- `test_exit_long_always_approved` (mesmo com CB, flag off, etc.)
- `test_stop_long_always_approved`
- `test_sizer_rounds_down_to_step`
- `test_sizer_raises_below_min_quantity`
- `test_sizer_never_exceeds_allocation` (property)
- `test_cb_trip_sets_redis_with_ttl`
- `test_cb_reset_clears_redis`
- `test_cb_auto_reset_at_utc_midnight` (freezegun)
- `test_risk_decision_persisted_for_all_signals`

### 8.2 Integration

- `test_validate_with_real_redis_lot_size` (testcontainers).
- `test_decision_persisted_to_postgres`.

### 8.3 Property-based

- `@given(random_signals, random_balances, random_open_positions)`: `validate()` nunca raise em inputs válidos; EXIT/STOP sempre APPROVED.

### 8.4 E2E

Parte de SPEC-ORC-01.

---

## 9. Notas de implementação

### 9.1 Arquivos a criar

- `src/ada/domain/risk/__init__.py`
- `src/ada/domain/risk/entities.py`
- `src/ada/domain/risk/validator.py` (Protocol + implementação default)
- `src/ada/domain/risk/sizer.py`
- `src/ada/domain/risk/circuit_breaker.py`
- `src/ada/domain/risk/exceptions.py`
- `src/ada/infrastructure/persistence/repositories/risk_decisions.py` (implementação)
- `src/ada/infrastructure/persistence/repositories/positions.py` (implementação)
- Testes em `tests/unit/risk/` e fixtures em `tests/fixtures/risk/`

### 9.2 Padrões a seguir

- **Decimal rounding via `.quantize(step, rounding=ROUND_DOWN)`** — nunca `round()` ou conversão para float.
- **Validator é função stateless**; state (positions, balance) vem por parâmetro.
- **Sizer é função pura** — fácil de property-testar.
- **Logs por decisão**: `logger.info("risk_decision", decision=..., reason=...)` com contexto.
- **Fail-safe em feature flag failure**: se Redis cair e não conseguimos ler flag, **bloqueamos**. Continuidade de operação não justifica bypass de kill switch.

### 9.3 Anti-padrões e pitfalls

- **Não hardcodar 20 USDT** no código; sempre via `params.per_trade_quote_usdt`.
- **Não confiar em float** para comparações monetárias.
- **Não rejeitar EXIT/STOP por nenhuma razão** — invariante do sistema. Se precisar bloquear saída, é bug no Signal engine ou crise real e operacional precisa intervir via CLI.
- **Não esquecer folga de 0.5%** em saldo para fees + slippage de mercado.
- **Não calcular CB com `timezone.localize`** — UTC sempre.

### 9.4 Dependências

Nenhuma nova.

---

## 10. Open questions

- **OQ-01**: Folga para fees/slippage — 0.5% está certo? Cálculo: fee 0.1% × 2 + slippage 0.05% × 2 = 0.3%; 0.5% é conservador. Aberto.
- **OQ-02**: Lot size refresh — diário ou lazy (quando primeira vez requisitado)? Proposta: **diário via cron** (previsível) + fallback lazy.
- **OQ-03**: CB dispara alerta em canal externo (Slack/Discord)? Proposta: **sim**, via hook genérico `Alerter` Protocol (implementação concreta em SPEC-OPS-03).
- **OQ-04**: Posição provisional criada no DB antes do fill ou depois? Proposta: **depois do fill** (evita lixo se order falhar). `position_preview` em RiskDecision é só referência, não commit.
- **OQ-05**: Daily PnL calculado on-demand (toda vez que valida) ou materializado a cada ciclo? Proposta: **materializado por ciclo** em `daily_stats` (SPEC-CTX-05); CB lê de lá. Reduz load.

---

## 11. Changelog

| Versão | Data | Autor | Mudança |
|--------|------|-------|---------|
| 0.1.0-draft | 2026-04-22 | Bruno / Claude | Criação inicial da spec |
