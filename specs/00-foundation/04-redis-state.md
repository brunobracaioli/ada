# SPEC-FND-04: Redis State Contract

**ID**: SPEC-FND-04
**Status**: Draft
**Versão**: 0.1.0-draft
**Autor**: Bruno Bracaioli / B2 Tech
**Data**: 2026-04-22
**Master refs**: SPEC-ada-v1.3 §6, §14.2
**Depends on**: SPEC-FND-01, SPEC-FND-03 (resolve_redis_url)
**Blocks**: SPEC-CTX-03 (circuit breaker), SPEC-CTX-04 (balance cache), SPEC-ORC-01 (cycle lock), SPEC-FND-05 (observabilidade pode usar rate limits)

---

## 1. Propósito

Cliente Redis tipado com contratos explícitos para cada responsabilidade declarada na §6 da master: lock global de ciclo, estado de posições por symbol, circuit breaker diário, cache de saldo USDT, e feature flags (§14.2). Cada responsabilidade é uma classe dedicada com interface restrita — ninguém do domínio fala com Redis cru.

Outcome: `TradingCycle` pega `lock_manager.acquire()`, `PositionStateRepo.get("BTCUSDT")`, `CircuitBreakerRepo.is_tripped()` — três abstrações; Redis invisível atrás delas.

---

## 2. Escopo

### 2.1 Dentro do escopo

- `src/ada/infrastructure/cache/redis_client.py` — wrapper async tipado do cliente Redis (upstash/redis).
- `src/ada/infrastructure/cache/lock_manager.py` — `LockManager` com SET NX EX + release seguro (script Lua para compare-and-delete).
- `src/ada/infrastructure/cache/position_state.py` — `PositionStateRepo` (hash por symbol).
- `src/ada/infrastructure/cache/circuit_breaker.py` — `CircuitBreakerRepo` com TTL até próxima UTC midnight.
- `src/ada/infrastructure/cache/balance_cache.py` — `BalanceCache` (60s TTL).
- `src/ada/infrastructure/cache/feature_flags.py` — implementação do `FeatureFlags` Protocol (declarado em SPEC-FND-03).
- Contratos de keys documentados em tabela (§3.3 abaixo).

### 2.2 Fora do escopo

- Reconciliação de divergência entre Redis e Postgres → SPEC-CTX-05 (reporting).
- Redis Streams para event log → pós-MVP.
- Pub/sub para notificações cross-process → pós-MVP (trading cycle é single-process por design).

---

## 3. Contratos e interfaces

### 3.1 Keys padronizadas (§6.1 da master)

| Key | Tipo Redis | TTL | Escritor | Leitor | Propósito |
|-----|-----------|-----|----------|--------|-----------|
| `lock:trading_cycle` | String | 120s | TradingCycle (SPEC-ORC-01) | TradingCycle | Lock global de ciclo |
| `position:{symbol}` | Hash | sem TTL | PositionStateRepo | Signal engine, Risk manager | Estado corrente (FLAT/LONG, entry_price, entry_time) |
| `circuit_breaker:daily_loss` | String | até próxima UTC midnight | Reporting (quando detecta loss ≥ limite) | Risk manager | Flag de CB ativo |
| `last_cycle:{symbol}` | String (ISO timestamp) | 900s | TradingCycle | Observability | Último ciclo bem-sucedido |
| `balance:usdt` | String (Decimal stringified) | 60s | BybitBroker / PaperBroker | Risk manager | Cache de saldo |
| `flag:trading_enabled` | String (`"true"`/`"false"`) | sem TTL | CLI admin | Risk manager | Kill switch global |
| `flag:symbol_enabled:{symbol}` | String | sem TTL | CLI admin | Signal engine | Toggle por symbol |
| `lot_size:{symbol}` | Hash (step, min, max) | 86400s | BybitBroker | Risk sizer | Cache de lot size (refresh diário) |

### 3.2 `LockManager`

```python
# src/ada/infrastructure/cache/lock_manager.py
from contextlib import asynccontextmanager

class LockAcquisitionFailed(Exception): ...

class LockManager:
    def __init__(self, redis: Redis, key: str, ttl_seconds: int) -> None: ...

    @asynccontextmanager
    async def acquire(self, owner_id: str) -> AsyncIterator[None]:
        """
        SET key owner_id NX EX ttl.
        Release: script Lua que DEL apenas se value == owner_id (evita release de lock de outro).
        Raise LockAcquisitionFailed se não adquire.
        """
```

Uso:
```python
lock = LockManager(redis, "lock:trading_cycle", ttl_seconds=120)
try:
    async with lock.acquire(owner_id=run_id):
        # ciclo roda aqui
        ...
except LockAcquisitionFailed:
    logger.warning("trading_cycle_lock_not_acquired", run_id=run_id)
    sys.exit(0)
```

### 3.3 `PositionStateRepo`

```python
class PositionStateRepo:
    async def get(self, symbol: str) -> PositionState | None: ...
    async def set(self, symbol: str, state: PositionState) -> None: ...
    async def clear(self, symbol: str) -> None: ...

class PositionState(BaseModel):
    symbol: str
    side: Literal["long", "flat"]
    entry_price: Decimal | None = None
    entry_time: datetime | None = None
    entry_candle_close_time: datetime | None = None
    quantity: Decimal | None = None
    position_id_db: UUID | None = None  # link p/ Postgres positions.id
```

**Razão de guardar em Redis E Postgres**: Redis é autoridade para estado "quente" lido pelo signal engine a cada ciclo (latência baixa). Postgres é autoridade auditável pós-fato. Reconciliação em SPEC-CTX-05 valida convergência.

### 3.4 `CircuitBreakerRepo`

```python
class CircuitBreakerRepo:
    async def is_tripped(self) -> bool: ...
    async def trip(self, reason: str) -> None:
        """Seta key com TTL calculado para próxima UTC midnight."""
    async def reset(self) -> None: ...
```

TTL cálculo:
```python
now = datetime.now(timezone.utc)
next_midnight = (now + timedelta(days=1)).replace(hour=0, minute=0, second=0, microsecond=0)
ttl_seconds = int((next_midnight - now).total_seconds())
```

### 3.5 `FeatureFlags` (implementação)

```python
class RedisFeatureFlags(FeatureFlags):
    def __init__(self, redis: Redis) -> None: ...

    async def is_trading_enabled(self) -> bool:
        value = await self.redis.get("flag:trading_enabled")
        return value != b"false"  # default True se ausente

    async def is_symbol_enabled(self, symbol: str) -> bool: ...

    async def set(self, key: str, value: bool) -> None: ...
```

### 3.6 Cliente wrapper

```python
# src/ada/infrastructure/cache/redis_client.py
from redis.asyncio import Redis

async def build_redis_client() -> Redis:
    url = settings.resolve_redis_url()
    return Redis.from_url(
        url,
        decode_responses=False,  # preserva bytes; conversão explícita nas repos
        socket_timeout=5.0,
        socket_connect_timeout=2.0,
        retry_on_timeout=True,
        health_check_interval=30,
    )
```

---

## 4. Comportamento

### 4.1 Invariantes

- [ ] Lock release só funciona se owner bate — script Lua CAS obrigatório.
- [ ] Circuit breaker TTL sempre até próxima UTC midnight (nunca timezone local).
- [ ] PositionStateRepo.set é idempotente — re-escrever mesmo state não quebra invariantes.
- [ ] Feature flag default: `trading_enabled = true` se key ausente (não bloqueia por omissão em dev); mas em prod, Terraform popula explicitamente.
- [ ] `decode_responses=False` em todo uso — cada repo faz encode/decode explícito (mais type-safe, menos surpresas com bytes vs str).

### 4.2 Script Lua para release seguro

```lua
-- release_if_owner.lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
```

### 4.3 Reconexão automática

Redis pode perder conexão (Upstash pode ter partições transitórias). Cliente tem `retry_on_timeout=True` e `health_check_interval=30`. Para operações críticas (lock acquire), falha de rede é **fail-fast** (melhor não rodar ciclo que rodar com estado inconsistente).

### 4.4 Testes sem Redis real

Fixture `tests/conftest.py` usa `fakeredis` para unit tests e `testcontainers` ou `docker-compose` para integration tests.

---

## 5. Dados

Sem persistência própria. Estado é efêmero em Redis.

### 5.1 Schemas Pydantic

- `PositionState` (§3.3)
- `LotSize` — schema auxiliar para `lot_size:{symbol}`:
  ```python
  class LotSize(BaseModel):
      step_size: Decimal  # incremento mínimo de qty
      min_quantity: Decimal
      max_quantity: Decimal
      refreshed_at: datetime
  ```

---

## 6. Edge cases e modos de falha

| Cenário | Comportamento esperado | Observabilidade |
|---------|------------------------|-----------------|
| Redis indisponível no startup | Cliente retry 3x; se falhar, raise; ciclo falha fail-fast | Sentry |
| Lock TTL expira mid-ciclo | Outro processo pode adquirir; release do 1º falha silently (script CAS). **Risco de dupla execução**; TTL de 120s é dimensionado para ciclo de <30s típico | métrica `lock_expired_mid_cycle_total` |
| Circuit breaker setado mas TTL errado | CB permanece ativo além de UTC midnight ou reset cedo. **Mitigação**: teste unit com `freezegun` verifica cálculo de TTL em diversas horas do dia | — |
| Race em PositionStateRepo.set | Dois ciclos concorrentes escrevem — mas lock previne concorrência. Sem lock, usar `HSET ... XX` para atualizar só se existe | — |
| Feature flag default ausente em prod | Fallback `true` para trading_enabled pode ser perigoso. **Mitigação**: Terraform popula flags explicitamente no deploy (SPEC-OPS-01) | assert no CI |
| Clock drift cliente vs Redis | TTL em Redis é relativo — drift é irrelevante | — |

---

## 7. Critérios de aceitação

- [ ] `pytest tests/unit/infrastructure/test_lock_manager.py` passa 100% incluindo:
  - lock adquirido → outro acquire falha com LockAcquisitionFailed
  - release com owner correto funciona
  - release com owner errado não apaga (simula processo morto)
- [ ] `pytest tests/integration/test_redis_real.py` (contra fakeredis OU container) passa.
- [ ] `mypy --strict src/ada/infrastructure/cache/` = 0 erros.
- [ ] Cálculo de TTL de CB passa em 4 casos (00:01 UTC, 11:59 UTC, 23:59 UTC, segunda 00:00 UTC).
- [ ] `PositionStateRepo` round-trip preserva Decimal precision.
- [ ] Feature flag default correto: key ausente → `is_trading_enabled() == True`.
- [ ] Script Lua CAS carregado uma única vez via `SCRIPT LOAD` e cacheado.

---

## 8. Plano de testes

### 8.1 Unit

- `test_lock_acquire_release_happy_path`
- `test_lock_double_acquire_fails`
- `test_lock_release_wrong_owner_no_op`
- `test_lock_expired_after_ttl` (com `freezegun` ou fake Redis time)
- `test_cb_ttl_calculation` (parametrizado por hora do dia)
- `test_cb_trip_sets_flag`
- `test_cb_reset_clears`
- `test_position_state_roundtrip_decimal_precision`
- `test_feature_flag_default_true_when_missing`

### 8.2 Integration

- `test_lock_across_processes` (2 conexões Redis simultâneas, fakeredis ou container)
- `test_cb_ttl_real_redis_expires` (com testcontainers — marker `@pytest.mark.integration`)

### 8.3 Property-based

- `test_position_state_pydantic_roundtrip` (hypothesis gera PositionState; serialize/deserialize preserva)

### 8.4 E2E

N/A (E2E do cycle em SPEC-ORC-01)

---

## 9. Notas de implementação

### 9.1 Arquivos a criar

- `src/ada/infrastructure/cache/__init__.py`
- `src/ada/infrastructure/cache/redis_client.py`
- `src/ada/infrastructure/cache/lock_manager.py`
- `src/ada/infrastructure/cache/position_state.py`
- `src/ada/infrastructure/cache/circuit_breaker.py`
- `src/ada/infrastructure/cache/balance_cache.py`
- `src/ada/infrastructure/cache/feature_flags.py`
- `src/ada/infrastructure/cache/scripts/release_if_owner.lua`
- `tests/unit/infrastructure/cache/test_*.py` (um por módulo)
- `tests/integration/test_redis_integration.py`
- `tests/conftest.py` — fixture `redis_fake` (fakeredis) e `redis_real` (testcontainers)

### 9.2 Padrões a seguir

- **Async Redis client** (`redis.asyncio.Redis`), nunca sync.
- **`decode_responses=False`** + encode explícito por repo.
- **Injeção de dependência**: cada repo recebe `Redis` no construtor; não há singleton global de cliente.
- **Namespacing de keys**: SEMPRE prefixo (`lock:`, `position:`, etc.). Nunca colisões entre domínios.
- **TTL obrigatório** em keys transientes; keys sem TTL (positions, flags) documentadas no §3.1.

### 9.3 Anti-padrões e pitfalls

- **Nunca `KEYS *`** — use `SCAN` se precisar listar (não deveria precisar no MVP).
- **Nunca usar `decode_responses=True`** com Decimal — quebra precisão.
- **Não assumir que Redis é confiável para estado único** — Postgres é autoridade; Redis é cache + lock.
- **Não carregar script Lua toda chamada** — `SCRIPT LOAD` uma vez, usar `EVALSHA` depois.
- **Não usar `redis-py` sync no Cloud Run Job** — event loop async em todo lugar.

### 9.4 Dependências

Já declaradas em SPEC-FND-01: `redis>=5.0`, `types-redis`. Para teste: adicionar `fakeredis[lua]` e `testcontainers[redis]` em dev deps.

---

## 10. Open questions

- **OQ-01**: `fakeredis` vs `testcontainers` Redis em unit tests? Proposta: **fakeredis** para unit (rápido), `testcontainers` para integration (realismo).
- **OQ-02**: Upstash vs Redis Cloud vs Cloud Memorystore? Proposta: **Upstash** (master já indica, pay-per-request no MVP).
- **OQ-03**: Separar DBs lógicos (`SELECT 0` prod, `SELECT 1` paper, `SELECT 15` tests)? Upstash não suporta múltiplos DBs no free tier. Proposta: **prefixo de key por ambiente** (ex: `dev:lock:trading_cycle`).
- **OQ-04**: Feature flags admin CLI (`ada flag set trading_enabled false`) vive aqui ou em SPEC-ORC-01 (CLI geral)? Proposta: em SPEC-ORC-01 (CLI unificada).
- **OQ-05**: Cache de LotSize em Redis ou em memória de processo? Proposta: **Redis** (compartilhado entre cycle runs; mesmo Cloud Run Job com cold start lê cache).

---

## 11. Changelog

| Versão | Data | Autor | Mudança |
|--------|------|-------|---------|
| 0.1.0-draft | 2026-04-22 | Bruno / Claude | Criação inicial da spec |
