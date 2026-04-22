# ADR-0102: ddof=1 (correção de Bessel) em stdev para z-scores

**Status**: Accepted
**Data**: 2026-04-22
**Autor**: Bruno Bracaioli / B2 Tech
**Related specs**: SPEC-CTX-02 §3 (indicadores), §4.1 (invariantes), OQ-04
**Related ADRs**: —

---

## Context

SPEC-CTX-02 OQ-04 perguntava: qual `ddof` (delta degrees of freedom) usar no cálculo de `stdev` dentro das funções `compute_price_zscore`, `compute_volume_zscore` e quaisquer outros z-scores? Opções:

- `ddof=0`: stdev populacional (divisor `N`). Trata a janela observada como a população inteira.
- `ddof=1`: stdev amostral com correção de Bessel (divisor `N-1`). Estimador unbiased de stdev populacional quando a janela é tratada como amostra.

A escolha afeta numericamente o z-score, especialmente para janelas pequenas (`N=60`). A diferença cai com `N` grande, mas a **consistência entre implementações** (live, backtest, vectorbt) é não-negociável.

## Decision

**Decidimos: `ddof=1` (Bessel, amostral) em todos os z-scores.**

Aplica-se a:
- `compute_price_zscore` (SPEC-CTX-02 §3.3)
- `compute_volume_zscore` (log-transform, ADR 11 estratégico)
- Qualquer stdev futuro usado em z-score ou em intervalo de confiança.

Implementação de referência:

```python
import numpy as np
from decimal import Decimal

def _stdev_bessel(arr: np.ndarray) -> float:
    """ADR-0102: ddof=1 (Bessel correction)."""
    return float(np.std(arr, ddof=1))
```

Em `pandas`: `series.std()` default é `ddof=1` — comportamento alinhado.

## Alternatives considered

| Opção | Prós | Contras | Rejeitada porque |
|-------|------|---------|------------------|
| **ddof=1 (Bessel)** (decidida) | Padrão quant; pandas/vectorbt default; estimador unbiased | Ligeiramente maior computação (irrelevante); levemente diferente de `numpy.std` default | — |
| ddof=0 (populacional) | Matematicamente mais simples; `numpy.std` default | Diverge de pandas/vectorbt (que são usados em backtest); z-score ficaria "maior" artificialmente (N/(N-1) menor como divisor = stdev menor = z-score maior) | Gera divergência numérica entre live e backtest |

## Consequences

### Positive
- **Alinhamento backtest/live**: vectorbt + pandas usam ddof=1 default; live replicará exatamente.
- **Padrão quant**: thresholds de z-score (`price_entry_threshold=2.0`) são interpretáveis sob convenção amostral.
- **Menor risco de overfitting numérico**: estimador unbiased é estatisticamente correto quando tratamos histórico como amostra de processo gerador.

### Negative / Trade-offs
- Implementadores precisam lembrar de passar `ddof=1` explicitamente em `np.std` (default é 0). Mitigação: helper `_stdev_bessel` centralizado em `domain/signal/indicators/_common.py`.

### Neutral
- Thresholds numéricos do §4.2.1.6 da master (ex: `price_entry_threshold=2.0`) são agnósticos à escolha — o grid search da Phase 1 (SPEC-BCK-02) vai validar o threshold ótimo sob o ddof escolhido. Importante: **não mudar ddof após grid search**, pois invalida resultados.

## References

- Wikipedia: [Bessel's correction](https://en.wikipedia.org/wiki/Bessel%27s_correction)
- pandas `Series.std` default `ddof=1`: https://pandas.pydata.org/docs/reference/api/pandas.Series.std.html
- NumPy `numpy.std` default `ddof=0`: armadilha conhecida; sempre passar explícito.

## Changelog

| Data | Autor | Mudança |
|------|-------|---------|
| 2026-04-22 | Bruno / Claude | Criação (Accepted) |
