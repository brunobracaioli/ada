# SPEC-TST-01: Test Strategy

**ID**: SPEC-TST-01
**Status**: Draft
**Versão**: 0.1.0-draft
**Autor**: Bruno Bracaioli / B2 Tech
**Data**: 2026-04-22
**Master refs**: SPEC-ada-v1.3 §12 inteiro
**Depends on**: SPEC-FND-01 (pytest configurado)
**Blocks**: todos os sub-specs referenciam esta estratégia nos critérios de aceitação

---

## 1. Propósito

Estratégia **unificada** de testes cobrindo 4 níveis — **unit** (cobertura ≥80% em `domain/`), **integration** (contra Postgres + Redis reais em docker-compose), **property-based** (invariantes estatísticas via hypothesis), e **E2E** (contra Bybit testnet, marker opt-in). Define fixtures compartilhadas, convenções de nomenclatura, markers, CI targets e política de reprodutibilidade (seeds fixas para testes estatísticos).

Sem esta spec, cada sub-spec re-inventaria convenções de teste; com ela, **qualquer teste em qualquer bounded context segue o mesmo padrão** — ramp-up de novo contributor é trivial, CI é previsível.

Outcome: `pytest tests/unit` roda em <30s; `pytest tests/integration` roda em <2min; `pytest --cov=src/ada/domain --cov-fail-under=80` passa verde; E2E contra Bybit testnet é opcional (`pytest -m e2e` requer credenciais testnet).

---

## 2. Escopo

### 2.1 Dentro do escopo

- Estrutura de diretórios de testes (`tests/unit/`, `tests/integration/`, `tests/property/`, `tests/e2e/`, `tests/fixtures/`).
- `tests/conftest.py` com fixtures compartilhadas (Redis fake, DB in-memory, Bybit mocks, sample candles, `freezegun` time fixture).
- `docker-compose.test.yml` com Postgres + Redis para integração.
- Pytest markers: `unit`, `integration`, `property`, `e2e`, `slow`, `network`, `gcp`.
- Política de seeds: `SEED=42` em todas as fixtures estatísticas para reproducibilidade (§0.3 master).
- Coverage config: fail-under 80% em `src/ada/domain/` (business logic crítica); 60% em `src/ada/infrastructure/` (glue code); 50% em `src/ada/application/` e `src/ada/entrypoints/` (orquestração).
- CI jobs separados: `lint`, `type`, `test-unit`, `test-integration`, `test-property`. E2E manual.
- Regras de nomenclatura: `test_<component>_<scenario>` (snake_case, descritivo).
- Diretório de fixtures compartilhadas vs per-spec: raw JSON em `tests/fixtures/`, factory functions em `tests/factories/`.

### 2.2 Fora do escopo

- Mutation testing (mutmut, cosmic-ray) — overhead sem valor claro no MVP; considerar em Phase 4.
- Load testing / performance benchmarks — Cloud Run Job efêmero; perf não é preocupação em 15min cadence.
- Chaos engineering — fora do MVP.
- Testes de UI / frontend — não há UI no MVP.
- Security scanning (bandit, safety) — em SPEC-OPS-02 como CI step separado.

---

## 3. Contratos e interfaces

### 3.1 Estrutura de diretórios

```
tests/
├── __init__.py
├── conftest.py                    # fixtures root compartilhadas
├── unit/
│   ├── __init__.py
│   ├── config/
│   ├── market_data/
│   ├── signal/
│   │   ├── indicators/
│   │   └── test_rules.py
│   ├── risk/
│   ├── execution/
│   ├── reporting/
│   └── application/
├── integration/
│   ├── __init__.py
│   ├── conftest.py                # fixtures docker-compose (Postgres, Redis)
│   ├── test_persistence.py
│   ├── test_redis_integration.py
│   ├── test_trading_cycle.py
│   └── test_anchoring_end_to_end.py
├── property/
│   ├── __init__.py
│   ├── test_candle_invariants.py
│   ├── test_signal_invariants.py
│   ├── test_sizer_invariants.py
│   └── test_metrics_invariants.py
├── e2e/
│   ├── __init__.py
│   ├── conftest.py                # Bybit testnet credentials
│   ├── test_market_data_bybit_testnet.py
│   └── test_full_cycle_testnet.py
├── factories/
│   ├── __init__.py
│   ├── candles.py                 # CandleFactory, SignalFactory, etc. (factory_boy-like)
│   ├── signals.py
│   ├── positions.py
│   └── orders.py
└── fixtures/
    ├── bybit_responses/
    │   ├── kline_btcusdt_15m_71_candles.json
    │   ├── kline_with_gap.json
    │   ├── order_fill_response.json
    │   └── error_rate_limit.json
    ├── signal/
    │   ├── synthetic_oversold_volume_shock.json
    │   └── synthetic_regime_filter.json
    ├── risk/
    │   └── lot_size_btc.json
    └── reporting/
        └── equity_curve_30d.json
```

### 3.2 `conftest.py` root

```python
# tests/conftest.py
import pytest, asyncio, random
import numpy as np

@pytest.fixture(autouse=True)
def set_seeds():
    """Seeds fixas em todo teste — reproducibilidade estatística."""
    random.seed(42)
    np.random.seed(42)

@pytest.fixture
def frozen_time():
    """Helper com freezegun."""
    from freezegun import freeze_time
    return freeze_time("2026-04-22T12:00:00Z")

@pytest.fixture
def redis_fake():
    import fakeredis.aioredis
    return fakeredis.aioredis.FakeRedis(decode_responses=False)

@pytest.fixture
async def in_memory_db():
    """SQLAlchemy AsyncEngine contra SQLite in-memory (unit tests)."""
    from sqlalchemy.ext.asyncio import create_async_engine
    engine = create_async_engine("sqlite+aiosqlite:///:memory:", echo=False)
    # Aplica schema via Base.metadata
    yield engine
    await engine.dispose()

@pytest.fixture
def sample_candles_btcusdt():
    """100 candles sintéticos determinísticos."""
    from tests.factories.candles import CandleFactory
    return CandleFactory.batch(symbol=Symbol.BTCUSDT, count=100, seed=42)

@pytest.fixture
def bybit_kline_response_71():
    """Carrega fixture JSON da Bybit."""
    import json
    from pathlib import Path
    fixture = Path(__file__).parent / "fixtures/bybit_responses/kline_btcusdt_15m_71_candles.json"
    return json.loads(fixture.read_text())
```

### 3.3 `tests/integration/conftest.py`

```python
@pytest.fixture(scope="session")
def postgres_container():
    from testcontainers.postgres import PostgresContainer
    with PostgresContainer("postgres:16") as pg:
        # Aplica migrations Alembic
        yield pg

@pytest.fixture(scope="session")
def redis_container():
    from testcontainers.redis import RedisContainer
    with RedisContainer("redis:7") as r:
        yield r

@pytest.fixture
async def real_db_engine(postgres_container):
    from sqlalchemy.ext.asyncio import create_async_engine
    engine = create_async_engine(postgres_container.get_connection_url().replace("postgresql+psycopg2", "postgresql+asyncpg"))
    yield engine
    await engine.dispose()
```

### 3.4 Markers (`pyproject.toml`)

```toml
[tool.pytest.ini_options]
markers = [
    "unit: testes unitários rápidos (<100ms cada)",
    "integration: requer docker-compose (Postgres + Redis)",
    "property: hypothesis property-based tests",
    "e2e: contra serviços externos reais (Bybit testnet)",
    "slow: >1s por teste",
    "network: requer internet (ex: OTS stamp real)",
    "gcp: requer credenciais GCP (Secret Manager)",
]
addopts = [
    "--strict-markers",
    "-ra",  # mostra skip/xfail reasons
    "--tb=short",
]
testpaths = ["tests"]
asyncio_mode = "auto"
```

### 3.5 Coverage config

```toml
[tool.coverage.run]
source = ["src/ada"]
branch = true
omit = [
    "src/ada/entrypoints/*",  # cobertos em integration + manual
    "*/__init__.py",
]

[tool.coverage.report]
skip_empty = true
show_missing = true
fail_under = 80

[tool.coverage.paths]
source = ["src/ada", "*/site-packages/ada"]
```

Coverage por camada (via paths em CI):
- `src/ada/domain/` → `--cov-fail-under=80`
- `src/ada/infrastructure/` → `--cov-fail-under=60`
- `src/ada/application/` → `--cov-fail-under=50`

### 3.6 CI jobs (`.github/workflows/ci.yml`)

Separados para feedback rápido:

```yaml
jobs:
  lint:
    runs: ruff check + ruff format --check
  type:
    runs: mypy src/
  test-unit:
    runs: pytest tests/unit -m "not slow"
  test-property:
    runs: pytest tests/property  # hypothesis; pode demorar
  test-integration:
    services: postgres, redis
    runs: pytest tests/integration
  # E2E não está no CI padrão; trigger manual via workflow_dispatch
```

---

## 4. Comportamento

### 4.1 Invariantes

- [ ] Todo teste é **determinístico** — mesma seed, mesmo resultado.
- [ ] Testes unit não fazem I/O de rede nem filesystem (fora de `tmp_path` fixture).
- [ ] Integration tests são isolados — cada teste começa com DB limpo (transaction rollback OR truncate).
- [ ] Property tests usam hypothesis com `max_examples=100` por default, `500` em CI nightly.
- [ ] E2E tests são **skippable** por default (`pytest` sem `-m e2e` ignora).
- [ ] Seeds setadas em `autouse` fixture — nenhum teste precisa setar manualmente.
- [ ] Fixtures pesadas (containers) são `scope="session"` — uma vez por run de CI.
- [ ] Nenhum test imprime em stdout (captura via `caplog` do pytest; use `-s` para debug manual).

### 4.2 Convenções de nomenclatura

- Arquivos: `test_<module_or_feature>.py`
- Classes (opcionais, para agrupar): `TestXxxClass`
- Funções: `test_<scenario>` em snake_case, **descritivo**:
  - Ruim: `test_signal_1`, `test_edge`
  - Bom: `test_enter_long_rejects_when_volume_shock_false`, `test_cb_trip_sets_ttl_to_utc_midnight`
- Parametrize cases com `id` legível: `@pytest.mark.parametrize("rvol,expected", [...], ids=["low_rvol", "normal", "spike"])`.

### 4.3 Política de fixtures

- **Factories** (`tests/factories/`) para objetos complexos com variação: `CandleFactory.build(symbol="BTCUSDT", close=50000)`.
- **Fixtures** (`conftest.py`) para dependências reutilizadas: db engine, Redis fake.
- **Fixtures JSON** (`tests/fixtures/*.json`) para payloads reais de API (determinismo exato).
- **Regra**: se precisa mockar 3+ vezes o mesmo objeto, factoriza.

### 4.4 Política de async

- `asyncio_mode=auto` em pytest config → funções async viram testes sem decorator extra.
- Fixtures async via `@pytest.fixture` — pytest-asyncio handles.

---

## 5. Dados

### 5.1 Fixtures master compartilhadas

As spec de cada bounded context referencia fixtures específicas. Esta spec apenas reserva a pasta `tests/fixtures/` como local canônico e documenta a convenção de naming: `<dominio>/<cenario>.json`.

### 5.2 Factories

```python
# tests/factories/candles.py
from datetime import datetime, timedelta, timezone
from decimal import Decimal
import random

class CandleFactory:
    @staticmethod
    def build(
        symbol: Symbol = Symbol.BTCUSDT,
        open_time: datetime | None = None,
        close: Decimal | None = None,
        seed: int | None = None,
    ) -> Candle:
        if seed is not None:
            random.seed(seed)
        open_time = open_time or datetime(2026, 4, 22, 12, 0, tzinfo=timezone.utc)
        close = close or Decimal(str(round(random.uniform(50000, 51000), 2)))
        # ... construir Candle com invariantes respeitadas
        ...

    @staticmethod
    def batch(symbol: Symbol, count: int, seed: int = 42) -> list[Candle]:
        """Lista ordenada sem gaps."""
        ...
```

Similar para `SignalFactory`, `PositionFactory`, `OrderFactory`.

---

## 6. Edge cases e modos de falha

| Cenário | Comportamento esperado |
|---------|------------------------|
| Teste flaky (passa às vezes) | Bloqueia merge. Investigar: dependência externa não mockada? seed não setada? race condition? |
| CI passa local mas falha remote | Docker version drift; lock Python version no `Dockerfile` da CI |
| Hypothesis encontra counter-example | Teste falha; counter-example printado; criar `@example(...)` permanente pra regressão |
| Coverage cai abaixo de threshold | PR bloqueado; dev adiciona testes antes de merge |
| Integration test lentíssimo (>30s) | Investigar: container startup caro? mover para scope="session" |
| E2E vaza credentials | CI scrubbing + `.env.e2e` em gitignore; teste falha loud se credential em log |

---

## 7. Critérios de aceitação

- [ ] `tests/conftest.py` existe com `set_seeds` autouse + fixtures root.
- [ ] `docker-compose.test.yml` commitado e funcional (`docker-compose -f docker-compose.test.yml up`).
- [ ] `pyproject.toml` tem markers declarados.
- [ ] `pytest tests/unit` executa sem docker/network.
- [ ] `pytest tests/integration` passa contra docker-compose.
- [ ] `pytest --cov=src/ada/domain --cov-fail-under=80` está verde assim que Phase 0 estiver implementada.
- [ ] CI separa unit/integration/property em jobs distintos.
- [ ] `tests/factories/` contém factories para entidades principais.
- [ ] Fixtures JSON em `tests/fixtures/` organizadas por domínio.
- [ ] README.md de cada subdir de testes (opcional; se presente, 5 linhas max).
- [ ] `pytest --collect-only` não mostra warning de markers não declarados.

---

## 8. Plano de testes

### 8.1 Meta: testar a própria estratégia

- `test_seeds_are_deterministic`: chamar `random.random()` em 2 testes diferentes → ambos mesmo resultado.
- `test_markers_declared`: parse do `pyproject.toml`, assert markers listados == set esperado.
- `test_docker_compose_syntax`: `docker-compose -f docker-compose.test.yml config` retorna 0.
- `test_factories_produce_valid_entities`: `CandleFactory.build()` passa validators do Pydantic.

### 8.2 Integration

- `test_real_postgres_fixture_isolated`: 2 testes consecutivos não vazam dados entre si.
- `test_real_redis_fixture_isolated`: idem.

### 8.3 Property-based

- `@given(any_candle_factory_output)`: sempre produz Candle válido.

### 8.4 E2E

N/A (esta spec é meta; E2E fica nas specs que usam).

---

## 9. Notas de implementação

### 9.1 Arquivos a criar

- `tests/conftest.py` (se não existe de SPEC-FND-01; expandir se sim)
- `tests/integration/conftest.py`
- `tests/factories/__init__.py`
- `tests/factories/candles.py`, `signals.py`, `positions.py`, `orders.py`
- `tests/fixtures/.gitkeep` + primeiras fixtures em subdiretórios
- `docker-compose.test.yml` (Postgres 16 + Redis 7)
- Update `pyproject.toml`: markers, `[tool.pytest.ini_options]`, `[tool.coverage.*]`
- Update `.github/workflows/ci.yml`: jobs separados

### 9.2 Padrões a seguir

- **Arrange-Act-Assert** estrutura explícita em testes grandes (comentários // Arrange, // Act, // Assert opcionais).
- **Testes unit rápidos** (<100ms); se >1s, marker `slow`.
- **Integration com fixtures scope=session** para containers.
- **Nunca `time.sleep` em test** — use `freezegun` ou `asyncio.sleep` com mock.
- **`caplog.set_level("INFO")` + assert em `caplog.records`** para testar logs.

### 9.3 Anti-padrões e pitfalls

- **Não dependência entre testes** — cada teste roda standalone (sem ordenação).
- **Não usar `time.time()` ou `datetime.now()` sem freeze** — testes dependentes de tempo são flaky.
- **Não mockar o que você possui** — mock APIs externas (Bybit), não suas próprias classes.
- **Não testar getters/setters triviais** — foco em business logic.
- **Não usar `import *` em testes** — imports explícitos.
- **Não deixar `xfail` ou `skip` sem razão documentada**.

### 9.4 Dependências

Já declaradas em SPEC-FND-01:
- `pytest`, `pytest-asyncio`, `pytest-cov`, `hypothesis`
- Adicionar: `fakeredis[lua]`, `testcontainers[postgres,redis]`, `freezegun`, `aiosqlite` (in-memory unit DB), `httpx` (mock HTTP calls to Bybit).

---

## 10. Open questions

- **OQ-01**: Docker-compose vs testcontainers — qual primário? Proposta: **testcontainers** em CI (managed lifecycle), **docker-compose** para dev manual (mais explícito).
- **OQ-02**: `pytest-xdist` para paralelização? Proposta: **sim, com `-n auto` opcional**; bounded contexts são independentes, paraleliza bem.
- **OQ-03**: Snapshot testing (como jest snapshots) via `syrupy`? Proposta: **não no MVP**; pode ser útil para serialização determinística de DailySnapshot (SPEC-ORC-02), mas asserts explícitos são mais rastreáveis.
- **OQ-04**: Coverage threshold por bounded context separado ou agregado? Proposta: **agregado por camada** (domain/infra/application); thresholds diferentes.
- **OQ-05**: E2E roda em CI manual (workflow_dispatch) ou scheduled nightly? Proposta: **workflow_dispatch** no MVP; nightly quando paper trading estabilizar.

---

## 11. Changelog

| Versão | Data | Autor | Mudança |
|--------|------|-------|---------|
| 0.1.0-draft | 2026-04-22 | Bruno / Claude | Criação inicial da spec |
