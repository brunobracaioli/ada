# Specs — Ada

Este diretório contém os **sub-specs de implementação** do projeto Ada. Cada sub-spec é um documento autossuficiente que descreve uma fatia vertical implementável (tipicamente 1 PR / 1 sessão de trabalho focada), com contratos, regras, testes e critérios de aceitação mensuráveis.

A **SPEC master** (`../SPEC-ada-v1.3.md`) permanece como referência estratégica e fonte de verdade para decisões de produto/arquitetura. Os sub-specs **referenciam** seções da master em vez de duplicar; mudanças de comportamento exigem atualização da master primeiro, depois do sub-spec afetado.

---

## Princípios

1. **Master é estratégica, sub-specs são operacionais.** Master responde "o que e por quê"; sub-specs respondem "como implementar este slice".
2. **Um sub-spec = um slice vertical.** Se precisa que outro sub-spec seja "quase implementado também", os limites estão errados.
3. **Critérios de aceitação são mecânicos.** Comando + resultado esperado, nunca "fica bom".
4. **Idioma**: sub-specs em **português** (alinhados com master). Código, identificadores e comentários em **inglês** (regra global).
5. **Versionamento semântico por sub-spec.** Começam em `0.1.0-draft`; viram `1.0.0` quando o código correspondente faz merge e passa aceitação.
6. **ADRs novos** (decisões técnicas que surgem durante implementação) vão em `adrs/ADR-NNNN-slug.md`. ADRs estratégicos originais ficam no §16 da master.

---

## Fluxo de trabalho

**Ao implementar uma feature**:
1. Valide pré-reqs em `../docs/DEV_SETUP.md` (1ª vez somente).
2. Consulte `IMPLEMENTATION_ORDER.md` neste diretório — playbook com ordem granular e comandos de validação.
3. Identifique o sub-spec correspondente nesta lista.
4. Leia o sub-spec inteiro. Se algo estiver ambíguo, atualize o sub-spec antes de escrever código.
5. Implemente contra os critérios de aceitação. PR referencia o sub-spec no título (ex: `feat(market-data): SPEC-CTX-01 fetcher + persistence`).
6. Quando o PR faz merge e os critérios de aceitação passam, bumpe o sub-spec de `0.x-draft` para `1.0.0` e mude status para `Done`.

**Ao propor uma mudança de comportamento**:
1. Atualize a SPEC master (`../SPEC-ada-v1.3.md`) com a nova regra.
2. Atualize os sub-specs afetados (incluindo changelog).
3. Implemente.

**Ao descobrir uma decisão técnica não prevista**:
1. Documente como ADR em [`adrs/ADR-NNNN-slug.md`](adrs/README.md) (ou, se for estratégica, adicione ao §16 da master).
2. Referencie o ADR no sub-spec afetado.
3. Primeiro ADR técnico já publicado: [ADR-0100 — DI wiring](adrs/ADR-0100-dependency-injection-wiring.md).

---

## Status atual (Onda A — foundation → orchestration)

Legenda de status: `Draft` (rascunho inicial) · `Ready` (pronto para implementar) · `Implementing` (código em andamento) · `Done` (implementado e verificado) · `Superseded` (substituído).

### 00-foundation/

| ID | Título | Status | Versão |
|----|--------|--------|--------|
| SPEC-FND-01 | [Repo Bootstrap](00-foundation/01-repo-bootstrap.md) | Draft | 0.1.0-draft |
| SPEC-FND-02 | [Persistence Schema (Postgres + Alembic)](00-foundation/02-persistence-schema.md) | Draft | 0.1.0-draft |
| SPEC-FND-03 | [Config & Secrets](00-foundation/03-config-and-secrets.md) | Draft | 0.1.0-draft |
| SPEC-FND-04 | [Redis State Contract](00-foundation/04-redis-state.md) | Draft | 0.1.0-draft |
| SPEC-FND-05 | [Observability Baseline](00-foundation/05-observability-baseline.md) | Draft | 0.1.0-draft |

### 10-bounded-contexts/

| ID | Título | Status | Versão |
|----|--------|--------|--------|
| SPEC-CTX-01 | [Market Data](10-bounded-contexts/01-market-data.md) | Draft | 0.1.0-draft |
| SPEC-CTX-02 | [Signal (Indicators + Composite Rules)](10-bounded-contexts/02-signal.md) | Draft | 0.1.0-draft |
| SPEC-CTX-03 | [Risk Management](10-bounded-contexts/03-risk.md) | Draft | 0.1.0-draft |
| SPEC-CTX-04 | [Execution (Broker Protocol + PaperBroker)](10-bounded-contexts/04-execution.md) | Draft | 0.1.0-draft |
| SPEC-CTX-05 | [Reporting (Metrics)](10-bounded-contexts/05-reporting.md) | Draft | 0.1.0-draft |

### 20-orchestration/

| ID | Título | Status | Versão |
|----|--------|--------|--------|
| SPEC-ORC-01 | [Trading Cycle](20-orchestration/01-trading-cycle.md) | Draft | 0.1.0-draft |
| SPEC-ORC-02 | [Blockchain Anchoring](20-orchestration/02-blockchain-anchoring.md) | Draft | 0.1.0-draft |

### 70-testing/

| ID | Título | Status | Versão |
|----|--------|--------|--------|
| SPEC-TST-01 | [Test Strategy](70-testing/01-test-strategy.md) | Draft | 0.1.0-draft |

---

## Onda B (não entregue nesta execução)

Os sub-specs abaixo serão escritos quando Phase 0 estiver implementada e Onda A validada:

- `30-phase-1-backtest/` — SPEC-BCK-01 (Backtest Engine), SPEC-BCK-02 (Walk-Forward), SPEC-BCK-03 (A/B Test)
- `40-phase-2-paper/` — SPEC-PAP-01 (Paper Trading Runner)
- `50-phase-3-live/` — SPEC-LIV-01 (BybitBroker), SPEC-LIV-02 (Live Deployment)
- `60-ops/` — SPEC-OPS-01 (Terraform IaC), SPEC-OPS-02 (CI/CD Cloud Build), SPEC-OPS-03 (Security Operations)

Ver o plano mestre de decomposição em `~/.claude/plans/claude-agora-poderia-analisar-tender-corbato.md` para visão completa.

---

## Grafo de dependências (Onda A)

```
SPEC-FND-01 (bootstrap)
    ├── SPEC-FND-03 (config/secrets) ──┐
    ├── SPEC-FND-02 (persistence) ─────┤
    ├── SPEC-FND-04 (redis state) ─────┤
    ├── SPEC-FND-05 (observability) ───┤
    │                                   │
    └── SPEC-TST-01 (test strategy) ────┘
                    │
                    ▼
        SPEC-CTX-01 (market-data) ──┐
        SPEC-CTX-02 (signal) ───────┤ (paralelos após foundation)
        SPEC-CTX-03 (risk) ─────────┤
        SPEC-CTX-04 (execution) ────┤
        SPEC-CTX-05 (reporting) ────┘
                    │
                    ▼
        SPEC-ORC-01 (trading cycle) ─── depende de CTX-01..05
                    │
                    ▼
        SPEC-ORC-02 (anchoring) ─── depende de CTX-05
```

Ordem recomendada de implementação: SPEC-FND-01 primeiro (sem ele, nada roda). Depois foundation (2, 3, 4, 5) pode ser paralelizada com test strategy. Depois bounded contexts podem ser paralelizados. ORC-01 e ORC-02 são sequenciais após todos os contexts.

---

## Addendum ao §3.3 da SPEC master

A SPEC master, em §3.3, define a árvore de diretórios oficial do projeto. O diretório `specs/` **não está listado** ali porque a estrutura do §3.3 descreve apenas a árvore de código-fonte e infraestrutura.

Este `specs/` é o artefato operacional da metodologia declarada no §0.3 (**Spec-Driven Development**: "Nenhum código de produção é escrito sem spec correspondente"). É ortogonal a `src/`, `infra/`, `notebooks/` e `tests/`, e vive na raiz do projeto como sibling desses diretórios.

Se em versões futuras da SPEC master o §3.3 for atualizado, `specs/` deve ser listado explicitamente lá. Até lá, este parágrafo serve como addendum canônico.

---

## Convenções de nomeação

- **IDs**: `SPEC-<FAMILIA>-<NUMERO>` onde família é abreviação de 3 letras (FND, CTX, ORC, BCK, PAP, LIV, OPS, TST).
- **Arquivos**: `NN-slug-kebab-case.md` dentro de `NN-familia/` (o NN externo organiza visualmente; o interno ordena dentro da família).
- **ADRs**: `ADR-NNNN-slug.md` em `adrs/`, começando em 0100 (ADRs 1-17 existem no §16 da master).
- **Changelogs**: última seção de cada sub-spec, ordem cronológica inversa (mais recente no topo).
