# SPEC-ORC-02: Blockchain Anchoring

**ID**: SPEC-ORC-02
**Status**: Draft
**Versão**: 0.1.0-draft
**Autor**: Bruno Bracaioli / B2 Tech
**Data**: 2026-04-22
**Master refs**: SPEC-ada-v1.3 §4.5.3 inteiro, DEC-003 (§0.2.4), ADR 15, §5.1 (`anchor_proofs`)
**Depends on**: SPEC-CTX-05 (precisa de `daily_stats` materializado), SPEC-FND-02 (tabela `anchor_proofs`), SPEC-FND-03 (config `anchor_method`)
**Blocks**: SPEC-LIV-02 (live deployment precisa de anchoring funcionando para auditabilidade)

---

## 1. Propósito

Implementa a **auditabilidade imutável** declarada em DEC-003 e §4.5.3. Diariamente, após `daily_stats` ser computado (SPEC-CTX-05 job de 00:05 UTC), gera snapshot JSON canonicalizado, computa SHA-256, ancora em blockchain pública (default: **OpenTimestamps**), e persiste prova em `anchor_proofs`.

O valor da feature é **futuro**: para due diligence de compradores B2B, auditoria externa, e prova de que métricas publicadas não foram manipuladas retroativamente. Custo: **zero** com OpenTimestamps (free, Bitcoin-anchored via OTS servers). Overhead operacional: <1min/dia + upgrade job assíncrono.

Outcome: para qualquer `date X`, `await BlockchainAnchor.verify_anchor(X)` recomputa hash do snapshot e verifica contra prova armazenada; se divergir, linha de auditoria quebrada detectada.

---

## 2. Escopo

### 2.1 Dentro do escopo

- Serialização canonicalizada do snapshot diário (keys ordenadas, Decimal → string, UTC ISO, etc.).
- Encadeamento: `previous_hash` referencia hash do dia anterior (estilo blockchain).
- Cálculo SHA-256 hex (64 chars).
- Integração com `opentimestamps-client` (Python package).
- Job agendado 00:10 UTC (5min após daily_stats).
- Upgrade de prova OTS: processo separado que roda 2x/dia (06:00 e 18:00 UTC) verificando prova pendente.
- Persistência em `anchor_proofs` (§5.1 master).
- Comando CLI: `ada verify-anchor --date=YYYY-MM-DD` — recomputa hash + verifica prova.
- Backfill: `ada backfill-anchors --start=YYYY-MM-DD --end=YYYY-MM-DD` para populações históricas (por exemplo, ao ativar esta feature pela 1ª vez).

### 2.2 Fora do escopo

- Opções alternativas de anchoring (Polygon, Base, EAS) além de OpenTimestamps — infrastructure declarada (`anchor_method` config), mas apenas OTS implementada no MVP.
- UI de verificação pública — cliente externo pode verificar via OTS tools (`ots verify`).
- Anchoring de eventos individuais (trade por trade) — apenas snapshot diário.
- Smart contracts / EAS attestations com schema — considerados em fase 5 se B2B pedir.

---

## 3. Contratos e interfaces

### 3.1 Entidades

```python
# src/ada/domain/reporting/anchoring.py
from datetime import date as Date
from pydantic import BaseModel

class DailySnapshot(BaseModel):
    """Estrutura canonicalizada ancorada. Tudo em strings para determinismo."""
    date: str  # YYYY-MM-DD
    service: str  # "ada-trader"
    version: str
    environment: str  # prod | staging
    previous_hash: str | None  # hash do dia anterior; null no dia 1
    stats: dict  # dump de DailyStats (keys ordenadas)
    open_positions: list[dict]  # estado fim do dia
    trade_ids_ordered: list[str]  # UUIDs de trades do dia, em ordem cronológica
    generated_at: str  # ISO 8601 UTC

class AnchorProof(BaseModel):
    id: UUID
    snapshot_date: Date
    snapshot_hash: str        # hex SHA-256
    snapshot_json: dict       # JSON canonical completo
    previous_hash: str | None
    anchor_method: str        # 'opentimestamps' | 'polygon' | 'base' | 'eas'
    anchor_tx_id: str | None  # OTS proof file reference ou tx hash
    anchor_url: str | None    # URL pública de verificação
    anchored_at: datetime
    verified_at: datetime | None
    status: str               # 'pending' | 'anchored' | 'verified' | 'failed'
    created_at: datetime
```

### 3.2 Interface

```python
class BlockchainAnchor(Protocol):
    async def create_snapshot(self, target_date: Date) -> DailySnapshot: ...
    async def compute_hash(self, snapshot: DailySnapshot) -> str: ...
    async def anchor(self, snapshot: DailySnapshot) -> AnchorProof: ...
    async def upgrade_pending(self) -> int:
        """Roda upgrade em todas AnchorProof com status='pending'. Retorna # upgraded."""
    async def verify(self, target_date: Date) -> VerifyResult: ...

class VerifyResult(BaseModel):
    date: Date
    snapshot_hash_recomputed: str
    snapshot_hash_stored: str
    hashes_match: bool
    ots_proof_valid: bool | None  # None se status='pending'
    is_complete_audit: bool  # hashes_match AND ots_proof_valid
```

### 3.3 Canonicalização

Regras determinísticas (divergir = hash diferente = prova inválida):

1. **JSON dump** com `sort_keys=True`, `separators=(",", ":")` (sem espaços extras).
2. **Decimal → string** via `str(Decimal)` (preserva precisão sem notação científica).
3. **datetime → ISO 8601 UTC** com Z suffix: `2026-04-22T00:05:00Z`.
4. **date → YYYY-MM-DD**.
5. **UUID → string** lowercase com hyphens.
6. **list de strings**: sempre ordenada (trade_ids_ordered por `entry_time`).
7. **Encoding**: UTF-8, sem BOM.

Hash:
```python
import hashlib, json
canonical = json.dumps(snapshot.model_dump(), sort_keys=True, separators=(",", ":"))
h = hashlib.sha256(canonical.encode("utf-8")).hexdigest()
```

### 3.4 OpenTimestamps integration

```python
# Via CLI: subprocess chamando `ots stamp <file>` e `ots verify <file.ots>`
# Ou lib: from opentimestamps.client import Client (se disponível)
```

Fluxo:
1. Criar arquivo temp `snapshot_YYYY-MM-DD.json` com canonical JSON.
2. `ots stamp snapshot_YYYY-MM-DD.json` → gera `snapshot_YYYY-MM-DD.json.ots`.
3. Persiste `snapshot_YYYY-MM-DD.json.ots` em Supabase Storage (ou gcs bucket) com path `anchors/YYYY-MM-DD.ots`.
4. Armazena referência em `anchor_proofs.anchor_tx_id`.
5. Status inicial: `pending` (Bitcoin não confirmou ainda; leva ~6h).
6. Upgrade job: após 6-24h, `ots upgrade snapshot.json.ots` atualiza prova com Bitcoin block reference; status → `anchored`.
7. Verify: `ots verify snapshot.json.ots snapshot.json` → valida contra Bitcoin block; status → `verified`.

---

## 4. Comportamento

### 4.1 Invariantes

- [ ] Dois runs de `compute_hash(snapshot)` no mesmo objeto retornam mesmo hash (determinismo).
- [ ] Alteração de qualquer campo em `stats`, `open_positions`, ou `trade_ids_ordered` muda o hash.
- [ ] `previous_hash` do dia N+1 = `snapshot_hash` do dia N (encadeamento). Se dia anterior não existe, `null`.
- [ ] Anchoring é idempotente por `(snapshot_date)` — UNIQUE constraint no DB previne duplicata.
- [ ] Status transitions: `pending → anchored → verified` (monotônico; nunca retrocede).
- [ ] Custo OTS: zero em infra (sem gas, sem API key). Tempo de CPU e disco desprezíveis.

### 4.2 Fluxo anchoring diário

```
async def anchor(target_date):
    # 1. Snapshot
    snapshot = await create_snapshot(target_date)
    h = await compute_hash(snapshot)

    # 2. Check duplicata
    existing = await anchor_proof_repo.find_by_date(target_date)
    if existing:
        logger.info("anchor_already_exists", date=target_date)
        return existing

    # 3. Link ao dia anterior
    previous = await anchor_proof_repo.find_by_date(target_date - timedelta(days=1))
    if previous:
        snapshot.previous_hash = previous.snapshot_hash
        # re-hash (previous_hash é parte do hash)
        h = await compute_hash(snapshot)

    # 4. OTS stamp
    try:
        ots_path = await ots_client.stamp(snapshot_json=snapshot, filename_suffix=str(target_date))
        # ots_path = "anchors/2026-04-22.ots" armazenado em storage
        status = "pending"
    except OTSError as e:
        status = "failed"
        logger.error("ots_stamp_failed", error=str(e))

    # 5. Persist
    proof = AnchorProof(
        id=uuid4(),
        snapshot_date=target_date,
        snapshot_hash=h,
        snapshot_json=snapshot.model_dump(),
        previous_hash=snapshot.previous_hash,
        anchor_method="opentimestamps",
        anchor_tx_id=ots_path,
        anchor_url=None,  # OTS não tem URL, proof local
        anchored_at=now_utc(),
        status=status,
    )
    await anchor_proof_repo.save(proof)
    return proof
```

### 4.3 Fluxo upgrade

```
async def upgrade_pending():
    pending = await anchor_proof_repo.find_all_pending()
    upgraded = 0
    for proof in pending:
        try:
            result = await ots_client.upgrade(proof.anchor_tx_id)
            if result.confirmed:
                proof.status = "anchored"
                proof.anchor_url = result.block_url  # ex: mempool.space/block/XXX
                await anchor_proof_repo.save(proof)
                upgraded += 1
        except OTSError:
            pass  # tenta de novo no próximo run
    return upgraded
```

### 4.4 Fluxo verify

```
async def verify(target_date):
    proof = await anchor_proof_repo.find_by_date(target_date)
    if not proof: raise NoAnchorForDate(target_date)

    # Recomputa snapshot do DB state atual
    current_snapshot = await create_snapshot(target_date)
    current_hash = await compute_hash(current_snapshot)

    hashes_match = current_hash == proof.snapshot_hash

    if proof.status in ("anchored", "verified"):
        ots_valid = await ots_client.verify(proof.anchor_tx_id, proof.snapshot_json)
    else:
        ots_valid = None

    return VerifyResult(
        date=target_date,
        snapshot_hash_recomputed=current_hash,
        snapshot_hash_stored=proof.snapshot_hash,
        hashes_match=hashes_match,
        ots_proof_valid=ots_valid,
        is_complete_audit=hashes_match and ots_valid is True,
    )
```

### 4.5 Detecção de manipulação

Se `verify()` retorna `hashes_match=False`:
- Alguém alterou `daily_stats`, `positions`, ou `orders` do dia target.
- Prova OTS ainda valida (hash armazenado não mudou), mas recomputação diverge.
- **Alerta CRITICAL** + log estruturado com diff.

Se `ots_proof_valid=False` mas `hashes_match=True`:
- Arquivo .ots corrompido; re-stamp possível (mas perde timestamp original).

---

## 5. Dados

### 5.1 Tabela `anchor_proofs` (§5.1 master — já criada)

Adição nesta spec: coluna `status` e coluna `verified_at` (ambas já estão em §5.1; sem migration nova).

### 5.2 Storage de .ots files

- Supabase Storage bucket `ada-anchors/` com path `YYYY-MM-DD.ots` + `YYYY-MM-DD.json` (par snapshot+proof).
- Retenção: permanente (custo desprezível).
- Acesso: backend only (policies Supabase).

### 5.3 Fixtures

- `tests/fixtures/anchoring/daily_snapshot_sample.json` — snapshot conhecido com hash pré-calculado (teste de determinismo).
- `tests/fixtures/anchoring/tampered_snapshot.json` — versão alterada; hash diferente.

---

## 6. Edge cases e modos de falha

| Cenário | Comportamento esperado | Observabilidade |
|---------|------------------------|-----------------|
| Dia 1 (sem previous_hash) | `previous_hash = null` no snapshot; hash computado normalmente | log INFO |
| Gap no anchoring (dia N sem prova, N+1 tem) | N+1 aponta para N-1 como previous_hash; gap documentado no changelog | alerta WARN |
| OTS server offline | Status `failed`; retry no próximo job (06:00/18:00) | métrica `ots_stamp_failures_total` |
| `ots upgrade` falha por 24h | Continua pending; retry infinito até sucesso. Se >7 dias pending, alerta CRITICAL | Sentry |
| Bitcoin confirmação > 24h (raro mas possível) | Job respeita; status permanece pending | — |
| Verify em data sem prova | Raise `NoAnchorForDate`; CLI retorna exit code 2 | — |
| DB state alterado retroativamente | verify detecta; alerta CRITICAL | Sentry |
| Relógio local errado | OTS usa timestamps Bitcoin — imune | — |
| Upload para Supabase Storage falha | Retry 3x; se falhar, status=failed; alerta | Sentry |

---

## 7. Critérios de aceitação

- [ ] `pytest tests/unit/anchoring/` passa 100%.
- [ ] `pytest tests/integration/test_anchoring_end_to_end.py` passa (com OTS stamping real em dev):
  - Anchor dia X → AnchorProof persistido com status=pending
  - Mock `ots upgrade` → status=anchored
  - Verify dia X → is_complete_audit=True
- [ ] Determinismo: mesma snapshot_date com mesmo state DB → mesmo hash em 10 runs consecutivos (teste property-based).
- [ ] Alteração de 1 campo em `daily_stats` → hash diverge em verify.
- [ ] Encadeamento: dia 2 tem `previous_hash == dia 1.snapshot_hash`.
- [ ] `mypy --strict src/ada/domain/reporting/anchoring.py` = 0 erros.
- [ ] CLI `ada verify-anchor --date=2026-04-22` executa, output JSON com VerifyResult.
- [ ] CLI `ada backfill-anchors --start=2026-04-01 --end=2026-04-15` ancora 15 dias em sucessão (respeitando chain).
- [ ] Custo operacional medido em 0 USD/mês no primeiro mês de operação.

---

## 8. Plano de testes

### 8.1 Unit

- `test_canonical_serialization_deterministic` (10 runs, mesmo hash)
- `test_decimal_serialization_preserves_precision`
- `test_datetime_serialization_utc_iso_with_z`
- `test_hash_changes_on_field_alteration` (parametrized por campo)
- `test_chain_previous_hash_correct_linking`
- `test_first_day_previous_hash_null`
- `test_anchor_idempotent_same_date`
- `test_verify_tampered_detects_mismatch`
- `test_verify_clean_passes`
- `test_upgrade_pending_flow` (mock OTS)

### 8.2 Integration

- `test_anchor_daily_job_docker_compose` (Postgres + fixture daily_stats + real OTS stamp)
- `test_ots_stamp_real_network` (marker `@pytest.mark.network`, skip default)

### 8.3 Property-based

- `@given(random_snapshots)`: hash sempre 64 chars hex.
- `@given(random_snapshots, random_mutation)`: verify detecta qualquer mutação.

### 8.4 E2E

- Validar em dev com dia real: rodar daily stats + anchor + upgrade + verify com Bitcoin real (1 dia de espera).

---

## 9. Notas de implementação

### 9.1 Arquivos a criar

- `src/ada/domain/reporting/anchoring.py`
- `src/ada/domain/reporting/snapshot.py` (construção de `DailySnapshot`)
- `src/ada/infrastructure/anchoring/__init__.py`
- `src/ada/infrastructure/anchoring/ots_client.py` (subprocess wrapper ou lib)
- `src/ada/infrastructure/anchoring/storage.py` (upload para Supabase Storage)
- `src/ada/infrastructure/persistence/repositories/anchor_proofs.py`
- Tests e fixtures

### 9.2 Padrões a seguir

- **Canonicalização explícita e documentada** — qualquer desvio futuro é breaking.
- **Idempotência por UNIQUE(snapshot_date)** em DB.
- **Log de todas as transições** com campos estruturados.
- **CLI `verify-anchor` retorna exit code 0 se OK, 2 se tampering, 3 se prova não existe** — permite scripting em auditoria.

### 9.3 Anti-padrões e pitfalls

- **Não usar `json.dumps` default** (não é determinístico cross-version).
- **Não incluir `fetched_at`** em snapshot — esse campo muda a cada refetch e não é audit-relevante.
- **Não incluir `computed_at`** de DailyStats — idem.
- **Não cachear snapshot antes de hash** — recomputar sempre em verify.
- **Não confiar só em OTS upgrade timing** — Bitcoin pode demorar; retry com backoff exponencial.
- **Não deletar .ots files** — são a prova; storage permanente.

### 9.4 Dependências

Declarada em SPEC-FND-01 (`anchoring` extra): `opentimestamps-client>=0.7`. Storage: lib Supabase SDK (adicionar se ainda não presente).

---

## 10. Open questions

- **OQ-01**: Implementação OTS — CLI via subprocess ou lib Python direta? Proposta: **subprocess** inicialmente (CLI maduro; lib pode ter edge cases), migrar se necessário.
- **OQ-02**: Storage dos .ots files — Supabase Storage, GCS bucket, ou apenas em DB (base64 em JSONB)? Proposta: **Supabase Storage** (arquivo é pequeno; bucket é barato; fácil backup).
- **OQ-03**: Backfill de dias passados (pre-feature) tem valor? Proposta: **sim** (cria chain histórica), mas não essencial; fazer opcional via CLI.
- **OQ-04**: Incluir `previous_hash` no próprio snapshot_json ou só em anchor_proofs? Proposta: **dentro do snapshot** (parte do hash, portanto garante encadeamento criptográfico).
- **OQ-05**: Upgrade job roda 2x/dia ou contínuo? Proposta: **2x/dia** (06:00 e 18:00 UTC; Bitcoin confirma em ~6h mediano).

---

## 11. Changelog

| Versão | Data | Autor | Mudança |
|--------|------|-------|---------|
| 0.1.0-draft | 2026-04-22 | Bruno / Claude | Criação inicial da spec |
