# SPEC-FND-02: Persistence Schema (Postgres + Alembic)

**ID**: SPEC-FND-02
**Status**: Draft
**Versão**: 0.1.0-draft
**Autor**: Bruno Bracaioli / B2 Tech
**Data**: 2026-04-22
**Master refs**: SPEC-ada-v1.3 §5.1, §5.2, §6 (contrato implícito com Redis), §13.3
**Depends on**: SPEC-FND-01 (bootstrap), SPEC-FND-03 (Settings para resolver DB URL)
**Blocks**: SPEC-CTX-01..05 (todos persistem), SPEC-ORC-01, SPEC-ORC-02

---

## 1. Propósito

Materializar o modelo de dados da §5 da master em **migrations Alembic versionadas**, com cliente Supabase Postgres configurado, modelos SQLAlchemy/SQLModel mapeados, e seed script para popular fixtures em dev. Sem persistência, nenhum bounded context pode completar seu ciclo (fetch candles, persistir signals, registrar trades, etc.).

Outcome: `alembic upgrade head` aplica o schema completo em um banco Supabase vazio; `alembic downgrade base` remove tudo; round-trip é seguro.

---

## 2. Escopo

### 2.1 Dentro do escopo

- `alembic.ini` + `alembic/env.py` parametrizado por env.
- Migration inicial `0001_initial_schema.py` criando todas as tabelas da §5.1.
- Índices, PKs e FKs conforme §5.1.
- `src/ada/infrastructure/persistence/supabase_client.py` — cliente com pool de conexão (SQLAlchemy engine).
- `src/ada/infrastructure/persistence/models.py` — modelos SQLAlchemy (ou SQLModel) para todas as tabelas.
- `src/ada/infrastructure/persistence/repositories/` — um repo por entidade (Candle, Signal, Position, Order, RiskDecision, DailyStats, AnchorProof), com interfaces declaradas no domain layer em cada bounded context.
- Seed script `scripts/seed_dev_data.py` — popula candles de teste em DB dev.
- Runbook de rollback em `docs/runbooks/alembic-rollback.md`.

### 2.2 Fora do escopo

- Migrations de features futuras (ex: tabela multi-tenancy) → quando surgirem, spec própria.
- Conexão com Redis → SPEC-FND-04.
- Schema `paper` para paper_balances (§9.1) → SPEC-CTX-04 adiciona via nova migration quando PaperBroker existir.
- Query optimization avançada (materialized views, partitioning) → pós-MVP.

---

## 3. Contratos e interfaces

### 3.1 Envs consumidas

| Nome | Obrigatório | Descrição |
|------|-------------|-----------|
| `SUPABASE_URL` | sim | URL base da instância Supabase |
| `SUPABASE_DB_URL_SECRET` | sim (prod/staging) | Secret Manager ref p/ connection string Postgres |
| `SUPABASE_DB_URL` | opcional (dev) | Override direto em dev local |

### 3.2 Cliente Postgres

```python
# src/ada/infrastructure/persistence/supabase_client.py
from sqlalchemy.ext.asyncio import AsyncEngine, create_async_engine
from ada.config import settings

def build_engine() -> AsyncEngine:
    url = settings.resolve_db_url()
    return create_async_engine(
        url,
        pool_size=5,
        max_overflow=5,
        pool_pre_ping=True,
        pool_recycle=3600,
    )
```

### 3.3 Schema DDL (literal da §5.1 da master)

Tabelas mandatórias:

- `market_candles` — PK composta `(symbol, timeframe, open_time)`, índice `(symbol, open_time DESC)`.
- `signals` — PK `id UUID`, índices `(symbol, generated_at DESC)` e `(signal_strength) WHERE signal_type != 'hold'`.
- `risk_decisions` — PK `id UUID`, FK `signal_id → signals(id)`.
- `orders` — PK `id UUID`, UNIQUE `exchange_order_id`, UNIQUE `client_order_id`, índices `(status)` e `(symbol, created_at DESC)`, FK `signal_id → signals(id)`.
- `positions` — PK `id UUID`, FKs `entry_order_id` e `exit_order_id` → `orders(id)`, índices `(status)` e `(symbol, entry_time DESC)`.
- `daily_stats` — PK `date`.
- `anchor_proofs` — PK `id UUID`, UNIQUE `snapshot_date`, índice `(snapshot_date DESC)`.

Toda DDL deve copiar **literalmente** a seção 5.1 da master (precision NUMERIC(20,8) para preços, NUMERIC(28,8) para volumes, JSONB para metadata/snapshot_json, `gen_random_uuid()` para UUIDs). Mudar precisão ou tipo aqui é mudança de SPEC master primeiro.

### 3.4 Modelos SQLAlchemy (assinatura)

```python
# src/ada/infrastructure/persistence/models.py
from decimal import Decimal
from uuid import UUID

from sqlalchemy import Index, ForeignKey, UniqueConstraint
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

class Base(DeclarativeBase): ...

class MarketCandleModel(Base):
    __tablename__ = "market_candles"
    symbol: Mapped[str] = mapped_column(primary_key=True)
    timeframe: Mapped[str] = mapped_column(primary_key=True)
    open_time: Mapped["datetime"] = mapped_column(primary_key=True)
    # ... campos conforme §5.1
    __table_args__ = (
        Index("idx_candles_symbol_time", "symbol", "open_time", postgresql_using="btree"),
    )

# ... demais modelos
```

### 3.5 Interfaces de repositório (declaradas pelo domain, implementadas aqui)

Cada bounded context declara sua interface de repositório (Protocol). `infrastructure/persistence/repositories/` implementa cada uma com SQLAlchemy.

```python
# Exemplo — a interface vive em src/ada/domain/market_data/repository.py (SPEC-CTX-01)
class CandleRepository(Protocol):
    async def save_batch(self, candles: list[Candle]) -> None: ...
    async def fetch_recent(self, symbol: Symbol, limit: int) -> list[Candle]: ...

# A implementação vive aqui em src/ada/infrastructure/persistence/repositories/candles.py
class PgCandleRepository(CandleRepository):
    def __init__(self, engine: AsyncEngine) -> None: ...
```

---

## 4. Comportamento

### 4.1 Invariantes do schema

- [ ] PK composta de `market_candles` previne duplicação de candle.
- [ ] `client_order_id` UNIQUE garante idempotência de orders (SPEC-CTX-04).
- [ ] FKs declaradas com `ON DELETE RESTRICT` (não permite apagar signal que tem order).
- [ ] Todas as colunas de valor monetário usam `NUMERIC(20,8)` (preço/quantidade) ou `NUMERIC(28,8)` (volume agregado). Nunca `FLOAT` ou `DOUBLE`.
- [ ] Timezones: todas as colunas `TIMESTAMPTZ` (nunca `TIMESTAMP` sem tz). Valor em UTC sempre.
- [ ] `snapshot_hash` em `anchor_proofs` é TEXT de 64 chars (SHA-256 hex).

### 4.2 Alembic env.py

```python
# alembic/env.py
from ada.config import settings
from ada.infrastructure.persistence.models import Base

def run_migrations_online() -> None:
    connectable = create_engine(settings.resolve_db_url_sync())
    with connectable.connect() as connection:
        context.configure(
            connection=connection,
            target_metadata=Base.metadata,
            compare_type=True,
            compare_server_default=True,
        )
        with context.begin_transaction():
            context.run_migrations()
```

Autogenerate deve detectar mudanças em modelos → geração de migration com `alembic revision --autogenerate -m "..."`.

### 4.3 Operações de migration

- `alembic upgrade head` → aplica todas as pendentes.
- `alembic downgrade -1` → reverte última.
- `alembic history` → lista ordenada de revisões.
- `alembic current` → revisão aplicada no DB atual.

### 4.4 Seed script

`scripts/seed_dev_data.py` — executa apenas em `ENVIRONMENT=dev`; recusa em prod/staging.

Populações mínimas:
- 500 candles sintéticos de BTC/USDT (série aleatória com seed fixa `SEED=42`).
- 10 signals variados cobrindo todos os `SignalStrength`.
- 5 orders fictícias em diferentes estados.

---

## 5. Dados

### 5.1 Entidades de domínio vs modelos de persistência

**Regra**: entidades Pydantic do domain (ex: `Candle` em SPEC-CTX-01) são imutáveis, não conhecem SQLAlchemy. Modelos de persistência vivem em `infrastructure/persistence/models.py` e têm métodos `to_domain()` e `from_domain()` para conversão.

### 5.2 Migrations

- `alembic/versions/0001_initial_schema.py` — todas as tabelas da §5.1.
- Nomeação: `NNNN_<slug>_<descrição>.py` (Alembic autogen naming).

### 5.3 Fixtures

`tests/fixtures/candles_btcusdt_sample.json` — 100 candles sintéticos para testes de integração.

---

## 6. Edge cases e modos de falha

| Cenário | Comportamento esperado | Observabilidade |
|---------|------------------------|-----------------|
| DB indisponível no startup | `build_engine()` com `pool_pre_ping=True` detecta, loga ERROR, `exit 1` | Sentry |
| Migration falha no meio | Alembic rollback automático (dentro de transação) | stdout + Sentry |
| Duplicate key em INSERT | Upsert via `ON CONFLICT` para candles (idempotente); outras tabelas com UUID PK não colidem | log DEBUG |
| Connection pool exausto | SQLAlchemy raise `TimeoutError` após 30s; propagar | métrica `db_pool_exhausted_total` |
| Latência alta Supabase | `pool_recycle=3600` evita conexões zumbis; Supabase PgBouncer em transaction mode | métrica `db_query_duration_seconds` |

---

## 7. Critérios de aceitação

- [ ] `alembic upgrade head` em DB vazio cria todas as 7 tabelas da §5.1.
- [ ] `\dt` no psql lista exatamente: `market_candles`, `signals`, `risk_decisions`, `orders`, `positions`, `daily_stats`, `anchor_proofs`, `alembic_version`.
- [ ] Todos os índices da §5.1 presentes (`\di`).
- [ ] `alembic downgrade -1` + `alembic upgrade head` round-trip sem erro.
- [ ] `pytest tests/integration/test_persistence.py` passa (contra docker-compose postgres ou Supabase dev instance).
- [ ] `mypy --strict src/ada/infrastructure/persistence/` = 0 erros.
- [ ] `python scripts/seed_dev_data.py` em dev popula fixtures; em staging/prod falha com mensagem clara.
- [ ] `runbooks/alembic-rollback.md` documenta procedimento de rollback testado em staging.
- [ ] Tipo `Decimal(20,8)` verificado em `market_candles.open` (não `FLOAT`).
- [ ] Round-trip de um Candle (`domain → model → DB → model → domain`) preserva precisão decimal exata.

---

## 8. Plano de testes

### 8.1 Unit

- `test_model_to_domain`: `MarketCandleModel.to_domain()` retorna `Candle` com todos os campos corretos e precisão preservada.
- `test_domain_to_model`: inverso.
- `test_models_schema_matches_ddl`: reflecting o schema do banco contra `Base.metadata` não mostra diff.

### 8.2 Integration

- `test_upsert_candles_idempotent`: inserir mesmo batch 2x → 1 entrada, sem erro.
- `test_fk_enforcement`: delete em `signals` com order referenciando falha com `IntegrityError`.
- `test_pool_recovery`: força disconnect → próxima query funciona (pool_pre_ping).
- `test_alembic_roundtrip`: upgrade → downgrade → upgrade sem diff.

### 8.3 Property-based

- `test_decimal_precision_preserved`: para qualquer Decimal sintético com até 8 casas, round-trip preserva exatamente (hypothesis).

### 8.4 E2E

N/A — cobertos em SPEC-ORC-01 end-to-end.

---

## 9. Notas de implementação

### 9.1 Arquivos a criar

- `alembic.ini`
- `alembic/env.py`, `alembic/script.py.mako`
- `alembic/versions/0001_initial_schema.py`
- `src/ada/infrastructure/persistence/__init__.py` (já existe de SPEC-FND-01)
- `src/ada/infrastructure/persistence/supabase_client.py`
- `src/ada/infrastructure/persistence/models.py`
- `src/ada/infrastructure/persistence/repositories/__init__.py`
- `src/ada/infrastructure/persistence/repositories/candles.py` (stub; implementação completa em SPEC-CTX-01)
- `src/ada/infrastructure/persistence/repositories/signals.py` (stub)
- `src/ada/infrastructure/persistence/repositories/orders.py` (stub)
- `src/ada/infrastructure/persistence/repositories/positions.py` (stub)
- `src/ada/infrastructure/persistence/repositories/risk_decisions.py` (stub)
- `src/ada/infrastructure/persistence/repositories/daily_stats.py` (stub)
- `src/ada/infrastructure/persistence/repositories/anchor_proofs.py` (stub)
- `scripts/seed_dev_data.py`
- `docker-compose.yml` (serviços Postgres + Redis para dev/test local)
- `docs/runbooks/alembic-rollback.md`

### 9.2 Padrões a seguir

- **Async SQLAlchemy 2.0 style** (`AsyncSession`, `select(...)`), nunca sync na hot path.
- **Decimal** em todo lugar que representa preço/volume; converter entre `str` (JSON/log) e `Decimal` nas bordas.
- **UTC + TIMESTAMPTZ**; nunca `datetime.now()` sem `tz=timezone.utc`.
- **Repositórios retornam entidades de domínio**, nunca modelos SQLAlchemy. Cross-boundary leakage é proibido.
- **Upsert para candles** (`INSERT ... ON CONFLICT DO UPDATE`) porque refetch pode re-inserir o mesmo candle.

### 9.3 Anti-padrões e pitfalls

- **Não usar `sqlmodel` e `sqlalchemy` misturados** — escolher um. Proposta: SQLAlchemy 2.0 ORM puro (SQLModel tem bugs com async em certas versões).
- **Não armazenar `Decimal` como `FLOAT`** — precisão é não-negociável.
- **Não confiar em Supabase GraphQL/REST** — usamos conexão Postgres direta via SQLAlchemy.
- **Não habilitar RLS** no MVP — o acesso é service-role only. RLS é overhead injustificado aqui.
- **Não esquecer `TIMESTAMPTZ`** — Supabase aceita `TIMESTAMP` sem warning, mas perde tz semantics.

### 9.4 Dependências

Já declaradas em SPEC-FND-01: `sqlalchemy`, `alembic`, `psycopg[binary]`. Nenhuma nova.

---

## 10. Open questions

- **OQ-01**: SQLAlchemy 2.0 ORM vs SQLModel? Proposta: SQLAlchemy puro. Aberto.
- **OQ-02**: Supabase PgBouncer em transaction mode vs session mode? Proposta: **transaction mode** (compatível com connection pooling no Cloud Run). Verificar limitação de PREPARE statements.
- **OQ-03**: RLS no Supabase? Proposta: **não** no MVP (service-role única). Reavaliar se multi-tenant entrar em Fase 5.
- **OQ-04**: Alembic `autogenerate` ou migrations escritas à mão? Proposta: autogenerate como rascunho inicial, revisão e ajuste manual antes de commit.
- **OQ-05**: SSL obrigatório na connection string (sslmode=require)? Proposta: **sim em prod/staging**, opcional em dev local.

---

## 11. Changelog

| Versão | Data | Autor | Mudança |
|--------|------|-------|---------|
| 0.1.0-draft | 2026-04-22 | Bruno / Claude | Criação inicial da spec |
