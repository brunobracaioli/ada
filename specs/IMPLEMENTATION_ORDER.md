# Implementation Order — Onda A

Playbook passo-a-passo para implementar a Onda A. Complementa o DAG de `README.md` com granularidade **intra-spec**: qual arquivo começar, como validar entre passos, como fechar cada sub-spec.

Pré-requisito: `docs/DEV_SETUP.md` completo (smoke tests verdes).

---

## Regras gerais

1. **1 sub-spec = 1 PR** (ou um conjunto pequeno de PRs sequenciais quando muito grande — signal é candidato).
2. Título do PR: `feat(<family>): SPEC-<ID> <slug curto>` (ex: `feat(signal): SPEC-CTX-02 indicators + composite rules`).
3. Antes de abrir PR:
   - Todos os critérios de aceitação do §7 da sub-spec marcados com ✓ no checklist do PR.
   - Cobertura alcançada.
   - `ruff check`, `mypy`, `pytest` verdes.
4. Ao fazer merge:
   - Bump versão da sub-spec: `0.1.0-draft` → `1.0.0`.
   - Mudar status: `Draft` → `Done` no header da sub-spec e em `specs/README.md`.
   - Commit único em `main`: `docs(specs): mark SPEC-<ID> as Done v1.0.0`.
5. Se surgir ambiguidade durante implementação:
   - Atualiza a sub-spec **antes** de codar a interpretação.
   - Bump para `0.2.0-draft` + linha no changelog.
   - Se vira decisão arquitetural, cria ADR em `specs/adrs/`.

---

## Sequência executável (14 sub-specs)

### Etapa 1 — Hard block (sequencial)

**SPEC-FND-01 Repo Bootstrap** (estimativa: 1 sessão focada)

Ordem interna:
1. `pyproject.toml` com deps da §3.1 da spec.
2. `ruff.toml`, `mypy.ini`.
3. Criar estrutura de diretórios (`src/ada/...`, `tests/...`, `infra/.gitkeep`, `notebooks/.gitkeep`).
4. `src/ada/__init__.py` com `__version__ = "0.1.0"`.
5. `tests/unit/test_package_imports.py` (smoke).
6. `Dockerfile` multi-stage.
7. `.github/workflows/ci.yml` (lint + type + test + build, sem push).
8. `.pre-commit-config.yaml`.
9. `.env.example` (envs de §14.1 da master).
10. `Makefile` com alvos `check`, `test`, `lint`, `format`.
11. `README.md` curto apontando para `specs/README.md` + DEV_SETUP.

Validação:
```bash
python3.11 -m venv venv && source venv/bin/activate
pip install -e ".[dev]"
make check       # ruff + mypy + pytest = verde
docker build -t ada-trader:dev .
pre-commit run --all-files
```

### Etapa 2 — Foundation em paralelo

Podem ser PRs independentes após FND-01 mergeado:

- **SPEC-FND-03 Config & Secrets**: Settings + SecretResolver + StrategyParams/RiskParams. Primeiro pq outros specs importam `settings`.
- **SPEC-FND-02 Persistence Schema**: Alembic setup + migration 0001 (schema §5.1 literal) + models + repositories (stubs). Depende de FND-03 para `resolve_db_url`.
- **SPEC-FND-04 Redis State**: cliente + LockManager + PositionStateRepo + CircuitBreakerRepo + FeatureFlags. Depende de FND-03.
- **SPEC-FND-05 Observability**: logging + sentry + metrics + context. Depende de FND-03.
- **SPEC-TST-01 Test Strategy**: conftest root + factories + docker-compose.test.yml + markers. Pode ser paralelo a FND-02..05.

Recomendação para solo-Bruno: fazer FND-03 primeiro, depois os outros em paralelo se houver disponibilidade de atenção, senão sequencial (03 → 02 → 04 → 05 → TST-01). ~5 PRs.

### Etapa 3 — Bounded Contexts em paralelo

Após toda foundation:

- **SPEC-CTX-01 Market Data**: entidades + fetcher Bybit + rate limiter + repository impl. ~1 sessão.
- **SPEC-CTX-02 Signal**: indicadores + regras + engine. **Mais denso**; reservar 2 sessões. Ler §4.2 inteiro da master antes.
- **SPEC-CTX-03 Risk**: validator + sizer + circuit breaker manager. ~1 sessão.
- **SPEC-CTX-04 Execution**: Broker Protocol + PaperBroker + Executor. ~1.5 sessões (partial fill timing é sutil).
- **SPEC-CTX-05 Reporting**: métricas + reconciliation. ~1 sessão.

Ordem pragmática (se sequencial): CTX-01 → CTX-02 → CTX-03 → CTX-04 → CTX-05. Cada um com seu PR e bump de versão.

**Checkpoint após CTX-04**: capturar fixtures reais da Bybit. PR único `test: capture Bybit response fixtures` que popula `tests/fixtures/bybit_responses/*.json` com payloads reais (com API key testnet). Acelera todos os testes subsequentes.

### Etapa 4 — Orchestration sequencial

- **SPEC-ORC-01 Trading Cycle**: TradingCycle class + bootstrap DI + entrypoints + CLI Typer. Depende de TODOS os contexts. Primeiro "full run" do sistema. ~2 sessões.
- **SPEC-ORC-02 Blockchain Anchoring**: BlockchainAnchor + OTS client + storage + CLI verify. Depende de CTX-05 (reporting). ~1 sessão.

Após ORC-01 mergeado: é possível rodar `python -m ada.cli force-cycle` em dev e observar 1 ciclo completo contra Bybit testnet. **Este é o marco que fecha a Onda A.**

---

## Checklist de "Onda A completa"

- [ ] Todos os 14 sub-specs em status `Done` v1.0.0.
- [ ] `specs/README.md` atualizado (status de todos).
- [ ] Cobertura ≥80% em `src/ada/domain/` (medido em CI).
- [ ] `make check` verde.
- [ ] `docker build` verde.
- [ ] Pelo menos 1 execução manual bem-sucedida de `python -m ada.cli force-cycle` em ambiente dev contra Bybit testnet.
- [ ] DEV_SETUP validado em workstation limpa (pelo menos mental-test).

Quando este checklist estiver verde, estamos prontos para escrever **Onda B**:
- SPEC-BCK-01..03 (backtest)
- SPEC-PAP-01 (paper)
- SPEC-LIV-01..02 (live)
- SPEC-OPS-01..03 (terraform, CI/CD, security ops)

---

## Convenções de commit

```
<tipo>(<escopo>): <subject>

<body explicando o porquê, não o quê>

<referências a specs e ADRs>

Co-Authored-By: Claude Opus 4.7 (1M context) <noreply@anthropic.com>  # se Claude ajudou
```

Tipos: `feat`, `fix`, `test`, `docs`, `chore`, `refactor`.

Escopos alinhados com contextos: `bootstrap`, `config`, `persistence`, `redis`, `observability`, `market-data`, `signal`, `risk`, `execution`, `reporting`, `cycle`, `anchoring`, `cli`, `infra`, `ci`.

---

## Quando as coisas derraparem

- **Spec se mostra errada no meio da implementação**: atualize a spec (bump 0.2.0-draft + changelog), **depois** continue codando.
- **Dependência não prevista entre contexts**: é sinal de que boundary está mal desenhado. Discutir com Bruno antes de "resolver" com import lateral.
- **Test flaky**: não adicione retry/sleep. Investigue causa (seed? race? I/O mockado?).
- **Cobertura cai abaixo do threshold**: bloqueia merge. Adicione testes.
- **OQ não resolvida no meio do PR**: se impacta critério de aceitação, abra ADR + atualize spec + reabra PR. Se não impacta, documenta no PR body e segue.

---

## Changelog

| Data | Autor | Mudança |
|------|-------|---------|
| 2026-04-22 | Bruno / Claude | Criação inicial |
