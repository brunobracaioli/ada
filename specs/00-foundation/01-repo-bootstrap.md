# SPEC-FND-01: Repo Bootstrap

**ID**: SPEC-FND-01
**Status**: Draft
**Versão**: 0.1.0-draft
**Autor**: Bruno Bracaioli / B2 Tech
**Data**: 2026-04-22
**Master refs**: SPEC-ada-v1.3 §3.2, §3.3, §12, §13.2, §14.1
**Depends on**: nenhum (primeira spec a executar)
**Blocks**: SPEC-FND-02, SPEC-FND-03, SPEC-FND-04, SPEC-FND-05, SPEC-TST-01 — toda a stack depende deste bootstrap

---

## 1. Propósito

Inicializar o repositório `ada` com toolchain Python 3.11+, configuração ruff/mypy strict, estrutura de diretórios conforme §3.3 da master, `pyproject.toml` com dependências definitivas da §3.2, Dockerfile multi-stage, CI básico e pre-commit hooks. Sem este bootstrap nenhum código de domínio pode ser escrito — é o "fio terra" de toda a Onda A.

Outcome: `git clone`, `python3.11 -m venv venv && source venv/bin/activate && pip install -e ".[dev]"`, `make check` tudo verde, pronto para começar SPEC-FND-02.

---

## 2. Escopo

### 2.1 Dentro do escopo

- `pyproject.toml` (PEP 621) com dependências runtime + dev da §3.2.
- Config de `ruff` (lint + format) e `mypy --strict`.
- Estrutura de diretórios completa conforme §3.3 (com `__init__.py` placeholder).
- `Dockerfile` multi-stage otimizado para Cloud Run Jobs.
- `.github/workflows/ci.yml` com lint + type + test.
- `.pre-commit-config.yaml` (ruff + mypy + detect-secrets).
- `.env.example` documentando todas as envs da §14.1.
- `.gitignore`, `.dockerignore`.
- Makefile (ou equivalente) com alvos `check`, `test`, `lint`, `format`, `run`.
- `README.md` com setup instructions mínimas (apontando para `specs/` para contexto).
- `git init` + primeiro commit "chore: bootstrap repo (SPEC-FND-01)".

### 2.2 Fora do escopo

- Migrations / Alembic → SPEC-FND-02.
- Config tipada (Pydantic Settings) → SPEC-FND-03.
- Cliente Redis → SPEC-FND-04.
- Logging / Sentry → SPEC-FND-05.
- Código de domínio → SPEC-CTX-01..05.
- Terraform / Cloud Build → SPEC-OPS-01, SPEC-OPS-02 (Onda B).

---

## 3. Contratos e interfaces

### 3.1 `pyproject.toml` (estrutura mínima)

```toml
[project]
name = "ada-trader"
version = "0.1.0"
description = "Ada — autonomous crypto trading agent (MVP)"
requires-python = ">=3.11"
authors = [{ name = "Bruno Bracaioli", email = "bruno@b2.tech" }]
license = { text = "Proprietary" }
dependencies = [
    "pybit>=5.7",
    "pandas>=2.2",
    "numpy>=1.26",
    "pydantic>=2.7",
    "pydantic-settings>=2.3",
    "loguru>=0.7",
    "apscheduler>=3.10",
    "sqlalchemy>=2.0",
    "sqlmodel>=0.0.19",
    "alembic>=1.13",
    "psycopg[binary]>=3.1",
    "redis>=5.0",
    "google-cloud-secret-manager>=2.20",
    "sentry-sdk>=2.5",
    "httpx>=0.27",
    "typer>=0.12",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.2",
    "pytest-asyncio>=0.23",
    "pytest-cov>=5.0",
    "hypothesis>=6.100",
    "ruff>=0.5",
    "mypy>=1.10",
    "types-redis",
    "pre-commit>=3.7",
    "ipython>=8.24",
    "detect-secrets>=1.5",
]
backtest = [
    "vectorbt>=0.26",
    "jupyter>=1.0",
    "matplotlib>=3.8",
    "seaborn>=0.13",
]
anchoring = [
    "opentimestamps-client>=0.7",
]

[project.scripts]
ada = "ada.entrypoints.cli:app"

[build-system]
requires = ["setuptools>=68", "wheel"]
build-backend = "setuptools.build_meta"

[tool.setuptools.packages.find]
where = ["src"]
```

### 3.2 `ruff.toml`

```toml
target-version = "py311"
line-length = 100

[lint]
select = ["E", "F", "I", "B", "UP", "N", "SIM", "RUF", "C4", "PT", "TCH", "ARG", "D"]
ignore = ["D100", "D104", "D107", "E501"]

[lint.per-file-ignores]
"tests/**/*.py" = ["D", "ARG"]

[format]
quote-style = "double"
```

### 3.3 `mypy.ini`

```ini
[mypy]
python_version = 3.11
strict = True
warn_unreachable = True
show_error_codes = True
plugins = pydantic.mypy

[mypy-tests.*]
disallow_untyped_defs = False

[mypy-vectorbt.*]
ignore_missing_imports = True

[mypy-pybit.*]
ignore_missing_imports = True
```

### 3.4 Envs documentadas em `.env.example`

Todas as variáveis da §14.1 da master, com comentários:

```
# Ambiente
ENVIRONMENT=dev                                    # dev | staging | prod
LOG_LEVEL=INFO

# Bybit
BYBIT_API_KEY_SECRET=                              # GCP Secret Manager resource path ou valor direto em dev
BYBIT_API_SECRET_SECRET=

# Supabase
SUPABASE_URL=
SUPABASE_DB_URL_SECRET=

# Upstash Redis
UPSTASH_REDIS_URL_SECRET=

# Sentry
SENTRY_DSN_SECRET=

# Estratégia (defaults §4.2.1.6)
STRATEGY_LOOKBACK=60
STRATEGY_ENTRY_THRESHOLD=2.0
STRATEGY_STOP_THRESHOLD=3.0

# Risco (§4.3.2)
RISK_PER_TRADE_USDT=20
RISK_MAX_POSITIONS=3
RISK_DAILY_LOSS_LIMIT_USDT=5
```

### 3.5 Estrutura de diretórios a criar

Exatamente conforme §3.3 da master (sem inventar paths novos):

```
ada/
├── .github/workflows/ci.yml
├── infra/
│   ├── terraform/.gitkeep
│   └── cloudbuild.yaml.example
├── notebooks/.gitkeep
├── src/ada/
│   ├── __init__.py
│   ├── config/__init__.py
│   ├── domain/
│   │   ├── __init__.py
│   │   ├── market_data/__init__.py
│   │   ├── signal/
│   │   │   ├── __init__.py
│   │   │   └── indicators/__init__.py
│   │   ├── risk/__init__.py
│   │   ├── execution/__init__.py
│   │   └── reporting/__init__.py
│   ├── infrastructure/
│   │   ├── __init__.py
│   │   ├── persistence/
│   │   │   ├── __init__.py
│   │   │   └── migrations/.gitkeep
│   │   ├── cache/__init__.py
│   │   ├── secrets/__init__.py
│   │   └── observability/__init__.py
│   ├── application/__init__.py
│   └── entrypoints/__init__.py
├── tests/
│   ├── __init__.py
│   ├── unit/__init__.py
│   ├── integration/__init__.py
│   ├── property/__init__.py
│   └── fixtures/.gitkeep
├── .dockerignore
├── .env.example
├── .gitignore
├── .pre-commit-config.yaml
├── Dockerfile
├── Makefile
├── mypy.ini
├── pyproject.toml
├── README.md
└── ruff.toml
```

---

## 4. Comportamento

### 4.1 Invariantes do bootstrap

- [ ] `pip install -e ".[dev]"` instala sem conflitos em Python 3.11+.
- [ ] `ruff check src/ tests/` retorna 0 violations em repo vazio.
- [ ] `mypy src/` retorna 0 erros em repo vazio.
- [ ] `pytest tests/` passa com 0 erros (0 testes é válido neste estágio).
- [ ] `docker build .` produz imagem válida.
- [ ] `pre-commit run --all-files` executa e passa.
- [ ] Não há placeholders tipo `TODO`/`FIXME` deixados em arquivos de config.

### 4.2 Dockerfile multi-stage

Padrão:
1. **Stage `builder`**: Python 3.11 slim, instala build deps, instala o pacote e extras runtime.
2. **Stage `runtime`**: Python 3.11 slim, copia venv e código, usuário não-root, `ENTRYPOINT ["python", "-m", "ada.entrypoints.cloud_run_job"]`.

Alvos de imagem: `<2GB` (compatível com Cloud Run Jobs), build reprodutível.

### 4.3 CI workflow

`.github/workflows/ci.yml` roda em PR e push para `main`:

1. Checkout
2. Setup Python 3.11
3. Install `pip install -e ".[dev]"`
4. `ruff check .`
5. `ruff format --check .`
6. `mypy src/`
7. `pytest tests/unit --cov=src/ada --cov-report=term-missing` (threshold ≥80% só entra em vigor após SPEC-CTX-* existirem — por enquanto apenas reporta)
8. `docker build .` (smoke, não push)

**Razão**: CI completo da §13.2 (com push para Artifact Registry e deploy) vem em SPEC-OPS-02. Aqui é só o ciclo lint/type/test/build local ao repo.

---

## 5. Dados

Sem schemas nesta spec. Migrations iniciais vão em SPEC-FND-02.

### 5.1 Fixtures de teste

Apenas `tests/fixtures/.gitkeep`. Fixtures reais entram com SPEC-CTX-01 (fixtures Bybit).

---

## 6. Edge cases e modos de falha

| Cenário | Comportamento esperado | Observabilidade |
|---------|------------------------|-----------------|
| Python < 3.11 detectado | `pip install` falha com erro claro do PEP 621 `requires-python` | stderr do pip |
| Dependência com conflito de versão | `pip install` falha; pin explícito em pyproject resolve | stderr do pip |
| Docker build em ARM (M1/M2) vs x86 | Build funciona em ambos; Cloud Run roda x86 | `docker buildx inspect` |
| Pre-commit hook falha | Commit bloqueado localmente; hook fornece mensagem acionável | terminal do dev |
| CI falha em mypy strict | PR bloqueado; erro exibido no GitHub Actions | workflow run log |

---

## 7. Critérios de aceitação

- [ ] Repo em `/mnt/c/ada_crypto/` tem `git` inicializado com primeiro commit.
- [ ] `python3.11 -m venv venv && source venv/bin/activate && pip install -e ".[dev]"` completa sem erro.
- [ ] `make check` (ou `just check`) executa ruff + mypy + pytest e passa.
- [ ] `ruff check src/ tests/` = 0 violations.
- [ ] `ruff format --check src/ tests/` = clean.
- [ ] `mypy src/` = 0 erros.
- [ ] `pytest tests/` = 0 failures (0 testes é aceitável nesta spec).
- [ ] `docker build -t ada-trader:dev .` produz imagem funcional; `docker run --rm ada-trader:dev python -c "import ada; print('ok')"` imprime `ok`.
- [ ] `pre-commit install && pre-commit run --all-files` passa em repo recém-clonado.
- [ ] `.env.example` contém todas as envs da §14.1 da master.
- [ ] Estrutura de diretórios em `src/ada/` bate exatamente com §3.3.
- [ ] `.github/workflows/ci.yml` verde no primeiro PR.
- [ ] README.md tem seção "Setup" com 5 comandos máximo para ambiente local funcional.

---

## 8. Plano de testes

### 8.1 Unit

Único teste nesta spec (smoke):

- `tests/unit/test_package_imports.py::test_import_ada` — `import ada` não levanta.

### 8.2 Integration

N/A neste estágio.

### 8.3 Property-based

N/A neste estágio.

### 8.4 E2E

N/A neste estágio.

### 8.5 Ferramentas de CI auxiliares

- `pip check` — detecta conflitos de dependência.
- `pip-audit` opcional em CI separado semanal.

---

## 9. Notas de implementação

### 9.1 Arquivos a criar

- `pyproject.toml`, `ruff.toml`, `mypy.ini`, `Makefile`
- `.gitignore`, `.dockerignore`, `.env.example`, `.pre-commit-config.yaml`
- `Dockerfile`
- `.github/workflows/ci.yml`
- `README.md`
- Estrutura completa de `src/ada/` com `__init__.py` vazios (exceto `src/ada/__init__.py` com `__version__ = "0.1.0"`)
- `tests/` com `__init__.py` em cada subdir + `tests/unit/test_package_imports.py` (smoke)

### 9.2 Padrões a seguir

- **src layout** (não flat layout) — todos os imports usam `from ada.<module> import ...`.
- **Dependências pinadas por faixa mínima** (`>=X.Y`), não exatas. Lock via `pip-compile` ou `uv` vem em OQ-02.
- **Python 3.11+** obrigatório (PEP 604 union syntax, PEP 646 variadic generics em alguns typings do projeto).
- **Sem emoji em código**, conforme regra global.

### 9.3 Anti-padrões e pitfalls

- **Não usar `pip install` sem `-e .`**. O src-layout exige editable install para rodar testes.
- **Não rodar Python 3.10** (o venv pré-existente em `/mnt/c/ada_crypto/venv` é 3.10 e deve ser recriado).
- **Não habilitar ruff `ANN` rules agora** (anotação em tudo) — mypy strict já cobre; `ANN` é ruído em testes.
- **Não esquecer `conftest.py`** em `tests/` se precisar de fixtures root-level.

### 9.4 Dependências de biblioteca

Listadas em §3.1. Nenhuma é particularmente arriscada; todas são mainstream e ativamente mantidas.

---

## 10. Open questions

- **OQ-01**: Makefile vs `just` vs scripts do pyproject via `hatch` ou `pdm`? Proposta tentativa: **Makefile** (mais ubíquo, zero deps). Aberto.
- **OQ-02**: Lock de dependências — `pip-compile` (pip-tools) vs `uv lock` vs nenhum? Proposta: **uv** (moderno, rápido, compatível com PEP 621). Se Bruno preferir simplicidade, ficamos sem lock no MVP.
- **OQ-03**: `python3.11` vs `python3.12` como target? Proposta: **3.11** (ecosistema quant ainda catching up com 3.12; `vectorbt` e `pybit` testados em 3.11).
- **OQ-04**: `ruff` como formatter (substituindo `black`) ou manter `black`? Proposta: **ruff format** (deprecated black, um tool a menos).

---

## 11. Changelog

| Versão | Data | Autor | Mudança |
|--------|------|-------|---------|
| 0.1.0-draft | 2026-04-22 | Bruno / Claude | Criação inicial da spec |
