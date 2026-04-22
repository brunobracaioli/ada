# ADR-0103: PaperBroker usa slippage fixo 0.03% (sem modulação por RVOL)

**Status**: Accepted
**Data**: 2026-04-22
**Autor**: Bruno Bracaioli / B2 Tech
**Related specs**: SPEC-CTX-04 §3.4 (PaperBroker), OQ-02
**Related ADRs**: —

---

## Context

SPEC-CTX-04 OQ-02 perguntava: o `PaperBroker` aplica slippage **fixo 0.03%** (conforme SPEC-ada-v1.3 §9.1 literal) ou **modulado por RVOL** (espelhando o modelo de backtest §8.4, que aplica 0.02% se RVOL>=1.0 e 0.05% se RVOL<1.0)?

Há tensão de coerência:
- Se paper é mais pessimista que backtest em alguns regimes e mais otimista em outros, a comparação "paper matches backtest?" fica ruidosa.
- Se replicamos o modelo do backtest em paper, acabamos testando o modelo em vez do sistema operacional.

## Decision

**Decidimos: PaperBroker usa slippage fixo `Decimal("0.0003")` (0.03% por lado), independente de RVOL.**

Implementação em `PaperBroker.submit_market_order`:

```python
# ADR-0103: slippage fixo 0.03% (master §9.1)
slippage_rate = Decimal("0.0003")
if side == Side.BUY:
    avg_fill_price = market_price * (Decimal("1") + slippage_rate)
else:
    avg_fill_price = market_price * (Decimal("1") - slippage_rate)
```

## Alternatives considered

| Opção | Prós | Contras | Rejeitada porque |
|-------|------|---------|------------------|
| **Fixo 0.03%** (decidida) | Literal à master §9.1; simples; paper foca em bugs operacionais, não refino estatístico | Pode ser otimista em regime RVOL<1.0 | — |
| RVOL-dependente (espelha §8.4) | Consistência metodológica com backtest | Requer alterar master §9.1 via changelog; adiciona dependência do PaperBroker em cálculo de RVOL (coupling indesejado entre execution e signal); mistura objetivos de paper (operacional) e backtest (estatístico) | Acoplamento e divergência do master sem ganho claro |
| Slippage dinâmico baseado em orderbook Bybit (profundidade) | Realismo máximo | Complexidade desproporcional; requer WebSocket orderbook; fora do MVP | Overkill |

## Consequences

### Positive
- **Implementação trivial**: PaperBroker não precisa conhecer RVOL nem consultar sinais.
- **Separação de concerns**: execution é execution; modelagem estatística é responsabilidade de backtest.
- **Paper pessimista**: 0.03% > 0.02% base do backtest — cenário conservador para validação operacional.
- **Auditabilidade**: um valor único, fácil de documentar e comparar.

### Negative / Trade-offs
- Paper pode ser menos pessimista que backtest em regimes RVOL<1.0 (0.03% < 0.05%). Implicação: se paper validar edge em dados que por acaso caíram em maioria RVOL<1.0, pode superestimar sistema real. Mitigação: monitorar distribuição de RVOL durante paper trading (SPEC-PAP-01); se viés for visível, reavaliar em spec futura.
- Divergência metodológica documentada: backtest e paper **não** têm slippage idêntico. Acceptable porque têm objetivos distintos.

### Neutral
- Fee rate (0.1% taker, §9.1) continua igual em ambos.

## References

- SPEC-ada-v1.3 §9.1 (paper slippage)
- SPEC-ada-v1.3 §8.4 (backtest slippage RVOL-dependent)
- SPEC-CTX-04 §3.4, §4.2

## Changelog

| Data | Autor | Mudança |
|------|-------|---------|
| 2026-04-22 | Bruno / Claude | Criação (Accepted, leitura literal do master §9.1) |
