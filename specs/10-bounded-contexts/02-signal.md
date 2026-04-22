# SPEC-CTX-02: Signal (Indicators + Composite Rules)

**ID**: SPEC-CTX-02
**Status**: Draft
**Versão**: 0.2.0-draft
**Autor**: Bruno Bracaioli / B2 Tech
**Data**: 2026-04-22
**Master refs**: SPEC-ada-v1.3 §2.2, §4.2 inteiro (incluindo §4.2.1, §4.2.2, §4.2.3 — todas subseções), §5.1 (`signals`), ADRs 10, 11, 12
**ADRs técnicos**: ADR-0101 (regime filter scope), ADR-0102 (ddof=1 Bessel)
**Depends on**: SPEC-FND-01..05, SPEC-CTX-01 (candles)
**Blocks**: SPEC-CTX-03 (risk valida sinal), SPEC-ORC-01 (cycle orquestra signal → risk → execution), SPEC-BCK-01 (backtest reusa motor de sinal)

---

## 1. Propósito

Bounded context que consome candles 15min e produz `Signal` (ENTER_LONG | EXIT_LONG | STOP_LONG | HOLD) via **composite signal**: price z-score **e** volume shock (volume z-score + RVOL) **e** liquidez mínima devem alinhar para gerar ENTER_LONG. Implementa a tese central da estratégia (§1.2) — mean reversion de preço só é operada quando confirmada por volume.

Este é o spec **mais denso conceitualmente** da Onda A. Ler §4.2 inteiro da master antes de implementar é mandatório; qualquer desvio desta spec é desvio da tese estatística que está sendo validada.

Outcome: `await engine.generate(symbol, candles)` retorna um `Signal` com `signal_type`, `signal_strength`, `triggered_rules` e `IndicatorSnapshot` completo — persistido em `signals` com todos os indicadores para análise post-hoc (§4.2.3.4).

---

## 2. Escopo

### 2.1 Dentro do escopo

- Entidades: `Signal`, `SignalType`, `SignalStrength`, `IndicatorSnapshot` conforme §4.2.2.
- Indicadores:
  - `price_zscore` (§4.2.1.1)
  - `volume_zscore` com log-transform (§4.2.1.2, ADR 11)
  - `rvol` (§4.2.1.3)
  - `vwap` + `vwap_deviation` (§4.2.1.4)
  - `volume_shock` (§4.2.1.5, derivado)
- Motor `SignalEngine` que orquestra indicadores + regras.
- Regras:
  - Entrada (FLAT → ENTER_LONG) §4.2.3.1
  - Saída (LONG → EXIT/STOP/HOLD) §4.2.3.2 incluindo time stop §4.2.3.2 nota (`max_hold_candles`, ADR 12)
  - Regime filter §4.2.3.3 (rvol ≥ 5.0 → HOLD + alerta)
- Mapping `triggered_rules` count → `SignalStrength`.
- Persistência de Signal com snapshot completo (tabela `signals`, §5.1).

### 2.2 Fora do escopo

- Grid search de parâmetros → SPEC-BCK-02.
- A/B test vs baseline price-only (v1.1) → SPEC-BCK-03.
- Validação de risk limits → SPEC-CTX-03.
- ML / adaptive models — explicitamente fora do MVP (§1.4).
- Estado cross-symbol (correlação BTC/ETH) — fora do MVP.

---

## 3. Contratos e interfaces

### 3.1 Entidades (§4.2.2 literal da master)

```python
# src/ada/domain/signal/entities.py
from datetime import datetime
from decimal import Decimal
from enum import Enum

from pydantic import BaseModel, ConfigDict

class SignalType(str, Enum):
    ENTER_LONG = "enter_long"
    EXIT_LONG = "exit_long"
    STOP_LONG = "stop_long"
    HOLD = "hold"

class SignalStrength(str, Enum):
    NONE = "none"
    WEAK = "weak"          # 1 indicador triggered
    MODERATE = "moderate"  # 2
    STRONG = "strong"      # 3
    VERY_STRONG = "very_strong"  # 4+

class IndicatorSnapshot(BaseModel):
    model_config = ConfigDict(frozen=True)
    price_zscore: Decimal
    volume_zscore: Decimal
    log_volume_zscore: Decimal  # exposto explicitamente para rastreio
    rvol: Decimal
    vwap: Decimal
    vwap_deviation: Decimal
    volume_shock: bool
    quote_volume: Decimal

class Signal(BaseModel):
    model_config = ConfigDict(frozen=True)
    id: UUID | None = None  # atribuído na persistência
    symbol: Symbol
    signal_type: SignalType
    signal_strength: SignalStrength
    generated_at: datetime
    candle_close_time: datetime  # close_time do candle que gerou o signal
    price_reference: Decimal     # close do candle de referência
    indicators: IndicatorSnapshot
    triggered_rules: list[str]
    metadata: dict  # params usados (dump de StrategyParams)
```

### 3.2 Interface do motor

```python
# src/ada/domain/signal/engine.py
from typing import Protocol

class SignalEngine(Protocol):
    async def generate(
        self,
        symbol: Symbol,
        candles: list[Candle],
        current_state: PositionState,  # FLAT | LONG (vindo do Redis, SPEC-FND-04)
    ) -> Signal: ...
```

### 3.3 Indicadores (assinaturas)

```python
# src/ada/domain/signal/indicators/price_zscore.py
def compute_price_zscore(closes: list[Decimal], window: int) -> Decimal:
    """
    returns[t] = ln(close[t] / close[t-1])
    μ = mean(returns[t-N : t])
    σ = stdev(returns[t-N : t], ddof=1)  # ADR-0102: Bessel correction
    price_zscore[t] = (returns[t] - μ) / σ
    Retorna o z-score do último retorno. Raise ValueError se len(closes) < window + 2.
    """
```

**Razão**: todos os stdev em z-scores usam `ddof=1` (correção de Bessel). Helper `_stdev_bessel` em `domain/signal/indicators/_common.py` centraliza a chamada e previne regressão (`np.std` default é `ddof=0`). Ver ADR-0102.

```python
# src/ada/domain/signal/indicators/volume_zscore.py
def compute_volume_zscore(quote_volumes: list[Decimal], window: int) -> tuple[Decimal, Decimal]:
    """
    log_volume[t] = ln(quote_volume[t] + 1)
    Retorna (zscore_log, zscore_raw). ADR 11: zscore_log é o canônico.
    """
```

```python
# src/ada/domain/signal/indicators/rvol.py
def compute_rvol(quote_volumes: list[Decimal], window: int) -> Decimal: ...
```

```python
# src/ada/domain/signal/indicators/vwap.py
def compute_vwap_and_deviation(
    highs: list[Decimal],
    lows: list[Decimal],
    closes: list[Decimal],
    quote_volumes: list[Decimal],
    window: int,
) -> tuple[Decimal, Decimal]:
    """Retorna (vwap, vwap_deviation = (close - vwap) / vwap)."""
```

```python
# src/ada/domain/signal/indicators/composite.py
def is_volume_shock(
    volume_zscore_log: Decimal,
    rvol: Decimal,
    vol_shock_threshold: Decimal,
    rvol_min_threshold: Decimal,
) -> bool: ...

def map_strength(triggered_count: int) -> SignalStrength: ...
```

### 3.4 Regras

```python
# src/ada/domain/signal/rules.py
def evaluate_entry(
    indicators: IndicatorSnapshot,
    params: StrategyParams,
) -> tuple[SignalType, SignalStrength, list[str]]:
    """
    Retorna (signal_type, strength, triggered_rules).
    Implementa §4.2.3.1 literal. HOLD se alguma condição obrigatória falhar.
    """

def evaluate_exit(
    indicators: IndicatorSnapshot,
    candles_since_entry: int,
    params: StrategyParams,
) -> tuple[SignalType, SignalStrength, list[str]]:
    """
    Implementa §4.2.3.2. Ordem de avaliação:
    1. price_zscore >= price_exit_threshold → EXIT (mean_reversion_completed)
    2. price_zscore <= -price_stop_threshold → STOP (stop_loss_zscore)
    3. candles_since_entry > max_hold_candles → EXIT (time_stop)
    4. HOLD
    """

def is_regime_filter_active(indicators: IndicatorSnapshot, params: StrategyParams) -> bool:
    """§4.2.3.3 — rvol >= rvol_regime_filter (default 5.0)."""
```

---

## 4. Comportamento

### 4.1 Invariantes

- [ ] `evaluate_entry` **nunca** retorna ENTER_LONG se alguma das 3 condições obrigatórias (§4.2.3.1) não for satisfeita. **Razão**: tese central da estratégia.
- [ ] `price_zscore` usa log-returns (`ln(close[t]/close[t-1])`), não retornos simples. **Razão**: §4.2.1.1.
- [ ] `volume_zscore` usa log-transform (`ln(quote_volume + 1)`) antes do z-score. **Razão**: ADR 11 (cripto volume é log-normal).
- [ ] Regime filter tem precedência sobre entry rules — se `rvol >= 5.0`, sempre HOLD + alert, independente de outras condições.
- [ ] Time stop (`max_hold_candles`) é obrigatório (ADR 12) — nenhuma position pode ficar aberta >12 candles (3h) sem EXIT forçado.
- [ ] Signal é imutável após criação (`ConfigDict(frozen=True)`).
- [ ] Sinal é persistido **antes** de ir para Risk Context (§4.2.3.4 rastreabilidade).

### 4.2 Fluxo do motor

```
async def generate(symbol, candles, current_state) -> Signal:
    # 1. Computa indicadores a partir dos últimos N candles
    snapshot = compute_all_indicators(candles, self.params)

    # 2. Regime filter — ADR-0101: bloqueia apenas entries, não exits.
    regime_active = is_regime_filter_active(snapshot, self.params)
    if regime_active:
        emit_operational_alert(symbol, "regime_filter_active", snapshot)
        if current_state.side == "flat":
            return build_signal(HOLD, NONE, ["regime_filter"], snapshot)
        # else (state LONG): cai no branch de evaluate_exit normal —
        # prioriza saída (§4.3.2 master), não bloqueia EXIT/STOP.

    # 3. Branch por estado
    if current_state.side == "flat":
        signal_type, strength, rules = evaluate_entry(snapshot, self.params)
    else:  # long
        candles_since_entry = compute_candles_since(current_state.entry_candle_close_time, candles)
        signal_type, strength, rules = evaluate_exit(snapshot, candles_since_entry, self.params)

    return build_signal(signal_type, strength, rules, snapshot)
```

**Razão (regime filter em LONG)**: ADR-0101. §4.2.3.3 da master diz "em vez de entrar, gera HOLD" — leitura literal limita o filtro a entries. Stop_loss via `price_zscore <= -price_stop_threshold` continua protegendo contra crashes reais; time_stop (`max_hold_candles=12`) bound a exposure total.

### 4.3 Pseudo-código de `evaluate_entry` (literal da §4.2.3.1)

```python
def evaluate_entry(indicators, params):
    triggered = []

    # Condição obrigatória 1: price_zscore <= -price_entry_threshold
    if indicators.price_zscore <= -params.price_entry_threshold:
        triggered.append("price_oversold")
    else:
        return HOLD, NONE, []

    # Condição obrigatória 2: volume_shock
    if indicators.volume_shock:
        triggered.append("volume_shock")
    else:
        return HOLD, NONE, triggered

    # Condição obrigatória 3: liquidez absoluta
    if indicators.quote_volume < params.min_quote_volume_abs:
        return HOLD, NONE, triggered

    # Bonus (contribui para strength, não obrigatório)
    if indicators.vwap_deviation <= params.vwap_max_deviation:
        triggered.append("below_vwap")
    if indicators.rvol >= Decimal("2.0"):
        triggered.append("high_activity")

    strength = map_strength(len(triggered))
    return ENTER_LONG, strength, triggered
```

**Razão**: pseudo-código vem **literal da master §4.2.3.1**. Implementação deve bater linha a linha.

### 4.4 Mapping de strength

| Triggered rules count | SignalStrength |
|-----------------------|----------------|
| 0 | NONE |
| 1 | WEAK |
| 2 | MODERATE |
| 3 | STRONG |
| 4+ | VERY_STRONG |

### 4.5 Persistência

Signal é persistido em `signals` com todo `IndicatorSnapshot` inline (precisão NUMERIC(10,4) para ratios, NUMERIC(20,8) para preços conforme §5.1). `metadata` JSONB inclui dump completo de `StrategyParams` usado.

---

## 5. Dados

### 5.1 Tabela `signals` (já criada em SPEC-FND-02)

Colunas obrigatórias: todas da §5.1 master — `price_zscore`, `volume_zscore`, `rvol`, `vwap`, `vwap_deviation`, `volume_shock`, `quote_volume`, `triggered_rules` (ARRAY), `metadata` (JSONB).

### 5.2 Fixtures

- `tests/fixtures/signal/gaussian_returns.json` — 100 retornos de distribuição gaussiana conhecida; z-score do último deve ser computável analiticamente.
- `tests/fixtures/signal/synthetic_oversold_volume_shock.json` — cenário que deve disparar ENTER_LONG STRONG.
- `tests/fixtures/signal/synthetic_price_only.json` — cenário com price_zscore baixo mas sem volume_shock; deve retornar HOLD.
- `tests/fixtures/signal/synthetic_regime_filter.json` — rvol=6.0; deve retornar HOLD regardless of price.
- `tests/fixtures/signal/synthetic_time_stop.json` — LONG aberto há 13 candles; deve retornar EXIT_LONG time_stop.

---

## 6. Edge cases e modos de falha

| Cenário | Comportamento esperado | Observabilidade |
|---------|------------------------|-----------------|
| Candles insuficientes (< N_price + 2) | Raise `InsufficientDataError`; ciclo aborta | log ERROR + métrica |
| `quote_volume` zero em um candle (mercado morto exato) | `log_volume` = ln(0+1) = 0; z-score computa; tratado como outlier | — |
| Preços idênticos em toda a janela | stdev de retornos = 0 → z-score infinito. Raise `ZeroStdDeviationError`; ciclo aborta com log CRITICAL | Sentry |
| `stdev` de volume log = 0 | Mesmo tratamento que acima (improbável em prática) | — |
| `rvol` negativo (impossível se quote_volume ≥ 0) | Property test previne | — |
| `max_hold_candles` configurado como 0 ou negativo | Validado em `StrategyParams` model_validator; raise no startup | — |
| Entry signal com `triggered_rules == []` (não deveria acontecer) | Invariante violada; raise `InconsistentSignalError` | Sentry CRITICAL |
| LONG state em Redis mas entry_candle_close_time null | Raise `CorruptPositionStateError`; SPEC-CTX-05 faz reconciliation | Sentry |

---

## 7. Critérios de aceitação

- [ ] `pytest tests/unit/signal/` passa com 100%.
- [ ] Indicadores testados com casos conhecidos analiticamente:
  - [ ] Série gaussiana N(0,1) de 1000 pontos: z-score computado tem |valor| ≤ 3 em >99% dos casos.
  - [ ] Série constante: stdev = 0 → raise específico.
  - [ ] VWAP de volume uniforme = média aritmética dos typical_prices.
  - [ ] RVOL de volume uniforme = 1.0.
- [ ] `evaluate_entry` com fixture `synthetic_oversold_volume_shock` retorna ENTER_LONG STRONG e `triggered_rules` esperados.
- [ ] `evaluate_entry` com `synthetic_price_only` retorna HOLD NONE.
- [ ] `is_regime_filter_active` com rvol=5.1 retorna True; com rvol=4.9 retorna False.
- [ ] `evaluate_exit` com time_stop fixture retorna EXIT_LONG com rule `time_stop`.
- [ ] `mypy --strict src/ada/domain/signal/` = 0 erros.
- [ ] Cobertura ≥ 90% em `src/ada/domain/signal/` (é o bounded context mais crítico).
- [ ] Persistência: round-trip Signal → DB → Signal preserva Decimal precision e triggered_rules exato.
- [ ] `strategy_params.py` tem model_validator que rejeita valores absurdos (negative thresholds, max_hold_candles <= 0, etc.).

---

## 8. Plano de testes

### 8.1 Unit

Indicadores (todos com fixtures analíticas):
- `test_price_zscore_gaussian_returns`
- `test_price_zscore_constant_price_raises`
- `test_volume_zscore_log_transform`
- `test_volume_zscore_rejects_raw_when_distribution_non_gaussian` (property-based)
- `test_rvol_uniform_volume_equals_one`
- `test_rvol_spike_greater_than_one`
- `test_vwap_uniform_volume`
- `test_vwap_deviation_sign`
- `test_is_volume_shock_both_conditions`
- `test_map_strength_boundaries`

Regras:
- `test_evaluate_entry_all_mandatory_met_enter_long`
- `test_evaluate_entry_price_only_no_volume_hold`
- `test_evaluate_entry_volume_only_no_price_hold`
- `test_evaluate_entry_insufficient_liquidity_hold`
- `test_evaluate_entry_strength_weak_moderate_strong_very_strong` (parametrized)
- `test_evaluate_exit_mean_reversion_completed`
- `test_evaluate_exit_stop_loss_zscore`
- `test_evaluate_exit_time_stop`
- `test_evaluate_exit_hold_when_none_matches`
- `test_regime_filter_precedence_over_entry` (rvol=6 + price=-5 → HOLD)
- `test_regime_filter_precedence_over_exit`: mesmo em LONG, regime filter pode apenas gerar HOLD? (ADR OQ — ver abaixo)

Motor:
- `test_engine_flat_state_calls_entry`
- `test_engine_long_state_calls_exit`
- `test_engine_persists_signal_with_full_snapshot`

### 8.2 Integration

- `test_signal_persistence_roundtrip`: gerar Signal, persistir, re-ler, comparar.

### 8.3 Property-based

- `@given(gaussian_series)`: z-score média ≈ 0, stdev ≈ 1.
- `@given(random_indicator_snapshots)`: `evaluate_entry` nunca retorna ENTER_LONG com triggered_rules vazio.
- `@given(random_candles, random_state)`: `generate()` sempre retorna um Signal válido (não raise em happy paths).

### 8.4 E2E

Parte de SPEC-ORC-01.

---

## 9. Notas de implementação

### 9.1 Arquivos a criar

- `src/ada/domain/signal/__init__.py`
- `src/ada/domain/signal/entities.py`
- `src/ada/domain/signal/indicators/__init__.py`
- `src/ada/domain/signal/indicators/price_zscore.py`
- `src/ada/domain/signal/indicators/volume_zscore.py`
- `src/ada/domain/signal/indicators/rvol.py`
- `src/ada/domain/signal/indicators/vwap.py`
- `src/ada/domain/signal/indicators/composite.py`
- `src/ada/domain/signal/rules.py`
- `src/ada/domain/signal/engine.py`
- `src/ada/domain/signal/exceptions.py` (`InsufficientDataError`, `ZeroStdDeviationError`, `InconsistentSignalError`)
- `src/ada/infrastructure/persistence/repositories/signals.py` (implementação)
- Tests em `tests/unit/signal/` + fixtures em `tests/fixtures/signal/`

### 9.2 Padrões a seguir

- **numpy por dentro, Decimal na borda**: indicadores computam com numpy `float64` para performance (precisão 15 dígitos, suficiente), convertem para Decimal no retorno. **Justificativa**: vectorbt precisa de numpy; precisão de Decimal em stdev/zscore é overkill.
- **Função pura**: cada indicador é função pura (sem I/O, sem side effects) — trivial de testar e reusar em backtest.
- **Regras como funções puras** também — snapshot + params → decisão.
- **Motor com DI**: `SignalEngine.__init__(params, repository, alerter)` — params injetados facilita grid search em backtest.
- **Logs estruturados**: cada indicator computation pode ser DEBUG; cada signal generated é INFO com `extras={signal_type, signal_strength, triggered_rules}`.

### 9.3 Anti-padrões e pitfalls

- **Não usar retornos aritméticos** (`(close[t] - close[t-1]) / close[t-1]`) em lugar de log-returns. Master §4.2.1.1 exige `ln(close[t]/close[t-1])`.
- **Não esquecer `+ 1` no log de volume** (evita log(0) em candle sem trades).
- **Não usar `np.std(..., ddof=0)`** sem decidir — z-score convencional usa `ddof=1` (amostra). Fixar no código com comentário **Razão**.
- **Não emitir ENTER_LONG em SignalEngine se Risk Context ainda vai vetar** — é responsabilidade do Risk (SPEC-CTX-03). Signal engine diz "quer entrar"; Risk diz "pode entrar".
- **Não persistir Signal em lugar diferente do fluxo do cycle** — SPEC-ORC-01 orquestra.

### 9.4 Dependências

Já declaradas em SPEC-FND-01: `numpy`, `pandas`, `pydantic`. Nenhuma nova.

---

## 10. Open questions

- **OQ-01**: ~~Regime filter ativo em state LONG também?~~ **RESOLVED** via ADR-0101 (2026-04-22): regime filter bloqueia apenas entries; exits seguem avaliação normal.
- **OQ-02**: `operational_alert` do regime filter vai para onde? Slack/Discord? Proposta: logger WARN + métrica dedicada. Canal externo vira ADR futuro quando `ops-03` existir.
- **OQ-03**: Cálculo de `candles_since_entry` — pela `entry_candle_close_time` no Redis ou por query em Postgres? Proposta: **Redis** (performance; Postgres é auditoria).
- **OQ-04**: ~~`ddof` (delta degrees of freedom) em stdev — 0 ou 1?~~ **RESOLVED** via ADR-0102 (2026-04-22): `ddof=1` (Bessel) em todos os z-scores; helper centralizado previne regressão.
- **OQ-05**: Devemos calcular `log_volume_zscore` e `volume_zscore` (raw) ambos, ou só log? Master §4.2.2 expõe `volume_zscore` e `log_volume_zscore` como campos distintos. Proposta: **calcular ambos**, usar log nas regras (ADR 11), expor raw só para observabilidade/análise.
- **OQ-06**: Signal `metadata` JSONB armazena dump de `StrategyParams` — qual formato? Proposta: `model.model_dump(mode="json")` (Pydantic v2 canonical).

---

## 11. Changelog

| Versão | Data | Autor | Mudança |
|--------|------|-------|---------|
| 0.2.0-draft | 2026-04-22 | Bruno / Claude | Resolvidas OQ-01 (ADR-0101: regime filter só em entries) e OQ-04 (ADR-0102: ddof=1 Bessel). Fluxo do motor em §4.2 e assinatura de `compute_price_zscore` em §3.3 atualizados. |
| 0.1.0-draft | 2026-04-22 | Bruno / Claude | Criação inicial da spec |
