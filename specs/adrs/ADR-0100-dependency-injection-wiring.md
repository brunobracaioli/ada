# ADR-0100: Wiring de dependency injection via factory function (sem container)

**Status**: Accepted
**Data**: 2026-04-22
**Autor**: Bruno Bracaioli / B2 Tech
**Related specs**: SPEC-ORC-01 (trading cycle), SPEC-FND-02 (persistence), SPEC-FND-04 (redis), SPEC-FND-05 (observability)
**Related ADRs**: —

---

## Context

SPEC-ORC-01 introduz `src/ada/application/bootstrap.py` com a função `build_trading_cycle()` que materializa **todas** as dependências do sistema (SQLAlchemy engine, Redis client, todos os repos, broker, todos os services) e entrega um `TradingCycle` pronto para rodar.

Essa é a primeira vez que o código escreve wiring de DI para o projeto; decisões aqui se propagam para todos os entrypoints (`cloud_run_job.py`, `local_worker.py`, `cli.py`) e para estratégia de teste (mocks via injeção).

**Perguntas a resolver**:
1. Usamos um **DI container** (dependency-injector, wiring decorators) ou função plain?
2. Engine SQLAlchemy e cliente Redis são **singletons por processo** ou criados por invocação?
3. Como trocamos `BybitBroker` vs `PaperBroker` sem `if settings.use_paper`?

Contexto adicional:
- Aplicação é solo-Bruno no MVP.
- Cloud Run Job = processo efêmero (cold start ~200ms, vive ~30-60s por ciclo).
- Local worker = processo longevo (APScheduler roda meses).
- Testes unit mockam tudo; testes integration usam infra real (docker-compose); E2E usa Bybit testnet.

---

## Decision

**Decidimos: wiring via factory function plain em `src/ada/application/bootstrap.py`, sem container externo.**

Especificamente:

```python
# src/ada/application/bootstrap.py
async def build_trading_cycle(broker_kind: Literal["bybit", "paper"] | None = None) -> TradingCycle:
    # 1. Infra singletons-por-processo
    engine = build_engine()                     # SQLAlchemy AsyncEngine
    redis = await build_redis_client()          # redis.asyncio.Redis

    # 2. Observability (side-effect)
    configure_logging()
    init_sentry()

    # 3. Broker (DI point — trocável via config ou parâmetro)
    kind = broker_kind or _default_broker_kind(settings.environment)
    broker = await _build_broker(kind, redis=redis, engine=engine)

    # 4. Repositories (reusam engine/redis via construtor)
    candle_repo = PgCandleRepository(engine)
    signal_repo = PgSignalRepository(engine)
    risk_decision_repo = PgRiskDecisionRepository(engine)
    order_repo = PgOrderRepository(engine)
    position_repo = PgPositionRepository(engine)
    daily_stats_repo = PgDailyStatsRepository(engine)
    anchor_proof_repo = PgAnchorProofRepository(engine)

    # 5. Redis abstractions
    lock_manager = LockManager(redis, key="lock:trading_cycle", ttl_seconds=120)
    position_state_repo = RedisPositionStateRepo(redis)
    cb_repo = RedisCircuitBreakerRepo(redis)
    balance_cache = RedisBalanceCache(redis)
    feature_flags = RedisFeatureFlags(redis)

    # 6. Domain services
    signal_engine = DefaultSignalEngine(params=StrategyParams())
    risk_validator = DefaultRiskValidator(params=RiskParams(), ...)
    cb_manager = CircuitBreakerManager(cb_repo, params=RiskParams())
    executor = Executor(broker, order_repo, position_repo, position_state_repo, fill_timeout_seconds=10)
    reporter = DefaultReporter(...)
    alerter = LogOnlyAlerter()  # canal externo plug-in em SPEC-OPS-03

    # 7. TradingCycle (top-level orchestrator)
    deps = CycleDependencies(...)  # preenche tudo acima
    return TradingCycle(deps=deps, symbols=SYMBOLS)
```

**Regras**:
- Funções privadas `_build_*` para lógica condicional (ex: qual Broker).
- Nenhum singleton global além de `settings` (Pydantic Settings, já é singleton por importação).
- Engine e Redis são **criados uma vez por `build_trading_cycle()` call** e compartilhados entre todos os repos/services daquela invocação. Cloud Run Job = 1 call por vida do processo. Local worker = 1 call no boot, reusado pelos ciclos subsequentes.
- Trocar `Broker` é via parâmetro `broker_kind` (explícito em testes) ou `_default_broker_kind(environment)` (dev=paper, staging=paper, prod=bybit por default, override via env).
- Nos testes, `build_trading_cycle()` **nunca** é chamado. Testes constroem `CycleDependencies` manualmente com mocks/fakes.

---

## Alternatives considered

| Opção | Prós | Contras | Rejeitada porque |
|-------|------|---------|------------------|
| **dependency-injector** lib com container declarativo | Infra explícita; override trivial em testes | Dep extra; curva de aprendizado; magic com decorators `@inject`; fora do padrão vanilla Python | Overhead injustificado para solo-Bruno MVP |
| **Singletons globais módulo** (`engine = create_async_engine(...)` no top-level) | Mais conciso | Testes não conseguem swap facilmente; conflito entre `build_trading_cycle()` calls em teste | Torna testes de integration dolorosos |
| **FastAPI-style depends** (funções dependency que outras funções anotam) | Familiar para quem veio de FastAPI | Requer framework DI — aqui sem FastAPI; reinventar chamaria magic | Não vale o esforço sem framework |
| **Factory function plain** (decidida) | Explícito; testável; sem lib extra; fácil de rastrear | Mais verboso que container | — |

---

## Consequences

### Positive
- **Testabilidade**: testes constroem `CycleDependencies` com mocks/fakes, injetam em `TradingCycle(deps=..., symbols=...)`. Zero magic.
- **Rastreabilidade**: lendo `bootstrap.py` você vê **todo** o grafo de deps em ~60 linhas. `grep` sempre funciona.
- **Sem dep extra**: apenas stdlib + libs já declaradas em SPEC-FND-01.
- **Trocar Broker é explícito**: `build_trading_cycle(broker_kind="paper")`; nada de condicional escondido dentro de service.
- **Cloud Run Job cold start aceitável**: 1 engine + 1 redis create = ~200ms. Em cadence 15min, irrelevante.

### Negative / Trade-offs
- **Verbosidade**: `bootstrap.py` tem ~80-120 linhas quando todos os contexts forem implementados. Aceitável — é código lido uma vez, editado raro.
- **Sem hot-swap em runtime**: não dá para trocar broker mid-processo. Não é requisito do MVP.
- **Cada test integration que constrói TradingCycle tem que montar CycleDependencies manualmente**: factories em `tests/factories/` mitigam (ex: `build_cycle_deps_with_fakes()`).

### Neutral
- **Engine SQLAlchemy com pool_size=5 max_overflow=5**: suficiente para 1 processo × 3 symbols sequenciais. Se paralelização por symbol entrar (OQ-01 de SPEC-ORC-01), ajustar para 10+10.

---

## References

- [Dependency Injection in Python without a framework](https://www.cosmicpython.com/book/chapter_13_dependency_injection.html) — Cosmic Python, capítulo 13.
- [SQLAlchemy async engine lifecycle](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)
- `redis.asyncio.Redis` — conexões são thread-safe e reutilizáveis.

## Changelog

| Data | Autor | Mudança |
|------|-------|---------|
| 2026-04-22 | Bruno / Claude | Criação (Accepted direto, decisão sem bloqueio) |
