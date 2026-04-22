# ADR-0101: Regime filter (rvol >= 5.0) bloqueia apenas entries

**Status**: Accepted
**Data**: 2026-04-22
**Autor**: Bruno Bracaioli / B2 Tech
**Related specs**: SPEC-CTX-02 §4.2 (regime filter §4.2.3.3 da master), OQ-01
**Related ADRs**: —

---

## Context

SPEC-CTX-02 OQ-01 perguntava: quando o regime filter é acionado (`rvol >= rvol_regime_filter`, default 5.0), o `SignalEngine` deve retornar `HOLD` apenas quando `current_state.side == "flat"`, ou para qualquer `signal_type` (inclusive quando a posição está aberta)?

SPEC-ada-v1.3 §4.2.3.3 diz literalmente:

> Guardrail: se `rvol >= 5.0`, isso indica evento extraordinário (notícia, hack, pump & dump). **Em vez de entrar**, sistema gera HOLD e alerta operacional — mercado está em regime não modelado pela estratégia.

A frase "em vez de entrar" é não-ambígua: o filtro é sobre a ação de **entrar**. Mas implementação poderia generalizar para qualquer signal_type (mais conservador), com risco de prender position durante pump.

## Decision

**Decidimos: regime filter bloqueia apenas entries. Em state LONG, segue avaliação normal de exit.**

Concretamente, em `SignalEngine.generate`:

```python
if is_regime_filter_active(snapshot, params):
    emit_operational_alert(symbol, "regime_filter_active", snapshot)
    if current_state.side == "flat":
        return build_signal(HOLD, NONE, ["regime_filter"], snapshot)
    # else: cai no branch de evaluate_exit normal; regime filter NÃO bloqueia exit
```

A alerta operacional é emitida em **ambos os casos** (FLAT ou LONG) — operador precisa saber que regime anormal ocorreu, independente da ação tomada.

## Alternatives considered

| Opção | Prós | Contras | Rejeitada porque |
|-------|------|---------|------------------|
| **Só bloqueia entries** (decidida) | Literal à master; respeita princípio "prioriza saída" do §4.3.2; price_zscore >= stop_threshold continua dispara STOP | Pode sair em meio de pump "ruidoso" se sinal de exit disparar junto | — |
| Bloqueia qualquer signal (HOLD global) | Mais conservador; evita trading em regime desconhecido | Prende position em crise sem mecanismo de stop_loss; contradiz §4.3.2 | Viola princípio "nunca rejeita EXIT/STOP" |
| Força EXIT imediato em LONG | Protege capital em eventos extremos | Falso positivo (spike legítimo de notícia positiva) faz sair cedo; adiciona "emergency exit" não previsto na spec | Fora do escopo do MVP; overkill para filtro estatístico |

## Consequences

### Positive
- Consistente com §4.3.2 da master: "EXIT_LONG / STOP_LONG nunca são rejeitados (sempre prioriza saída)".
- Lógica simples de implementar e testar (uma ramificação extra).
- stop_loss via `price_zscore <= -price_stop_threshold` continua cobrindo o caso de crise real (preço desaba junto com rvol spike).

### Negative / Trade-offs
- Position pode permanecer aberta durante pump anormal se nenhum trigger de exit bater — mas nesse caso o time_stop (`max_hold_candles = 12`, ADR 12 estratégico) força saída em 3h.
- Se operador não reagir ao alerta, sistema continua "no automático" apesar do regime anômalo.

### Neutral
- Teste em SPEC-CTX-02 §8.1: `test_regime_filter_precedence_over_exit` deve ser ajustado para validar que em LONG, regime filter **não** gera HOLD se exit trigger bate.

## References

- SPEC-ada-v1.3 §4.2.3.3
- SPEC-CTX-02 §4.1 (invariante: "EXIT/STOP sempre prioritário")

## Changelog

| Data | Autor | Mudança |
|------|-------|---------|
| 2026-04-22 | Bruno / Claude | Criação (Accepted direto — leitura literal do master) |
