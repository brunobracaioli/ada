# SPEC-<FAMILIA>-<NN>: <Título descritivo>

**ID**: SPEC-<FAMILIA>-<NN>
**Status**: Draft | Ready | Implementing | Done | Superseded
**Versão**: 0.1.0-draft
**Autor**: Bruno Bracaioli / B2 Tech
**Data**: YYYY-MM-DD
**Master refs**: SPEC-ada-v1.3 §X.Y, §Z.W
**Depends on**: [lista de outros SPEC-IDs, ou "nenhum"]
**Blocks**: [lista de SPEC-IDs que dependem deste]

---

## 1. Propósito

Um parágrafo explicando: qual problema este slice resolve, por que existe como sub-spec isolado, e qual o outcome quando implementado. Ligue a **uma** intenção da SPEC master.

---

## 2. Escopo

### 2.1 Dentro do escopo

- Bullets do que este spec cobre.
- Comportamentos, componentes, arquivos que nascem desta spec.

### 2.2 Fora do escopo

- Bullets do que explicitamente **não** é tratado aqui.
- Para cada item fora de escopo, aponte quem trata (outro SPEC-ID ou "futuro").

---

## 3. Contratos e interfaces

Tudo que é interface entre este slice e o resto do mundo: Pydantic models, Protocols, assinaturas de funções públicas, SQL DDL, chaves Redis, envs consumidas/produzidas, formatos de mensagem.

### 3.1 Python / domain

```python
# exemplo
from pydantic import BaseModel

class Entity(BaseModel):
    field: str
```

### 3.2 Persistência

```sql
-- DDL quando aplicável
CREATE TABLE ...
```

### 3.3 Cache / Redis

| Key | Tipo | TTL | Escritor | Leitor | Propósito |
|-----|------|-----|----------|--------|-----------|
| `example:key` | String | 300s | this spec | consumer | breve |

### 3.4 Env vars

| Nome | Obrigatório | Default | Descrição |
|------|-------------|---------|-----------|

### 3.5 Interfaces externas

Bybit endpoints, APIs de terceiros, SDKs — com versões e especificidades.

---

## 4. Comportamento

Regras, invariantes, fluxo. Pseudocódigo é aceito e recomendado.

### 4.1 Invariantes

- [ ] Lista de invariantes que nunca podem ser violadas pelo código.

### 4.2 Fluxo principal

Descreva o "happy path" em pseudocódigo ou diagrama de sequência.

### 4.3 Regras derivadas

Cada regra não-óbvia tem **Razão:** linhada à master ou a um ADR.

---

## 5. Dados

### 5.1 Entidades

Pydantic / dataclass definidos por esta spec (repetir da §3 se didático).

### 5.2 Migrations / Schema

Referenciar `alembic/versions/NNNN_description.py` quando criar ou alterar schema.

### 5.3 Fixtures de teste

Arquivos em `tests/fixtures/` que esta spec introduz ou consome.

---

## 6. Edge cases e modos de falha

Lista de cenários anômalos e comportamento esperado:

| Cenário | Comportamento esperado | Observabilidade |
|---------|------------------------|-----------------|
| Exchange indisponível | Retry 3x com backoff, depois abort + log ERROR | Métrica `fetcher_failures_total` |

Princípio: **fail-fast** para bugs de programação, **retry com backoff** para falhas transientes de infra, **abort graceful** quando recuperação é impossível.

---

## 7. Critérios de aceitação

Lista numerada de asserções **mecânicas** (comando + resultado). Sem linguagem subjetiva.

- [ ] `pytest tests/unit/<path>/` passa com 100% dos testes
- [ ] `mypy --strict src/ada/<path>/` retorna 0 erros
- [ ] `ruff check src/ada/<path>/` retorna 0 violations
- [ ] `python -m ada.cli <comando>` imprime output esperado
- [ ] Cobertura ≥80% em `src/ada/<path>/` via `pytest --cov`

---

## 8. Plano de testes

### 8.1 Unit

Lista de cenários com descrição concisa, sem código.

- `test_<comportamento>`: dado X, espera Y.

### 8.2 Integration

Testes que atravessam múltiplos componentes ou infraestrutura real.

### 8.3 Property-based (hypothesis)

Invariantes e propriedades estatísticas a testar.

### 8.4 E2E (staging)

Testes contra ambientes reais (Bybit testnet, etc.), tipicamente marcados `@pytest.mark.e2e`.

---

## 9. Notas de implementação

### 9.1 Arquivos a criar

Lista explícita:
- `src/ada/<path>/file.py` — responsabilidade
- `tests/unit/<path>/test_file.py` — testes correspondentes

### 9.2 Padrões a seguir

Apontadores para idiomas do projeto (ex: "usar Decimal em todo lugar que representa preço/volume", "loguru binding de context via `logger.bind(...)`").

### 9.3 Anti-padrões e pitfalls conhecidos

Armadilhas específicas desta spec que já foram identificadas.

### 9.4 Dependências de biblioteca

Novas dependências que esta spec introduz (com versão). Já devem estar em `pyproject.toml` ou vão ser adicionadas.

---

## 10. Open questions

Decisões a serem tomadas durante implementação. Cada item resolve como:
- (a) atualização desta spec,
- (b) ADR novo em `specs/adrs/`,
- (c) cancelamento da questão ("vira não-issue").

Formato:
- **OQ-01**: [descrição da decisão pendente] — proposta tentativa + aberto.

---

## 11. Changelog

| Versão | Data | Autor | Mudança |
|--------|------|-------|---------|
| 0.1.0-draft | YYYY-MM-DD | Bruno | Criação inicial da spec |
