# ADR-0104: Risk-free rate = 0 em Sharpe/Sortino no MVP

**Status**: Accepted
**Data**: 2026-04-22
**Autor**: Bruno Bracaioli / B2 Tech
**Related specs**: SPEC-CTX-05 §3.3 (metrics), OQ-01; SPEC-BCK-01..03 (Onda B, mesma convenção)
**Related ADRs**: —

---

## Context

SPEC-CTX-05 OQ-01 perguntava: qual **risk-free rate (rf)** usar no cálculo de Sharpe e Sortino anualizados?

Opções consideradas:
- `rf = 0`: simplicidade; cripto é global; não há "moeda base" óbvia.
- `rf = SELIC anualizada`: reflete custo de oportunidade BR; varia no tempo; requer fetch ou hardcode.
- `rf = US Treasury 3M yield`: convenção internacional; relevante para posicionamento B2B futuro; requer fetch de yield curve.

Sharpe = (μ_returns − rf) / σ_returns × √N. Com rf não-zero, o numerador diminui; Sharpe reportado cai. Para **comparação vs baseline** (estratégia v1.1 vs v1.2 em SPEC-BCK-03), rf é neutro se ambas usam o mesmo valor. Para **gate absoluto** (§1.3: "Sharpe > 1.2 walk-forward OOS"), o threshold é sensível à escolha.

## Decision

**Decidimos: `rf = 0` em todos os cálculos de Sharpe e Sortino durante o MVP (Onda A + Onda B).**

Implementação:

```python
def compute_sharpe_annualized(
    daily_returns: list[Decimal],
    rf: Decimal = Decimal("0"),  # ADR-0104: MVP uses rf=0
) -> Decimal:
    ...
```

Parâmetro `rf` fica na assinatura para futuro-proofing (Phase 5+ pode querer recomputar histórico com rf real); mas o call site no MVP sempre passa default `0` (ou omite).

**Obrigatório ao reportar Sharpe externamente** (em content, pitch deck B2B, auditoria): anotar explicitamente "*Sharpe calculado com rf=0*" como nota de rodapé. Não tentar passar como Sharpe "ajustado" sem qualificação.

## Alternatives considered

| Opção | Prós | Contras | Rejeitada porque |
|-------|------|---------|------------------|
| **rf = 0** (decidida) | Simples; universal; neutro em cripto; comparação A/B rigorosa | Sharpe absoluto levemente otimista vs convenção institucional | — |
| rf = SELIC anualizada | Aderente à realidade BR | Moeda errada (trading é em USDT, SELIC é BRL); cripto vs SELIC é apples-to-oranges; variável no tempo; irrelevante para comprador B2B internacional | Adiciona complexidade sem ganho analítico |
| rf = US Treasury 3M | Convenção institucional (Sharpe "oficial") | Requer fetch externo; muda mensalmente; thresholds do §1.3 teriam que acomodar | Overhead para MVP; pode adotar em Fase 5 para pitch B2B |

## Consequences

### Positive
- **Gate §1.3 (Sharpe > 1.2)** permanece uniforme: mesmo critério em backtest, paper e live.
- **Comparação A/B (SPEC-BCK-03)**: v1.1 vs v1.2 ambas com rf=0 — diferença observada é sinal puro, não ruído de rf.
- **Reprodutibilidade**: sem dependência de fetch externo; cálculos determinísticos.
- **Simplicidade operacional**: Reporter não precisa configurar provedor de yield curve.

### Negative / Trade-offs
- **Sharpe reportado é "generoso"**: em uma comparação com fundo tradicional que usa rf positivo, Ada aparece artificialmente melhor. Mitigação: qualificação obrigatória no reporting externo (DEC-005 exige build-in-public transparente).
- **Reavaliação futura é retroativa**: se Phase 5 mudar para rf>0, todo histórico precisa ser recomputado. Aceitável (dados brutos de trades estão no DB; recálculo é barato).

### Neutral
- **Sortino** usa mesmo `rf`: downside deviation é calculada a partir de `returns - rf`. Mantém consistência.
- **Calmar** (annualized return / max DD) não usa rf — agnóstico à decisão.

## References

- Investopedia: [Sharpe Ratio](https://www.investopedia.com/terms/s/sharperatio.asp)
- Consenso de backtesting quant: rf=0 é aceitável em MVP/research; institucional usa T-Bill.
- SPEC-ada-v1.3 §1.3 (gates), §4.5.1 (rolling metrics), DEC-005 (transparência).

## Changelog

| Data | Autor | Mudança |
|------|-------|---------|
| 2026-04-22 | Bruno / Claude | Criação (Accepted) |
