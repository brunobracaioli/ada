# ADRs — Architecture Decision Records

ADRs documentam decisões técnicas significativas tomadas durante a implementação. Complementam os **ADRs estratégicos** que vivem no §16 da `SPEC-ada-v1.3.md` (numerados 1-17).

## Numeração

- **ADRs 1-17**: estratégicos, no §16 da master. Não duplicar aqui.
- **ADRs 100+**: técnicos, surgidos durante implementação. Vivem neste diretório como `ADR-NNNN-slug.md`.

Começamos em 0100 para evitar ambiguidade com a numeração da master.

## Quando criar um ADR

- Quando uma **open question** de uma sub-spec é resolvida com impacto em múltiplos arquivos/specs.
- Quando surge uma decisão técnica que afeta a arquitetura além do escopo da sub-spec corrente.
- Quando você escolhe um caminho entre alternativas e a decisão pode ser questionada no futuro.

**Não crie ADR para**: escolha local dentro de uma spec (resolva bumpando a spec), detalhes de implementação sem trade-off real, decisão óbvia ou trivial.

## Template

Usar [`TEMPLATE.md`](./TEMPLATE.md) como base. Seções obrigatórias:
- Context
- Decision
- Consequences
- Related specs / ADRs

## Lifecycle

- `Proposed` — em discussão.
- `Accepted` — decidido e em vigor.
- `Superseded by ADR-NNNN` — substituído; manter o arquivo para histórico.
- `Deprecated` — em vigor mas descontinuado; migração em andamento.

ADRs **não são editados** após `Accepted` (exceto tipos triviais). Mudança de direção = novo ADR que supersede o antigo.

## Referência em sub-specs

Quando uma sub-spec cita um ADR, usar formato:

> **Razão**: decidido em ADR-0100 (DI wiring via factory function).

---

## Índice

| ID | Título | Status | Relacionados |
|----|--------|--------|--------------|
| [ADR-0100](ADR-0100-dependency-injection-wiring.md) | Wiring de DI via factory function (sem container) | Accepted | SPEC-ORC-01 |
| [ADR-0101](ADR-0101-regime-filter-scope.md) | Regime filter bloqueia apenas entries (não exits) | Accepted | SPEC-CTX-02 OQ-01 |
| [ADR-0102](ADR-0102-ddof-bessel-in-zscore.md) | ddof=1 (Bessel) em stdev para z-scores | Accepted | SPEC-CTX-02 OQ-04 |
| [ADR-0103](ADR-0103-paper-slippage-fixed.md) | PaperBroker slippage fixo 0.03% (sem modulação RVOL) | Accepted | SPEC-CTX-04 OQ-02 |
| [ADR-0104](ADR-0104-risk-free-rate-zero.md) | Risk-free rate = 0 em Sharpe/Sortino no MVP | Accepted | SPEC-CTX-05 OQ-01 |
