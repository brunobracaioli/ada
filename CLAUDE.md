# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository state (2026-04-22)

Greenfield. The repo currently contains **only**:
- `SPEC-ada-v1.3.md` — authoritative 1483-line strategic spec (Portuguese)
- `specs/` — **13 implementation sub-specs** covering foundation, bounded contexts, orchestration and testing (Onda A). See `specs/README.md` for the navigable index.
- `venv/` — an empty Python **3.10** virtualenv (the spec requires 3.11+, so this venv must be recreated before starting SPEC-FND-01)

No source code, no `pyproject.toml`, no tests, no infra, no `.git`. Do not invent build/lint/test commands — none exist yet. When asked to scaffold, follow **SPEC-FND-01** (which encodes §3.3 of the master) exactly; do not invent new paths.

First-run checklist before any implementation:
1. `git init` (the repo is not initialized).
2. Recreate venv with Python 3.11+: `python3.11 -m venv venv && source venv/bin/activate`.
3. Execute SPEC-FND-01 (`specs/00-foundation/01-repo-bootstrap.md`) — scaffolds the full `src/ada/...` + `infra/` + `tests/` tree.

## Source-of-truth hierarchy

From highest to lowest precedence when they conflict:

1. **Code that is merged to `main`** — the actual running system.
2. **Sub-spec in `specs/`** — operational contract for each slice.
3. **`SPEC-ada-v1.3.md`** (master) — strategic source of truth. Sub-specs reference it; never duplicate.
4. **Global CLAUDE.md** (`~/.claude/CLAUDE.md`) — cross-project principles.

**Spec-Driven Development** (§0.3 of master): no production code without corresponding sub-spec. Before implementing any feature, open the relevant sub-spec in `specs/` and code against it. If the feature has no sub-spec, **create one first** — do not code blind.

If behavior must change: update master SPEC → update affected sub-specs → implement. The reverse (code then update docs) is forbidden.

**Language**: master + sub-specs in **Portuguese**; code, identifiers, comments in **English** (global rule).

## Product in one paragraph

**Ada** (`ada-trader` on PyPI, `b2tech/ada` on GitHub) is an autonomous crypto trading agent that runs a **mean-reversion z-score strategy on 15-minute spot candles** for BTC/USDT, ETH/USDT, SOL/USDT on Bybit. It is long-only, serverless (Cloud Run Job triggered every 15 min by Cloud Scheduler), and validated through a strict gate sequence: backtest → paper trading → live with small own capital. No leverage, no perps, no shorts, no third-party capital before the Phase 3 gate.

## Bounded contexts (DDD — §2)

These are hard boundaries. Code in one context **must not** import internals of another; they communicate through entities and protocols defined in their own `entities.py` / interface modules.

- **Market Data** — fetch/persist candles from Bybit. Knows nothing about strategy or execution.
- **Signal** — consumes candles, computes indicators (price z-score, volume z-score, RVOL, VWAP), emits composite `Signal`. Never places orders.
- **Risk** — validates `Signal` against position sizing, exposure limits, daily loss circuit breaker. Can veto. Every veto persisted to `risk_decisions`.
- **Execution** — translates approved signals into exchange orders via `Broker` protocol. Two impls: `BybitBroker` (real) and `PaperBroker` (simulated). Never computes signal or risk.
- **Reporting** — aggregates, computes metrics (Sharpe, DD, profit factor), produces `daily_stats`, and anchors daily SHA-256 snapshot to a public blockchain (OpenTimestamps by default).

## Non-negotiable strategy invariants (§4.2, §4.3)

Drift on any of these is a breaking change to the thesis being tested. Do not "simplify" them without explicit user approval:

- **Composite signal**: `ENTER_LONG` requires `price_zscore <= -entry_threshold` AND `volume_shock == True` AND `quote_volume >= min_quote_volume_abs`. Price-only entry is **forbidden** (v1.1 behavior, explicitly superseded).
- **Log-transform on volume before z-score** (crypto volume is log-normal; plain z-score produces miscalibrated thresholds — ADR 11).
- **Time stop**: `max_hold_candles = 12` (3h). Positions that neither revert nor hit stop must be force-exited.
- **Regime filter**: `rvol >= 5.0` → emit `HOLD` + operational alert. Never enter during extraordinary-event regimes.
- **Hard risk limits**: ≤1 position per symbol, ≤3 total, ≤60 USDT allocated, daily-loss circuit breaker at −5 USDT (resets at UTC midnight), min balance 100 USDT.
- **Long-only spot**. Short / perps / margin are explicitly out of scope for the MVP.

## Trading cycle idempotency (§7)

The cycle is invoked by Cloud Scheduler every 15 min. Every entrypoint must:
1. Acquire Redis lock `lock:trading_cycle` with `SET … NX EX 120`. On failure: log WARN and `exit 0`.
2. Check circuit breaker. If tripped: exit.
3. Per symbol: fetch N+1 candles, **discard the last (in-formation)** candle, persist the rest, generate signal, validate risk, execute, update position.
4. Release lock in `finally`.

Signal generation is deterministic; re-running the cycle on the same closed candle must produce the same signal. The risk manager is the authoritative guard against duplicate orders (via "≤1 open position per symbol").

Orders sent to Bybit must carry a `client_order_id` (UUID) for idempotency across retries.

## Ports and adapters

- `Broker` is a `Protocol` in `domain/execution/broker.py`. Concrete impls live in the same package (`bybit_broker.py`, `paper_broker.py`). Swap between them via config, never via conditionals inside business logic.
- Persistence (`infrastructure/persistence/`), cache (`infrastructure/cache/`), secrets (`infrastructure/secrets/`), and observability are infrastructure concerns — domain code depends on interfaces, not on Supabase/Redis/GCP clients directly.

## Phase gates — never skip

Numbers below are hard gates; proceeding without them is a spec violation.

| Phase | Gate (all must hold) |
|---|---|
| Backtest → Paper | Sharpe > 1.2 walk-forward OOS, max DD < 15%, profit factor > 1.4, ≥100 OOS trades, win rate ∈ [60%, 72%]. **Composite (v1.2) must beat price-only baseline with bootstrap 95% CI excluding zero** (§8.3). |
| Paper → Live | ≥100 trades in ≥14 days, win rate within 1σ of backtest, zero bugs, zero Redis/Postgres state divergence, manual review of 10 random trades. |
| Live (small) → Scale/Strategic conversations | ≥6 months live, ≥200 trades, live Sharpe > 1.0, DD within spec, no critical infra failures (§0.2.5). |

No sociedade / captação / B2B conversations before the Phase 3 gate (DEC-002, DEC-004). Operation is solo-Bruno, own capital only, until then.

## Auditability (DEC-003, §4.5.3)

Every trading day produces a SHA-256 hash of a canonical JSON snapshot (equity, trade IDs, open positions, previous-day hash — chained). The hash is anchored to a public blockchain (**OpenTimestamps** by default; Polygon/Base/EAS are alternatives). Proof is persisted in `anchor_proofs`. This must not be removed, token-ified, or replaced with a project-specific chain (DEC-001: token-neutral).

## Security essentials (§10)

- Bybit API keys: **spot trading only, withdrawals disabled**, IP-whitelisted to the Cloud Run egress.
- All secrets via **GCP Secret Manager** — never in `.env` committed, never hardcoded.
- Three envs: `dev` (Bybit testnet), `staging` (mainnet low limits), `prod` (mainnet).
- Keys rotated every 90 days.

## Planned stack (§3.2) — use these, not alternatives

Python 3.11+ · `pybit` 5.x · `pandas` 2.x + `numpy` · `vectorbt` 0.26+ · `pydantic` 2.x · `loguru` · `pytest` + `pytest-asyncio` + `hypothesis` · `ruff` + `mypy --strict` · Supabase Postgres · Upstash Redis · GCP Secret Manager · Cloud Run Jobs · Terraform · Cloud Build · Alembic (migrations) · Sentry.

Deviating from this list requires a new ADR entry in §16 of the spec.

## Planned commands (do not run until scaffolded)

Once SPEC-FND-01 is executed, these are the expected commands (spec §12, §13.2):

```bash
ruff check .
mypy src/
pytest tests/unit
pytest tests/integration
pytest tests/property
pytest tests/unit/path/to/test_file.py::test_name  # single test
alembic upgrade head
```

Until `pyproject.toml` exists, none of the above will work — flag that to the user instead of running them.

## Operational docs

**Read first on every new session**: `STATUS.md` at repo root — snapshot of where the last session stopped, decisions registered, pending external prereqs, and the next concrete step. If its "Última atualização" is >7 days old, cross-check against `git log --oneline`.

Before touching any sub-spec:
- **`docs/DEV_SETUP.md`** — external prereqs checklist (GCP, Supabase, Upstash, Bybit testnet). If any smoke test fails, fix before coding.
- **`specs/IMPLEMENTATION_ORDER.md`** — granular playbook: which sub-spec first, ordered file list within each, validation commands, commit conventions.
- **`specs/adrs/`** — technical ADRs born during implementation (numbered 0100+). Strategic ADRs (1-17) stay in §16 of the master.

**At the end of every significant session**: update `STATUS.md` — new commit SHAs, next step adjusted, new ADRs registered, OQs closed/opened. This is how Claude-tomorrow picks up without archaeology.

## Sub-spec roster (Onda A — entregues)

Under `specs/`:

**Foundation** (Phase 0 — bootstrap and infra primitives):
- SPEC-FND-01 Repo Bootstrap · SPEC-FND-02 Persistence Schema · SPEC-FND-03 Config & Secrets · SPEC-FND-04 Redis State · SPEC-FND-05 Observability Baseline

**Bounded Contexts** (DDD slices, built in parallel after foundation):
- SPEC-CTX-01 Market Data · SPEC-CTX-02 Signal · SPEC-CTX-03 Risk · SPEC-CTX-04 Execution (PaperBroker) · SPEC-CTX-05 Reporting

**Orchestration**:
- SPEC-ORC-01 Trading Cycle · SPEC-ORC-02 Blockchain Anchoring

**Testing strategy**:
- SPEC-TST-01 Test Strategy

**Onda B (not yet written)** — Phase 1 backtest (SPEC-BCK-*), Phase 2 paper runner (SPEC-PAP-01), Phase 3 live (SPEC-LIV-*), and ops (SPEC-OPS-*). Will be produced when Phase 0 is implemented.

Recommended implementation order: SPEC-FND-01 first (hard block); then foundation in parallel (FND-02..05 + TST-01); then bounded contexts in parallel (CTX-01..05); then orchestration sequentially (ORC-01 → ORC-02). See `specs/README.md` dependency graph.

## Working against a sub-spec

1. Open the sub-spec. Read the whole thing — especially §3 (contracts), §4 (behavior), §7 (acceptance criteria).
2. If something is ambiguous, update the sub-spec before writing code. Bump version to `0.2.0-draft`, document in §11 changelog.
3. Implement. PR title should reference the sub-spec ID: `feat(signal): SPEC-CTX-02 indicators + composite rules`.
4. All §7 acceptance criteria must pass before merge.
5. On merge: bump the sub-spec version from `0.x-draft` to `1.0.0` and flip status to `Done` in both the sub-spec header and `specs/README.md`.

If during implementation you discover an open question not listed in §10, add it there before resolving — don't silently decide.
