# Dev Setup — Ada

Runbook para transformar uma máquina limpa em workstation pronto para rodar **SPEC-FND-01** pela primeira vez. Este documento existe porque os sub-specs assumem que tudo abaixo já está de pé — se algum item desta checklist falhar, codar contra a spec vai travar em lugar não óbvio.

---

## 1. Ferramentas locais

| Ferramenta | Versão mínima | Nota |
|------------|---------------|------|
| Python | 3.11 | 3.10 (o venv atual) **não serve**; SPEC requer 3.11+. Usar `pyenv` ou `asdf`. |
| Docker + Docker Compose | qualquer recente | Usado por `tests/integration` (Postgres + Redis em containers) |
| Git | 2.28+ | Para `git init -b main` |
| gcloud SDK | latest | `gcloud init` + `gcloud auth application-default login` |
| psql | 16 | Para smoke test Supabase |
| redis-cli | 7 | Para smoke test Upstash |
| (opcional) direnv | — | Auto-load de `.env` quando entra no diretório |

### Recriar venv em 3.11+

```bash
cd /mnt/c/ada_crypto
rm -rf venv
python3.11 -m venv venv
source venv/bin/activate
python --version  # deve imprimir Python 3.11.x
```

---

## 2. Contas e projetos externos

**Ordem importa**: GCP primeiro (hospedeiro de secrets), depois Supabase/Upstash/Bybit (valores dos secrets).

### 2.1 GCP

**Projeto**:
```bash
gcloud projects create ada-dev-bruno --name="Ada Dev"
gcloud config set project ada-dev-bruno
```

**APIs necessárias**:
```bash
gcloud services enable \
    secretmanager.googleapis.com \
    run.googleapis.com \
    cloudscheduler.googleapis.com \
    artifactregistry.googleapis.com \
    cloudbuild.googleapis.com
```

**Auth local** (usado pelo `SecretResolver` de SPEC-FND-03 em dev):
```bash
gcloud auth application-default login
```

### 2.2 GCP Secret Manager — criar secrets (placeholder por enquanto)

```bash
for s in bybit-api-key-dev bybit-api-secret-dev supabase-db-url-dev upstash-redis-url-dev sentry-dsn-dev; do
    echo "placeholder" | gcloud secrets create "$s" --data-file=- --replication-policy=automatic
done
```

Depois de criar Supabase/Upstash/Bybit abaixo, populamos as versões reais com `gcloud secrets versions add <name> --data-file=-`.

### 2.3 Supabase

1. https://supabase.com → New Project → nome `ada-dev`, região `sa-east-1` (São Paulo) se disponível, senão `us-east-1`.
2. Settings → Database → Connection String → copiar URI (`postgresql://postgres:...@...supabase.co:5432/postgres`).
3. Anotar `SUPABASE_URL` (https://xxx.supabase.co) para .env.
4. Atualizar secret:
   ```bash
   echo -n "<postgres URI completa>" | gcloud secrets versions add supabase-db-url-dev --data-file=-
   ```

### 2.4 Upstash Redis

1. https://upstash.com → Create Database → nome `ada-dev`, região próxima.
2. Copiar "Redis URL" (formato `rediss://default:<password>@xxx.upstash.io:6379`).
3. Atualizar secret:
   ```bash
   echo -n "<redis URL>" | gcloud secrets versions add upstash-redis-url-dev --data-file=-
   ```

### 2.5 Bybit Testnet

1. https://testnet.bybit.com → criar conta (email + 2FA).
2. Assets → Request funds → adicionar **10000 USDT testnet** (free).
3. API Management → Create New Key → **System-generated**.
4. **Permissions críticas** (alinhado com §10.1 da master):
   - Contract: sem permissões (não usamos perps)
   - Spot: **Trade** (ler + trade); ❌ NÃO habilitar Withdraw
   - Wallet: Read
5. **IP whitelist**: em dev, deixar "No IP restriction" (em staging/prod é mandatório — ver SPEC-OPS-01).
6. Copiar API Key e API Secret; atualizar secrets:
   ```bash
   echo -n "<API Key>" | gcloud secrets versions add bybit-api-key-dev --data-file=-
   echo -n "<API Secret>" | gcloud secrets versions add bybit-api-secret-dev --data-file=-
   ```

### 2.6 Sentry (opcional em dev)

1. https://sentry.io → Create Project → Python → nome `ada-trader`.
2. Copiar DSN.
3. `echo -n "<DSN>" | gcloud secrets versions add sentry-dsn-dev --data-file=-`
4. Se skipar: deixar `SENTRY_DSN_SECRET` vazio em `.env`; SPEC-FND-05 faz init no-op.

---

## 3. Arquivo `.env` local (após SPEC-FND-01 criar `.env.example`)

```bash
cp .env.example .env
```

Valores mínimos para dev (referências aos secrets no GCP; ainda não precisa dos valores literais):
```
ENVIRONMENT=dev
LOG_LEVEL=DEBUG
BYBIT_TESTNET=true

SUPABASE_URL=https://xxx.supabase.co
SUPABASE_DB_URL_SECRET=projects/ada-dev-bruno/secrets/supabase-db-url-dev/versions/latest
UPSTASH_REDIS_URL_SECRET=projects/ada-dev-bruno/secrets/upstash-redis-url-dev/versions/latest
BYBIT_API_KEY_SECRET=projects/ada-dev-bruno/secrets/bybit-api-key-dev/versions/latest
BYBIT_API_SECRET_SECRET=projects/ada-dev-bruno/secrets/bybit-api-secret-dev/versions/latest
SENTRY_DSN_SECRET=projects/ada-dev-bruno/secrets/sentry-dsn-dev/versions/latest
```

`.env` está em `.gitignore`; nunca commitar.

---

## 4. Smoke test (antes da 1ª iteração de código)

```bash
# 1. Python
python --version  # 3.11+

# 2. gcloud (SM access)
gcloud secrets versions access latest --secret=bybit-api-key-dev

# 3. Supabase
psql "$(gcloud secrets versions access latest --secret=supabase-db-url-dev)" -c "SELECT version();"

# 4. Upstash
redis-cli -u "$(gcloud secrets versions access latest --secret=upstash-redis-url-dev)" PING
# esperado: PONG

# 5. Bybit testnet (sem auth)
curl -s "https://api-testnet.bybit.com/v5/market/time" | jq

# 6. Bybit testnet (com auth) — só depois de SPEC-FND-01 ter pybit instalado
# python -c "from pybit.unified_trading import HTTP; ..."

# 7. Docker
docker run --rm hello-world
docker-compose --version
```

Se qualquer item falhar, resolver antes de abrir o primeiro PR.

---

## 5. Daily dev loop (depois de SPEC-FND-01 feito)

```bash
source venv/bin/activate

# Infra de integration tests local
docker-compose -f docker-compose.test.yml up -d

# Checks rápidos
ruff check .
mypy src/
pytest tests/unit

# Full check antes de commit
make check  # ruff + mypy + pytest tests/unit + cov report
```

---

## 6. Troubleshooting

| Sintoma | Causa provável | Fix |
|---------|----------------|-----|
| `mypy: types-redis missing` | deps dev não instaladas | `pip install -e ".[dev]"` |
| `google.api_core.exceptions.PermissionDenied` em SM | auth local expirada | `gcloud auth application-default login` |
| Supabase "too many connections" | PgBouncer transaction mode exige prepared_statements=False no SQLAlchemy (SPEC-FND-02 OQ-02) | usar `?statement_cache_size=0` no DSN ou habilitar opção no asyncpg |
| Bybit `retCode: 10003` | API key IP-restricted e IP mudou | checar Bybit API Management IP whitelist |
| Upstash `MOVED` | cluster mode inesperado | Upstash free tier é single node; verificar URL |
| Docker `permission denied` em WSL | user não está em `docker` group | `sudo usermod -aG docker $USER` + logout/login |

---

## 7. Separação de ambientes

Este documento cobre **dev**. Ambientes `staging` e `prod` seguem a mesma checklist com:
- Projects GCP distintos (`ada-staging-bruno`, `ada-prod-bruno`)
- Secrets com sufixo `-staging` / `-prod`
- Bybit mainnet (não testnet) em staging e prod
- IP whitelist **obrigatório** na Bybit (egress do Cloud Run via VPC connector ou NAT)
- Terraform provisiona tudo isso (SPEC-OPS-01, Onda B)

---

## 8. Pré-reqs para Phase 2 (paper trading)

Após SPEC-FND-01..05 + bounded contexts implementados:
- Projeto GCP `ada-staging-bruno` criado (mesma checklist que dev)
- Cloud Run Job deployado (SPEC-OPS-01)
- Cloud Scheduler job criado (15/15min)
- Grafana Cloud ou dashboard Supabase configurado (SPEC-LIV-02)

---

## Changelog

| Data | Autor | Mudança |
|------|-------|---------|
| 2026-04-22 | Bruno / Claude | Criação inicial |
