# STATUS — Onde paramos

> Snapshot de handoff entre sessões. **Atualizado sempre que uma sessão termina** (manual ou via Claude). Se este arquivo estiver desatualizado (`Última atualização` > 7 dias), verifique contra `git log --oneline` antes de confiar.

**Última atualização**: 2026-04-22
**Fase**: 0 (pre-implementation)
**Próximo passo concreto**: validar `docs/DEV_SETUP.md` + iniciar SPEC-FND-01

---

## Estado em uma frase

Todos os sub-specs da Onda A (foundation + bounded contexts + orchestration + testing) + 5 ADRs técnicos estão escritos e commitados. **Zero linha de código Python existe no repo.** A próxima sessão abre SPEC-FND-01 e começa a implementar.

---

## O que foi feito até aqui

Ordem cronológica, com SHA dos commits para referência cruzada:

1. **[`4b5ecbe`] Bootstrap do repo** — `git init`, `.gitignore`, SPEC-ada-v1.3.md movida para git tracking, CLAUDE.md para Claude Code.
2. **[`7e3e403`] SDD framework** — `specs/README.md` (índice + dependency graph), `specs/TEMPLATE.md` (11 seções obrigatórias para todo sub-spec).
3. **[`4fd447e`] Onda A — 13 sub-specs**:
   - Foundation: SPEC-FND-01..05
   - Bounded Contexts: SPEC-CTX-01..05
   - Orchestration: SPEC-ORC-01, SPEC-ORC-02
   - Testing: SPEC-TST-01
4. **[`83d3e8f`] Docs operacionais** — `docs/DEV_SETUP.md` (checklist pré-reqs externos), `specs/IMPLEMENTATION_ORDER.md` (playbook granular), framework de ADRs + **ADR-0100** (DI wiring).
5. **[`9274b2e`] OQs críticas resolvidas via ADRs**:
   - ADR-0101: regime filter só bloqueia entries
   - ADR-0102: `ddof=1` (Bessel) em z-scores
   - ADR-0103: PaperBroker slippage fixo 0.03%
   - ADR-0104: `rf=0` em Sharpe/Sortino
   - SPEC-CTX-02, CTX-04, CTX-05 bumpadas para `0.2.0-draft`

---

## Próximo passo imediato

**Bruno (ação manual, antes de envolver Claude)**:
- Executar checklist completa de `docs/DEV_SETUP.md` § 2 e § 4 (smoke tests). Alguns itens exigem criar contas externas e não dá pra automatizar.

**Após DEV_SETUP verde, próxima sessão de código**:
1. `git checkout -b feat/SPEC-FND-01-bootstrap`
2. Abrir `specs/00-foundation/01-repo-bootstrap.md` — ler §7 (critérios de aceitação) e §9.1 (lista de arquivos).
3. Implementar conforme `specs/IMPLEMENTATION_ORDER.md` § "Etapa 1".
4. Quando `make check` + `docker build` verdes: PR contra `main`.
5. Merge → bumpar SPEC-FND-01 para `1.0.0` + status `Done` em `specs/README.md`.

---

## Decisões já registradas (ADRs)

Sessão nova **não precisa** re-decidir nada disso:

| ADR | Decisão | Afeta |
|-----|---------|-------|
| ADR-0100 | DI via factory function plain; sem container | SPEC-ORC-01 |
| ADR-0101 | Regime filter (rvol≥5) bloqueia só entries, não exits | SPEC-CTX-02 |
| ADR-0102 | ddof=1 (Bessel) em stdev de z-scores | SPEC-CTX-02, SPEC-CTX-05 |
| ADR-0103 | PaperBroker slippage fixo 0.03% (sem modulação RVOL) | SPEC-CTX-04 |
| ADR-0104 | rf=0 em Sharpe/Sortino no MVP | SPEC-CTX-05, SPEC-BCK-01..03 |

---

## Open questions ainda abertas (não bloqueiam FND-01)

Cada uma tem "proposta" na §10 da respectiva sub-spec. Sessão nova pode seguir a proposta sem travar — nenhuma destas é crítica para começar o bootstrap:

- **SPEC-FND-01**: Makefile vs just · lock de deps (uv?) · Python 3.11 vs 3.12 · ruff format vs black
- **SPEC-FND-02**: SQLAlchemy puro vs SQLModel · PgBouncer mode · RLS · autogenerate vs mão
- **SPEC-FND-03**: TTL cache de secrets · workload identity em dev
- **SPEC-FND-04**: fakeredis vs testcontainers · prefixo multi-env de keys
- **SPEC-FND-05**: OTEL vs SDK direto · sampling de logs
- **SPEC-CTX-01..05**: múltiplas, todas com proposta default
- **SPEC-ORC-01**: paralelismo por symbol (proposta: sequencial)
- **SPEC-ORC-02**: OTS subprocess vs lib · storage de .ots files

Regra da casa (CLAUDE.md + IMPLEMENTATION_ORDER.md): se ambiguidade bloqueia, **atualizar a sub-spec antes** de codar a interpretação; se decisão tem impacto cross-spec, criar ADR-0105+.

---

## Pré-reqs externos pendentes

Dependem de ação de Bruno (Claude não consegue):

- [ ] Recriar venv em Python 3.11+ (vai ser feito dentro de SPEC-FND-01 na prática)
- [ ] GCP project `ada-dev-<suffix>` criado + APIs habilitadas
- [ ] Secrets placeholder no GCP Secret Manager (comando em DEV_SETUP § 2.2)
- [ ] Supabase project `ada-dev` + connection string populada no secret
- [ ] Upstash Redis instance `ada-dev` + URL populada no secret
- [ ] Bybit testnet account + API key (spot only, no withdraw) + 10000 USDT testnet request
- [ ] (opcional) Sentry project → DSN populada

Quando todos os 7 estiverem verdes nos smoke tests (§ 4 do DEV_SETUP), SPEC-FND-01 pode começar.

---

## Como retomar amanhã

```bash
cd /mnt/c/ada_crypto
git pull origin main
cat STATUS.md                              # este arquivo
cat docs/DEV_SETUP.md                      # se smoke tests ainda não rodaram
cat specs/IMPLEMENTATION_ORDER.md          # playbook
# Se pronto para codar:
open specs/00-foundation/01-repo-bootstrap.md
git checkout -b feat/SPEC-FND-01-bootstrap
```

Para Claude Code: ler este arquivo é o **primeiro** passo em qualquer sessão nova. Depois CLAUDE.md (já é auto-carregado). Depois a sub-spec específica.

---

## Regra de manutenção

Este arquivo é atualizado **no final de cada sessão significativa** com:
1. Data da atualização (no header).
2. Novo commit SHA + bullet em "O que foi feito até aqui".
3. "Próximo passo imediato" ajustado.
4. Decisões novas (ADRs) adicionadas à tabela.
5. OQs resolvidas removidas; OQs novas adicionadas.

Se você (Claude futuro ou Bruno) terminar uma sessão de trabalho real e esquecer de atualizar este arquivo, a próxima sessão vai precisar de arqueologia no git log — aceitável, mas abaixo do padrão.
