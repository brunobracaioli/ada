# SPEC-CTX-05: Reporting (Metrics)

**ID**: SPEC-CTX-05
**Status**: Draft
**Versão**: 0.2.0-draft
**Autor**: Bruno Bracaioli / B2 Tech
**Data**: 2026-04-22
**Master refs**: SPEC-ada-v1.3 §2.5, §4.5.1, §4.5.2, §5.1 (`daily_stats`), §11.3 (reconciliation)
**ADRs técnicos**: ADR-0104 (rf=0 em Sharpe/Sortino)
**Depends on**: SPEC-FND-01..05, SPEC-CTX-03 (Position), SPEC-CTX-04 (Order/Trade)
**Blocks**: SPEC-ORC-02 (anchoring consome daily_stats), SPEC-PAP-01, SPEC-LIV-02

---

## 1. Propósito

Bounded context de reporting: consome dados de Position, Order, Trade e computa métricas em três cadências — **tempo real** (posições abertas, PnL não realizado, saldo), **diário** (agregados via cron, persiste em `daily_stats`), e **rolling 30 dias** (Sharpe anualizado, Sortino, max drawdown, Calmar, profit factor, expectância R). Também implementa **reconciliação** entre saldo da exchange e estado interno (alerta se divergência > 1%, §11.3).

Este contexto **não executa ordens nem gera sinais** — apenas agrega, calcula, alerta. É a fonte canônica para métricas de decisão de gate (§1.3) e para o snapshot diário que será ancorado em blockchain (SPEC-ORC-02).

Outcome: `await reporter.update_daily_stats(date)` computa e persiste todas as métricas do dia; `await reporter.reconcile_balance()` compara saldo exchange vs DB e alerta se drift > 1%.

---

## 2. Escopo

### 2.1 Dentro do escopo

- Cálculos de métricas:
  - Sharpe ratio anualizado (daily returns → annual via sqrt(365))
  - Sortino ratio (downside deviation)
  - Max drawdown (% e absoluto)
  - Calmar ratio (annualized_return / max_drawdown)
  - Profit factor (gross_profit / gross_loss)
  - Expectância R (avg_win / avg_loss-weighted)
  - Win rate
- Entidade `DailyStats` (espelha `daily_stats` §5.1).
- Job diário agendado para 00:05 UTC: `update_daily_stats(yesterday)`.
- Real-time: `get_open_pnl(symbol)`, `get_account_equity()`.
- Reconciliação saldo exchange vs DB; alerta se >1% drift.
- Alerta para trade > `min_trade_alert_usdt` (§10.4, default 50 USDT).
- Helper export para relatórios (JSON / CSV).

### 2.2 Fora do escopo

- Blockchain anchoring do snapshot diário → SPEC-ORC-02.
- Dashboards Grafana → SPEC-LIV-02.
- Newsletters / emails de report → fora do MVP.
- Multi-currency P&L (tudo em USDT).
- Performance attribution (quanto PnL vem de BTC vs ETH vs SOL) — útil, mas out-of-scope para MVP; helper disponível mas não dashboardado.

---

## 3. Contratos e interfaces

### 3.1 Entidades

```python
# src/ada/domain/reporting/entities.py
from decimal import Decimal
from datetime import date as Date

from pydantic import BaseModel

class DailyStats(BaseModel):
    date: Date
    total_trades: int
    wins: int
    losses: int
    win_rate: Decimal  # 0..1
    gross_profit: Decimal
    gross_loss: Decimal  # valor absoluto (positivo)
    profit_factor: Decimal  # gross_profit / gross_loss; ∞ se gross_loss=0 → clamp em 999
    expectancy_r: Decimal
    realized_pnl: Decimal
    fees_paid: Decimal
    computed_at: datetime

class RollingMetrics(BaseModel):
    window_days: int  # 30
    sharpe_annualized: Decimal
    sortino_annualized: Decimal
    max_drawdown_pct: Decimal
    max_drawdown_abs: Decimal
    calmar: Decimal
    total_return_pct: Decimal

class BalanceSnapshot(BaseModel):
    exchange_balance_usdt: Decimal
    db_expected_usdt: Decimal
    drift_pct: Decimal
    reconciled_at: datetime
    is_drift_alert: bool  # True se abs(drift_pct) > 0.01
```

### 3.2 `Reporter` interface

```python
# src/ada/domain/reporting/reporter.py
from typing import Protocol

class Reporter(Protocol):
    async def update_daily_stats(self, target_date: Date) -> DailyStats: ...
    async def get_rolling_metrics(self, window_days: int = 30, as_of: Date | None = None) -> RollingMetrics: ...
    async def get_open_pnl(self, symbol: Symbol, current_price: Decimal) -> Decimal: ...
    async def get_account_equity(self) -> Decimal: ...
    async def reconcile_balance(self) -> BalanceSnapshot: ...
    async def should_alert_trade(self, quote_amount: Decimal) -> bool: ...
```

### 3.3 Cálculos (funções puras)

```python
# src/ada/domain/reporting/metrics.py
def compute_sharpe_annualized(
    daily_returns: list[Decimal],
    rf: Decimal = Decimal("0"),  # ADR-0104: MVP sempre usa rf=0
) -> Decimal:
    """Sharpe = (mean - rf) / stdev × sqrt(365). stdev usa ddof=1 (ADR-0102)."""

def compute_sortino_annualized(
    daily_returns: list[Decimal],
    rf: Decimal = Decimal("0"),  # ADR-0104
) -> Decimal:
    """Sortino usa downside deviation (só negative returns)."""

def compute_max_drawdown(equity_curve: list[Decimal]) -> tuple[Decimal, Decimal]:
    """Retorna (max_drawdown_pct, max_drawdown_abs). DD = (peak - trough) / peak."""

def compute_profit_factor(wins: list[Decimal], losses: list[Decimal]) -> Decimal:
    """sum(wins) / sum(|losses|). Clamp em 999 se losses == 0."""

def compute_expectancy_r(trades: list[TradeResult]) -> Decimal:
    """E = (win_rate × avg_win) - (loss_rate × avg_loss). Em unidades de R."""

def compute_calmar(annualized_return: Decimal, max_drawdown_pct: Decimal) -> Decimal:
    """Calmar = annualized_return / max_drawdown_pct. Clamp se DD=0."""
```

### 3.4 Reconciliação

```python
# src/ada/domain/reporting/reconciliation.py
async def reconcile_balance(broker: Broker, db_expected: Decimal) -> BalanceSnapshot:
    exchange = await broker.get_balance("USDT")
    drift_pct = (exchange - db_expected) / db_expected if db_expected > 0 else Decimal("0")
    is_alert = abs(drift_pct) > Decimal("0.01")
    if is_alert:
        logger.error("balance_drift_alert", extras={...})
        await alerter.send(severity=CRITICAL, text=f"drift {drift_pct:.2%}")
    return BalanceSnapshot(...)
```

### 3.5 Interação com Circuit Breaker

Após `update_daily_stats`, se `realized_pnl <= -daily_loss_limit_usdt` (§4.3.2), chamar `CircuitBreakerManager.maybe_trip(realized_pnl)` (SPEC-CTX-03).

**Razão**: CB é disparado com base em PnL diário real, não estimado. Reporting é quem tem visão consolidada.

---

## 4. Comportamento

### 4.1 Invariantes

- [ ] `DailyStats.win_rate ∈ [0, 1]`.
- [ ] `DailyStats.profit_factor >= 0` (clamp em 999 se gross_loss = 0).
- [ ] `DailyStats.wins + losses == total_trades` (todo trade é win ou loss; draws contam como loss por convenção).
- [ ] `max_drawdown_pct ∈ [0, 1]`.
- [ ] Cálculos são funções puras — dada a mesma série, mesmo output (determinismo).
- [ ] Decimal precision preservada em todas as operações (nunca float).
- [ ] Daily stats job é idempotente: rerun para mesma data overwrite linha existente.
- [ ] Reconciliação usa **saldo total** (USDT disponível + notional em BTC/ETH/SOL abertos), não só USDT livre.

### 4.2 Fluxo do job diário

```
async def update_daily_stats(target_date: Date):
    # 1. Query positions closed no dia target
    closed_positions = await position_repo.find_closed_in_date(target_date)

    # 2. Separar wins/losses
    wins = [p for p in closed_positions if p.pnl_quote > 0]
    losses = [p for p in closed_positions if p.pnl_quote <= 0]

    # 3. Computar agregados
    stats = DailyStats(
        date=target_date,
        total_trades=len(closed_positions),
        wins=len(wins),
        losses=len(losses),
        win_rate=Decimal(len(wins)) / max(len(closed_positions), 1),
        gross_profit=sum(p.pnl_quote for p in wins),
        gross_loss=abs(sum(p.pnl_quote for p in losses)),
        profit_factor=compute_profit_factor(
            [p.pnl_quote for p in wins],
            [p.pnl_quote for p in losses],
        ),
        expectancy_r=compute_expectancy_r([...]),
        realized_pnl=sum(p.pnl_quote for p in closed_positions),
        fees_paid=sum(p.fees_paid for p in closed_positions),
        computed_at=now_utc(),
    )

    # 4. Persistir (upsert por date PK)
    await daily_stats_repo.upsert(stats)

    # 5. Trigger CB se necessário
    await cb_manager.maybe_trip(stats.realized_pnl)

    return stats
```

### 4.3 Rolling metrics

Para rolling 30d:
1. Query `daily_stats` dos últimos 30 dias.
2. Construir equity curve acumulada.
3. Derivar daily returns (% change).
4. Aplicar funções puras.

Helper cacheável em Redis com TTL de 1h (métricas rolling mudam pouco mid-day).

### 4.4 Reconciliação

Chamada em cada ciclo (SPEC-ORC-01) após execute:
- Custo: 1 request à exchange + 1 query DB.
- Se drift > 1%: alert CRITICAL + persist em tabela `reconciliation_log` (nova) para auditoria.

---

## 5. Dados

### 5.1 Tabela `daily_stats` (§5.1 — já criada em SPEC-FND-02)

### 5.2 Nova tabela (proposta): `reconciliation_log`

Migration `alembic/versions/0003_reconciliation_log.py`:
```sql
CREATE TABLE reconciliation_log (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reconciled_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    exchange_balance    NUMERIC(20,8) NOT NULL,
    db_expected         NUMERIC(20,8) NOT NULL,
    drift_pct           NUMERIC(10,6) NOT NULL,
    alerted             BOOLEAN NOT NULL DEFAULT FALSE
);
CREATE INDEX idx_recon_time ON reconciliation_log (reconciled_at DESC);
```

Se Bruno preferir não adicionar tabela, log estruturado é suficiente. Ver OQ-02.

### 5.3 Fixtures

- `tests/fixtures/reporting/positions_day_wins_losses.json` — 10 positions fechadas de BTC/ETH/SOL com mix.
- `tests/fixtures/reporting/equity_curve_30d.json` — 30 dias sintéticos para testar Sharpe/Sortino/DD.
- `tests/fixtures/reporting/analytical_sharpe_known.json` — série de retornos com Sharpe calculável analiticamente (ex: 1% diário constante → σ=0 → ∞; 1 dia +1% e 1 dia -1% → σ=1%, sharpe=0).

---

## 6. Edge cases e modos de falha

| Cenário | Comportamento esperado | Observabilidade |
|---------|------------------------|-----------------|
| Zero trades no dia | `DailyStats` com todos zero, `profit_factor=0`, `win_rate=0`. Linha persiste (histórico contínuo) | log INFO |
| `gross_loss == 0` (apenas wins) | `profit_factor` clamp em 999 | — |
| `max_drawdown` com equity curve monotônica crescente | DD = 0 | — |
| Equity curve com ponto único | Sharpe/Sortino indefinidos; return `NaN` → clamp em 0 com warning | log WARN |
| Job diário falha mid-execution | Retry no próximo dia; gap fica; alerta operacional | Sentry |
| Reconciliação durante trade parcial | Drift temporário até fill completar; threshold 1% tolera | log DEBUG |
| Saldo exchange retorna erro | Reconciliation skip com log WARN; próximo ciclo tenta de novo | — |
| Clock skew ou DST (não aplicável UTC) | UTC sempre; sem issue | — |
| Daily stats para data futura | Validator rejeita; raise ValueError | Sentry |
| Daily stats pra data >60d atrás | Permite (backfill histórico manual); sem restrição | — |

---

## 7. Critérios de aceitação

- [ ] `pytest tests/unit/reporting/` passa 100%.
- [ ] Cálculos testados com casos analíticos:
  - Sharpe de 10 retornos +1% const → σ=0 → valor especial ou raise.
  - Sharpe de alternância ±1% → 0 (mean=0).
  - Max DD de `[100, 120, 100, 80, 100]` → 33.3%.
  - Profit factor de wins=[10,5,5], losses=[-4,-3] → 20/7 ≈ 2.857.
- [ ] `mypy --strict src/ada/domain/reporting/` = 0 erros.
- [ ] Cobertura ≥ 85% em `src/ada/domain/reporting/`.
- [ ] Job diário: rodar 2x com mesma data → 1 linha em `daily_stats` (upsert).
- [ ] Reconciliação com drift 0.5% → no alert; 1.5% → alert.
- [ ] CB trip chamado quando `realized_pnl <= -5 USDT` (default).
- [ ] CLI `ada reports daily --date=2026-04-22` imprime stats do dia.
- [ ] CLI `ada reports rolling --days=30` imprime métricas rolling.

---

## 8. Plano de testes

### 8.1 Unit

- `test_compute_sharpe_known_returns` (parametrized)
- `test_compute_sharpe_zero_stdev_handled`
- `test_compute_sortino_only_downside`
- `test_compute_max_drawdown_various_curves` (parametrized)
- `test_compute_max_drawdown_monotonic_is_zero`
- `test_compute_profit_factor_no_losses_clamp`
- `test_compute_expectancy_r`
- `test_compute_calmar_zero_dd_clamp`
- `test_daily_stats_zero_trades_zeroed`
- `test_daily_stats_upsert_idempotent`
- `test_reconciliation_no_drift_no_alert`
- `test_reconciliation_above_threshold_alerts`
- `test_daily_stats_triggers_cb_on_loss_breach`

### 8.2 Integration

- `test_daily_job_end_to_end` (DB + fixtures de positions fechadas)
- `test_rolling_cache_populated` (Redis)

### 8.3 Property-based

- `@given(equity_curves)`: `max_drawdown_pct ∈ [0, 1]` sempre.
- `@given(random_trades)`: `wins + losses == total_trades`.
- `@given(returns)`: Sharpe é invariante sob escalamento uniforme (Sharpe(a*x) == Sharpe(x) para a>0).

### 8.4 E2E

Parte de SPEC-PAP-01 (validação de métricas contra 100+ paper trades).

---

## 9. Notas de implementação

### 9.1 Arquivos a criar

- `src/ada/domain/reporting/__init__.py`
- `src/ada/domain/reporting/entities.py`
- `src/ada/domain/reporting/metrics.py`
- `src/ada/domain/reporting/reporter.py`
- `src/ada/domain/reporting/reconciliation.py`
- `src/ada/domain/reporting/alerter.py` (Protocol — implementação default log-only; canal externo em SPEC-OPS-03)
- `src/ada/infrastructure/persistence/repositories/daily_stats.py`
- `alembic/versions/0003_reconciliation_log.py` (se OQ-02 resolver criar)
- Tests e fixtures

### 9.2 Padrões a seguir

- **Decimal em tudo**; numpy apenas para cálculos vetorizados internos, converter na saída.
- **Funções puras para métricas** — facilita testes analíticos.
- **Cacheamento de rolling metrics em Redis** com TTL de 1h.
- **Job diário usa `asyncio.create_task`** ou Cloud Scheduler separado (em SPEC-OPS-01).
- **Alerter Protocol**: implementação default é log-only; canal real (Slack/Discord) plugs in em SPEC-OPS-03.

### 9.3 Anti-padrões e pitfalls

- **Não misturar realizado e não realizado** — `DailyStats.realized_pnl` só soma positions fechadas no dia.
- **Não usar `timedelta(hours=24)` para "próximo dia"** — use `date + timedelta(days=1)` (respeita DST, que não importa em UTC mas é hábito).
- **Não arredondar Decimals em cálculos intermediários** — preservar precisão até saída final.
- **Não assumir ordem de `positions` retornadas** — sempre ordenar por `entry_time`.
- **Não executar daily job antes de meia-noite UTC + buffer** — use 00:05 UTC para dar folga a fills late.

### 9.4 Dependências

Já declaradas. Para cálculos, `numpy` é suficiente; `scipy` seria overkill.

---

## 10. Open questions

- **OQ-01**: ~~Risk-free rate (rf) em Sharpe/Sortino — 0 ou SELIC?~~ **RESOLVED** via ADR-0104 (2026-04-22): `rf=0` no MVP. Qualificação explícita ("rf=0") obrigatória em reporting externo.
- **OQ-02**: Criar tabela `reconciliation_log` ou apenas log estruturado? Proposta: **tabela** (queryável, útil para audit em SPEC-ORC-02). Migration 0003.
- **OQ-03**: Threshold de reconciliação 1% (§11.3)? Proposta: **1%** (master); considerar ajuste para 0.5% em prod após observar volatilidade real.
- **OQ-04**: Rolling window 30 dias (default) — configurável? Proposta: **sim**, parâmetro; defaults 7/30/90.
- **OQ-05**: Dashboard — Grafana Cloud vs Metabase sobre Supabase? Fora deste spec; Phase 3 (SPEC-LIV-02).

---

## 11. Changelog

| Versão | Data | Autor | Mudança |
|--------|------|-------|---------|
| 0.2.0-draft | 2026-04-22 | Bruno / Claude | Resolvida OQ-01 (ADR-0104: rf=0 em Sharpe/Sortino). Assinaturas em §3.3 atualizadas com comentário inline. Referência cruzada a ADR-0102 (ddof=1) em `compute_sharpe_annualized`. |
| 0.1.0-draft | 2026-04-22 | Bruno / Claude | Criação inicial da spec |
