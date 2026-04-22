# SPEC-FND-03: Config & Secrets

**ID**: SPEC-FND-03
**Status**: Draft
**Versão**: 0.1.0-draft
**Autor**: Bruno Bracaioli / B2 Tech
**Data**: 2026-04-22
**Master refs**: SPEC-ada-v1.3 §3.3 `config/`, §10.1-10.3, §14.1, §14.2
**Depends on**: SPEC-FND-01 (bootstrap fornece estrutura de pastas e pyproject)
**Blocks**: SPEC-FND-02 (precisa de `resolve_db_url()`), SPEC-FND-04 (Redis URL), SPEC-FND-05 (Sentry DSN), todo o resto

---

## 1. Propósito

Sistema tipado de configuração (Pydantic Settings) com resolução de secrets via GCP Secret Manager em prod/staging, env vars diretas em dev, fallback para `.env` local. Validação fail-fast no startup — secret ausente ou mal formado derruba o processo imediatamente com mensagem acionável.

Outcome: `from ada.config import settings` em qualquer módulo retorna objeto tipado com todos os valores resolvidos, independentemente do ambiente. Nenhum módulo precisa saber que GCP Secret Manager existe — o resolver é transparente.

---

## 2. Escopo

### 2.1 Dentro do escopo

- `src/ada/config/settings.py` — `Settings` Pydantic BaseSettings com todas as envs da §14.1.
- `src/ada/config/strategy_params.py` — `StrategyParams` com defaults da §4.2.1.6 e `RiskParams` com limites da §4.3.2.
- `src/ada/infrastructure/secrets/gcp_secrets.py` — resolver de `projects/.../secrets/.../versions/latest` ou `projects/.../secrets/.../versions/N`.
- Precedência: env var direta > secret reference resolution > `.env` > default.
- Suporte a `ENVIRONMENT=dev|staging|prod` com defaults diferentes por ambiente.
- Feature flags via Redis (§14.2) — interface declarada aqui, implementação em SPEC-FND-04.
- Kill switch global (`flag:trading_enabled`) exposto via `settings.is_trading_enabled()`.
- Cache em memória de secrets com TTL configurável (default 5min).

### 2.2 Fora do escopo

- Leitura real do Redis para feature flags → SPEC-FND-04 implementa.
- Rotação de secrets → SPEC-OPS-03 (Onda B).
- Criação/upload de secrets no GCP SM → procedimento manual ou Terraform (SPEC-OPS-01).

---

## 3. Contratos e interfaces

### 3.1 `Settings` class

```python
# src/ada/config/settings.py
from enum import Enum
from pydantic import Field, HttpUrl
from pydantic_settings import BaseSettings, SettingsConfigDict

class Environment(str, Enum):
    DEV = "dev"
    STAGING = "staging"
    PROD = "prod"

class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        extra="ignore",
        case_sensitive=False,
    )

    environment: Environment = Environment.DEV
    log_level: str = "INFO"

    # Bybit
    bybit_api_key_secret: str
    bybit_api_secret_secret: str
    bybit_testnet: bool = False  # True em dev

    # Supabase
    supabase_url: HttpUrl
    supabase_db_url_secret: str
    supabase_db_url: str | None = None  # override dev

    # Upstash Redis
    upstash_redis_url_secret: str
    upstash_redis_url: str | None = None

    # Sentry
    sentry_dsn_secret: str | None = None
    sentry_dsn: str | None = None

    # Estratégia (§4.2.1.6)
    strategy_lookback: int = 60
    strategy_entry_threshold: float = 2.0
    strategy_stop_threshold: float = 3.0

    # Risco (§4.3.2)
    risk_per_trade_usdt: float = 20.0
    risk_max_positions: int = 3
    risk_daily_loss_limit_usdt: float = 5.0

    # Auditoria / anchoring
    anchor_method: str = "opentimestamps"  # opentimestamps | polygon | base | eas

    def resolve_db_url(self) -> str: ...
    def resolve_redis_url(self) -> str: ...
    def resolve_bybit_credentials(self) -> tuple[str, str]: ...
    def resolve_sentry_dsn(self) -> str | None: ...

settings = Settings()  # singleton; import do módulo dispara validação
```

### 3.2 Resolver de secrets

```python
# src/ada/infrastructure/secrets/gcp_secrets.py
from google.cloud import secretmanager

class SecretResolver:
    def __init__(self, cache_ttl_seconds: int = 300) -> None: ...

    def resolve(self, reference_or_literal: str) -> str:
        """
        Se `reference_or_literal` bate regex `^projects/[^/]+/secrets/[^/]+/versions/.+$`,
        resolve via GCP Secret Manager (com cache). Caso contrário, retorna literal.
        """
```

### 3.3 `StrategyParams` e `RiskParams`

```python
# src/ada/config/strategy_params.py
from decimal import Decimal
from pydantic import BaseModel, Field

class StrategyParams(BaseModel):
    """Parâmetros da §4.2.1.6 da SPEC master."""
    n_price: int = 60
    n_vol: int = 60
    n_rvol: int = 20
    n_vwap: int = 96
    price_entry_threshold: Decimal = Decimal("2.0")
    price_stop_threshold: Decimal = Decimal("3.0")
    price_exit_threshold: Decimal = Decimal("0.0")
    vol_shock_threshold: Decimal = Decimal("1.5")
    rvol_min_threshold: Decimal = Decimal("1.3")
    vwap_max_deviation: Decimal = Decimal("-0.002")
    min_quote_volume_abs: Decimal = Decimal("100000")
    max_hold_candles: int = 12
    rvol_regime_filter: Decimal = Decimal("5.0")  # §4.2.3.3

class RiskParams(BaseModel):
    """Limites da §4.3.2."""
    per_trade_quote_usdt: Decimal = Decimal("20")
    max_positions_per_symbol: int = 1
    max_positions_total: int = 3
    max_total_allocation_usdt: Decimal = Decimal("60")
    daily_loss_limit_usdt: Decimal = Decimal("-5")
    min_account_balance_usdt: Decimal = Decimal("100")
    min_trade_alert_usdt: Decimal = Decimal("50")  # §10.4
```

### 3.4 Feature flags interface (declarada aqui, implementada em SPEC-FND-04)

```python
# src/ada/config/feature_flags.py
from typing import Protocol

class FeatureFlags(Protocol):
    async def is_trading_enabled(self) -> bool: ...
    async def is_symbol_enabled(self, symbol: str) -> bool: ...
    async def set(self, key: str, value: bool) -> None: ...
```

---

## 4. Comportamento

### 4.1 Invariantes

- [ ] Singleton `settings` é idempotente — importações múltiplas retornam mesma instância.
- [ ] Validação ocorre no momento da importação, não lazy. Secret faltante → `ImportError` com stacktrace legível.
- [ ] Secrets resolvidos são **nunca logados** (Sentry `before_send` + formatter de logs mascara).
- [ ] Precedência determinística: env direta > secret resolved > .env > default.

### 4.2 Precedência de resolução (exemplo para DB URL)

```
def resolve_db_url(self) -> str:
    # 1. Override direto (dev local)
    if self.supabase_db_url:
        return self.supabase_db_url

    # 2. Secret reference
    if self.supabase_db_url_secret:
        return SecretResolver().resolve(self.supabase_db_url_secret)

    raise ConfigurationError("SUPABASE_DB_URL_SECRET ou SUPABASE_DB_URL deve estar definido")
```

### 4.3 Cache de secrets

- TTL default 5min (configurável via `SECRET_CACHE_TTL_SECONDS`).
- Chave de cache: string do secret reference.
- Invalidação manual via `SecretResolver().invalidate(reference)` (útil em rotação).
- Cache é **in-memory e por processo** — não atravessa reinícios do Cloud Run Job, o que é desejável (rotação de key garante adoção no próximo ciclo).

### 4.4 Comportamento por ambiente

| Ambiente | Bybit | Comportamento de secrets |
|----------|-------|--------------------------|
| `dev` | testnet | Permite literais em env / .env; secret refs também funcionam se GCP auth disponível |
| `staging` | mainnet com limites baixos | Exige secret refs; literais em .env emitem WARN |
| `prod` | mainnet full | Exige secret refs; literais em .env são ERRO |

---

## 5. Dados

Sem persistência própria. Feature flags vivem em Redis (SPEC-FND-04).

### 5.1 Arquivo `.env.example`

Já definido em SPEC-FND-01 §3.4.

### 5.2 Fixtures de teste

`tests/fixtures/env_fixtures/.env.test` — envs sintéticas para testes unitários (todas com valores literais, zero chamadas ao GCP SM).

---

## 6. Edge cases e modos de falha

| Cenário | Comportamento esperado | Observabilidade |
|---------|------------------------|-----------------|
| Secret ref mal formado | `SecretResolver` raise `InvalidSecretReference` com a string | log ERROR + exit 1 |
| GCP SM unreachable no startup | `ResourceExhausted` ou `Unauthenticated` propaga; processo morre | Sentry + stdout |
| Secret versão `latest` não existe | `NotFound` → mensagem "verifique se o secret foi criado em SPEC-OPS-01" | log ERROR + exit 1 |
| Env var obrigatória ausente | `pydantic.ValidationError` no import; nome do campo exibido | traceback |
| `.env` contém secret literal em prod | Pydantic validator rejeita; processo não sobe | Sentry + exit 1 |
| Clock skew afeta cache TTL | Irrelevante (TTL é monotonic) | — |

---

## 7. Critérios de aceitação

- [ ] `python -c "from ada.config import settings; print(settings.environment)"` imprime `dev` sem configuração extra.
- [ ] `ENVIRONMENT=staging python -c "from ada.config import settings"` exige secret refs e falha se ausentes (mensagem clara).
- [ ] `mypy --strict src/ada/config/ src/ada/infrastructure/secrets/` = 0 erros.
- [ ] `pytest tests/unit/config/` passa com 100%.
- [ ] Resolver com ref válido retorna valor; com ref inválido raise com mensagem legível.
- [ ] Cache é efetivo: 2ª chamada ao mesmo ref dentro do TTL não chama GCP SM (verificado via mock).
- [ ] Secret logado em nenhum momento (grep de fixture — teste automatizado que captura logs e falha se valor de secret aparece).
- [ ] `ConfigurationError` tem mensagem acionável ("Defina SUPABASE_DB_URL_SECRET", não "missing field").

---

## 8. Plano de testes

### 8.1 Unit

- `test_settings_defaults`: instanciar com env mínima (dev) → todos defaults corretos.
- `test_settings_invalid_env_raises`: env inválida (ex: `ENVIRONMENT=foo`) → `ValidationError`.
- `test_resolve_literal_passthrough`: `resolver.resolve("plain-string")` retorna mesma string.
- `test_resolve_reference_calls_gcp` (mock): chama client mock do Secret Manager.
- `test_cache_hit_avoids_gcp_call`: 2 chamadas consecutivas ao mesmo ref → 1 call ao mock.
- `test_cache_expires_after_ttl`: ffwd tempo com `freezegun` → chama de novo.
- `test_no_secret_value_in_logs`: emit log, capturar, asserção `assert "sk-..." not in captured`.

### 8.2 Integration

- `test_real_gcp_resolver` (marker `@pytest.mark.gcp`, skip no CI padrão): contra secret real em `ada-dev` project.

### 8.3 Property-based

- N/A (configuração é determinística).

### 8.4 E2E

- Startup do Cloud Run Job em staging com secrets reais — parte de SPEC-OPS-02.

---

## 9. Notas de implementação

### 9.1 Arquivos a criar

- `src/ada/config/__init__.py` — exporta `settings`, `StrategyParams`, `RiskParams`, `FeatureFlags` protocol.
- `src/ada/config/settings.py`
- `src/ada/config/strategy_params.py`
- `src/ada/config/feature_flags.py` (Protocol only)
- `src/ada/infrastructure/secrets/__init__.py`
- `src/ada/infrastructure/secrets/gcp_secrets.py`
- `src/ada/infrastructure/secrets/resolver.py` — `SecretResolver` com cache
- `tests/unit/config/test_settings.py`
- `tests/unit/config/test_strategy_params.py`
- `tests/unit/infrastructure/test_secret_resolver.py`

### 9.2 Padrões a seguir

- **Pydantic v2** (field_validator, model_validator).
- **Singleton por side-effect**: `settings = Settings()` no bottom do módulo; import dispara init.
- **ADR-pattern para ENVIRONMENT-dependent defaults**: usar `model_validator(mode="after")` para ajustar defaults em função do env.
- **Nunca `print(secret)`** — helpers de debug imprimem campos sem secrets.
- **`__repr__` sem secrets**: override `Settings.__repr__` para mascarar campos `*_secret` e valores resolvidos.

### 9.3 Anti-padrões e pitfalls

- **Não expor `settings.dict()` sem filtro** — método `public_dict()` que oculta secrets.
- **Não cachear secrets indefinidamente** — TTL é obrigatório (rotação de key precisa propagar em <15min).
- **Não chamar GCP SM síncrono na hot path** — resolver é chamado no startup; hot path lê de cache.
- **Não hardcodar refs de secret em código** — todas vêm de env.

### 9.4 Dependências

Já declaradas em SPEC-FND-01: `pydantic`, `pydantic-settings`, `google-cloud-secret-manager`. Nenhuma nova.

---

## 10. Open questions

- **OQ-01**: Cache TTL default — 5min ou 15min? Proposta: 5min (propaga rotação rápido).
- **OQ-02**: Como lidar com workload identity / service account credentials no desenvolvimento local? Proposta: `gcloud auth application-default login` é pre-req documentado no README.
- **OQ-03**: Secrets versionados com `latest` ou pin de versão? Proposta: `latest` no MVP; rotação implica criar nova versão e invalidar cache. Pin explícito entra se ADR futuro pedir.
- **OQ-04**: Feature flags ficam em Redis (proposta atual, §14.2) ou em tabela Postgres? Redis é mais barato e TTL-nativo; Postgres tem auditoria mais robusta. Proposta: **Redis** (conforme master).

---

## 11. Changelog

| Versão | Data | Autor | Mudança |
|--------|------|-------|---------|
| 0.1.0-draft | 2026-04-22 | Bruno / Claude | Criação inicial da spec |
