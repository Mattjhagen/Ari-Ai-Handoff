# Handoff 6 — Ari AI — Freebuff Session Handoff

**Session date/time:** 2026-12-21 12:49 CST
**Prepared for:** ChatGPT
**Session type:** Read-only P0-C usage ledger architecture investigation. No implementation was authorized or performed.

---

## 1. Repository State Verification (Ari-iOS)

- Path: `/Users/matt/Developer/Ari-iOS`
- Branch: `feature/ios-on-device-ai`
- HEAD: `acab4777b5d9394a40d6f8953dc99d78e05cd96a`
- Final state matches Handoff 5: the same 12 modified files and 6 untracked files (10 pre-existing user files, plus `backend/config.mjs`, `backend/server.mjs`, `backend/tests/recording-authorization.test.mjs`, `.DS_Store`, `CURRENT-FIELD-BETA-STATUS.md`).
- No Ari-iOS file was edited in this session. No commit, branch, fetch, push, or history change in Ari-iOS.
- No `.env` file, secret, token, or credential was read or printed.

---

## 2. R510 Ledger Discovery (VERIFIED)

Read-only SSH access to `r510` worked. Findings:

- Repo: `/home/matt/MMG-Field` (the R510 Ari Core/backend working copy)
  - Branch: `development/field-beta-gps-wip-2026-11-30`
  - HEAD: `aea07f19b6cfb51a14529fe8558288ed51e3c5f7`
  - The ledger files below are **committed and clean** in `git status`. Earlier docs calling them untracked are outdated.
- **An existing ledger exists**:
  - `backend/usage/ledger.mjs` (96 lines)
  - `backend/usage/provider-guard.mjs` (~130 lines)
  - `backend/tests/usage-ledger.test.mjs` (98 lines)
  - `backend/tests/groq-provider-factory-budget.test.mjs` (66 lines)
  - `backend/tests/provider-guard.test.mjs` exists
- **Integration exists** in R510:
  - `backend/config.mjs:102-105,161-162`: `ARI_USAGE_MAX_USD_MICROS`, `ARI_USAGE_ACCOUNT_DAILY_USD_MICROS`, `ARI_USAGE_ACCOUNT_MONTHLY_USD_MICROS`, `ARI_USAGE_ORG_DAILY_USD_MICROS`, `ARI_USAGE_ORG_MONTHLY_USD_MICROS`, optional `ARI_USAGE_LEDGER_DIRECTORY`, `ELEVENLABS_USD_MICROS_PER_THOUSAND_CHARS`. Cloud calls are refused at startup unless all five limits are positive integers and a provider allowlist is set.
  - `backend/providers.mjs:8-9,26-27,46-55,58,64-76`: creates the ledger, wraps adapters with `budgetGuard`, exposes `providers.usageLedger`, passes usage context to speech preview.
  - `backend/processing/jobs.mjs:152-153,172-173,235,263-272,299-308`: stable request IDs per stage attempt, persisted `pendingProviderRequest` before the call, ambiguous errors stop the retry loop, recovery rules.
  - `backend/processing/authorization.mjs:9-20`: field-consented jobs require `config.usageLedger` plus field/live/provider gates.
  - `backend/server.mjs:185,363,378-380`: field processing requires the ledger; retry returns `409 provider_outcome_requires_reconciliation` when the pending request entry is `reserved`, `settled`, or `ambiguous`.
  - `backend/conversations/service.mjs:127`: private chat passes a usage context keyed by conversation/message/attempt.
  - `backend/server.mjs:268`: voice preview passes `{requestId: randomUUID(), accountId}` as usage context.
  - `backend/usage/provider-guard.mjs`: reserves before every provider call, settles after success/failure, refuses calls without server usage context (`usage_context_required`, 503) or ledger (`usage_ledger_unavailable`, 503).
- **Ledger storage**: SQLite `usage-ledger.sqlite` via `node:sqlite`, WAL, `synchronous=FULL`, `busy_timeout=5000`, `BEGIN IMMEDIATE` transactions, owner-only directory and file. Schema: one `usage_entries` table with `request_id` primary key, account/org/provider/model/day/month, reserved and actual micro-USD, status in `reserved/settled/failed/ambiguous`, `rate_units_json`, timestamps, plus account/org day/month indexes.
- **Runtime deployment on R510 (VERIFIED)**:
  - No `ari-backend` tmux session is running (only `vulnwatch-tui`).
  - `systemd` units `ari-backend` and `ari` are inactive.
  - No listener on port 8787.
  - `/var/lib/ari` does not exist, and no `usage-ledger*` file was found there.
  - Therefore no ledger database is currently in use and no live enforcement was observed. Protected env files were not read, so the configured path and cap values remain unknown.
- **iOS repo `/Users/matt/Developer/Ari-iOS` has no `backend/usage/` directory and no ledger, budget, reservation, or usage-context code.** Its backend is an older subset of the R510 backend.
- R510 tests were **not run** because this session is read-only. The test files exist and were read; their passing status is documented in `CURRENT-FIELD-BETA-STATUS.md` but was not re-verified.

---

## 3. Provider Call-Path Inventory in Ari-iOS (VERIFIED from source)

All paths are gated first by `assertCloudProviderAuthorized` (`backend/intelligence/capabilities.mjs:52-57`) through `gatedCloudAdapter` (`backend/providers.mjs:9-20`) or explicit calls.

| Path | Source | Provider | Sync/async | Usage recorded | Cost calculated | Pre-call reservation | Crash during call | Duplicate charge on retry | Budget overrun |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Transcription job | `processing/jobs.mjs:139` in `runProcessingJobUnlocked` | `providers.transcription` (Gemini or Groq) | async | Per-job `providerAttempts` after call only (`jobs.mjs:141,20-39`) | No, always `unpriced` | No | Job saved as `transcribing`; `recoverJobs` (`jobs.mjs:246`) reschedules; call repeats | Yes | Yes, no cap |
| Analysis/coaching job | `jobs.mjs:157` | `providers.analyzer` (Gemini, OpenAI, or Groq) | async | After call only | No | No | `analyzing` rescheduled by `recoverJobs`; call repeats | Yes | Yes |
| Spoken debrief | `jobs.mjs:189` | ElevenLabs `providers.synthesize` (`providers.mjs:48-58`) | async | Attempt logged after call; no usage from provider | No | No | `speaking` rescheduled; paid TTS may repeat | Yes | Yes |
| Voice preview | `server.mjs:236` → `providers.previewVoice` (`providers.mjs:59-75`) → `synthesize` | ElevenLabs | async HTTP request | No attempt entry in any ledger; cache hit avoids call | No | No | R2 cache write may be partial; no job state | User retry can pay again | Yes |
| Private conversation reply | `conversations/service.mjs:116` → `reasoningProvider.reply` (`providers.mjs:36-41`) | Gemini/OpenAI/Groq depending on `chatProvider` | async | Provider provenance saved in message (`service.mjs:120`); no ledger | No | No | Message set `retryable` on error; user retry or crash recovery can repeat | Yes | Yes |
| Operator smoke script | `backend/smoke-test.mjs` | Gemini + ElevenLabs + R2 + LiveKit | manual | Local smoke state only | No | No (separate gates only) | Manual rerun repeats | Yes | Gate is binary only |
| Gemini diagnostic | `backend/gemini-diagnostic.mjs` | Gemini | manual | In-memory report | Estimated USD, fixed $0.10 cap at line 18 | No durable ledger; preflight envelope check | Manual rerun repeats | Yes | Fixed local cap only |

Internal retries: Gemini adapter loops up to 3 attempts per model plus configured fallback models (`gemini.mjs:53-97`). Multiple HTTP requests happen inside one adapter call and are only counted by `lastRequestCount`; no per-HTTP reservation exists.

---

## 4. Retry and Duplicate-Charge Risk Assessment (Ari-iOS)

- `recoverJobs` (`jobs.mjs:241-248`) reschedules `transcribing`, `analyzing`, and `speaking` jobs. A crash after the provider accepted the request causes another provider call.
- Attempt records are saved only after the call completes or fails (`jobs.mjs:141,158,190`). A crash loses the in-memory attempt record.
- `retry` endpoint (`server.mjs:278-288`) allows retry after any `retryable_error` or `speech_retryable` state with no check for a possibly billed prior attempt.
- Uncertain outcome is **not distinguishable** from a failed call in Ari-iOS: there is no `ambiguous` status, no persisted pre-call request record, and no `provider_outcome_requires_reconciliation` code.
- No idempotency key links a job stage to a provider request. Duplicate upload IDs prevent duplicate jobs, but not duplicate provider calls.
- No account, organization, daily, monthly, or global spending cap exists. Costs are always `unpriced`.
- Rate limiting (`server.mjs:62-81`) limits requests/uploads per account but not provider spend.

### Risks present in the R510 ledger

1. **Not append-only.** `settle()` updates the single row in place (`ledger.mjs:89`), overwriting the original reservation amount and status. There is no event history table. This conflicts with the append-only requirement.
2. **Organization limits are inert.** All inspected call sites pass `{requestId, accountId}` only; `organizationId` is always `null`. Org daily/monthly caps are configured but never applied.
3. **No reconciliation operation/API.** Retry is blocked with 409, but there is no service, CLI, or endpoint to review and settle/release an `ambiguous` or stuck `reserved` entry. The only code path is direct `ledger.settle()`, and a non-`reserved` row returns `duplicate: true` without changing state, so an `ambiguous` entry cannot be reconciled through the public ledger API at all.
4. **No rate card for non-Groq providers.** The only rate table is `GROQ_RATES_2026_11_30` (`provider-guard.mjs:9`); ElevenLabs requires `ELEVENLABS_USD_MICROS_PER_THOUSAND_CHARS`. Gemini and OpenAI reservation pricing was not found; calls are expected to fail closed rather than be priced.
5. **Free-tier Groq caps are hard-coded** in the ledger (`ledger.mjs:65`), tied to a 2026-11-30 assumption.
6. **Process serialization** relies on an in-process queue per adapter instance plus SQLite transactions. Cross-process budget safety is transaction-safe, but in-process usage metering (shared `lastUsage`/`lastRequestCount` fields) is only safe because calls are serialized.
7. `settle` treats HTTP 429 as `outcome: 'success'` with `actual 0` (`provider-guard.mjs:119`), so status becomes `settled` with zero cost — retry checks treat `settled` as requiring reconciliation, which is conservative but inconsistent.
8. `snapshot()` scans every entry with no pagination or filters (`ledger.mjs:93`); this is used on every retry check (`server.mjs:378-380`).

---

## 5. Proposed Ledger Architecture (Recommendation)

Keep the existing R510 ledger as the base; do not build a second one in Ari-iOS.

**Core rules**
- One durable SQLite database in an owner-only directory on the backend host, WAL, `synchronous=FULL`, `BEGIN IMMEDIATE`.
- Every provider call must obtain a server-generated `requestId` and `usageContext` (`accountId`, optional `organizationId`) before the adapter can run.
- `reserve()`: atomically check global, account day/month, org day/month, and provider rate windows against active rows; insert a `reservation` event; reject with a typed budget error when any limit is exceeded. Reservation amount is a worst-case bound from server-known bounds (duration, char count, output tokens), never client-declared values.
- `settle()`: write new events instead of updating history: `reservation`, `settlement` (actual usage/cost, status `settled`), `release` (definitively rejected, 0 cost), or `ambiguous`. Derive current effective exposure from latest events. Keep `reserved_usd_micros` for ambiguous calls until operator reconciliation.
- `uncertain`: timeout, network error, 5xx after send, crash, or missing usage sets `ambiguous` and never auto-retries. Retry/process/recovery endpoints return `409 provider_outcome_requires_reconciliation`.
- `reconcile()`: new operator-only action with an audit reason. It can settle with a verified actual cost or release with evidence the call was not billed. Every reconciliation is a new event.
- Idempotency: `requestId = recordingId:stage:attempt` (jobs) or `conversationId:messageId:reply:attempt`, persisted in the job/message before the call. A duplicate reserve must refuse sending.
- Fail closed when a provider/model has no reviewed rate card or when the ledger is unavailable.
- Append-only `usage_events` table plus a projections/current-state view or table rebuilt from events.

---

## 6. Authoritative Location Recommendation

**Recommend B/C boundary: one authoritative ledger in the shared R510 backend (Ari Core lineage), used by every mobile API version and future Ari Web. Do not add a ledger to the Ari-iOS backend copy.**

Reasons:
- An implemented ledger already exists in `/home/matt/MMG-Field/backend/usage/`.
- Ari-iOS backend lacks field scopes, field upload, field processing, and budget code entirely; its P0-A endpoints are fail-closed stubs. Financial truth in two codebases would diverge.
- R510 already hosts the deployment path, job store, and provider factory.
- SQLite is sufficient for the current single-host backend. If Ari Web or multiple backend hosts are introduced later, migrate the same ledger interface to a shared transactional database service, not a second implementation.

Practical path: port the P0-A fail-closed changes from Ari-iOS into the R510 backend OR refresh the Ari-iOS backend from the R510 branch, after owner review of the large divergence. Keep one code path for spend enforcement.

---

## 7. Proposed Schema and API Contracts

### Schema (SQLite)
```sql
CREATE TABLE usage_events (
  event_id TEXT PRIMARY KEY,
  request_id TEXT NOT NULL,
  seq INTEGER NOT NULL,
  type TEXT NOT NULL CHECK(type IN ('reservation','settlement','release','ambiguous','reconciliation')),
  account_id TEXT NOT NULL,
  organization_id TEXT,
  provider TEXT NOT NULL,
  model TEXT NOT NULL,
  day TEXT NOT NULL,
  month TEXT NOT NULL,
  amount_usd_micros INTEGER NOT NULL,
  actual_usd_micros INTEGER,
  rate_card_id TEXT,
  rate_units_json TEXT NOT NULL DEFAULT '{}',
  actor TEXT,
  reason TEXT,
  created_at TEXT NOT NULL,
  UNIQUE(request_id, seq)
);
CREATE INDEX usage_events_exposure ON usage_events(account_id, organization_id, day, month, type);
```
Current exposure per request = latest event: reservation amount while `reservation`/`ambiguous`; settlement/release amount afterward. Caps sum current exposure.

### Ledger module API
- `reserve({requestId, accountId, organizationId?, provider, model, maxCostUsdMicros, rateUnits, rateCardId})` → entry or typed errors: `usage_budget_exhausted`, `provider_rate_budget_exhausted`, `usage_duplicate_refused`, `usage_price_unconfigured`.
- `settle(requestId, {actualCostUsdMicros, outcome:'success'|'failed'|'ambiguous', rateCardId})`.
- `reconcile(requestId, {action:'settle'|'release', actualCostUsdMicros, actor, reason})` — operator-only, new event, refuses non-ambiguous rows.
- `usageSnapshot({accountId?, organizationId?, from?, to?, limit?, cursor?})` — filtered, paginated read for operator/admin.
- `close()`.

### HTTP/service contracts
- `GET /v1/intelligence/usage` (future, authenticated): account-scoped current period usage and limits; no provider secrets.
- Operator reconciliation is local CLI/service-only in the first phase; no mobile write access.
- Retry/process return `409 { code: 'provider_outcome_requires_reconciliation' }` while a request is `reserved` or `ambiguous`.
- Budget errors map to `429` (period/budget) or `403` (missing organization/account authorization) with safe messages.

---

## 8. Phased Implementation Plan (only after authorization)

**Phase 1 — Ledger hardening (R510 backend, no new providers)**
- Files: `backend/usage/ledger.mjs`, `backend/tests/usage-ledger.test.mjs`.
- Add append-only `usage_events`, keep compatibility view for existing tests; add `reconcile()`, filtered/paginated snapshot, org ID enforcement.
- Acceptance: concurrent multi-instance reservations cannot exceed caps; history cannot be mutated; ambiguous entry can be reconciled once; double reconcile rejected.
- Rollback: restore prior module; existing SQLite file can be migrated forward only with backup.

**Phase 2 — Provider guard and pricing**
- Files: `backend/usage/provider-guard.mjs`, `backend/providers.mjs`, `backend/config.mjs`, tests.
- Versioned rate cards per provider/model with effective dates; fail closed when missing; remove hard-coded free-tier assumptions or source them from config; pass org ID from server identity where available.
- Acceptance: every provider call without context/rate card/ledger fails before network; settlement values match rate card math.

**Phase 3 — Job, recovery, retry idempotency**
- Files: `backend/processing/jobs.mjs`, `backend/server.mjs`, tests.
- Persist `pendingProviderRequest` and request ID before call; recovery and `/retry` must refuse ambiguous/stuck reservations with 409; no automatic provider call after crash until reconciliation; add crash-simulation tests.
- Acceptance: crash injection between reserve and settle never makes a second provider call.

**Phase 4 — Align Ari-iOS backend with R510**
- Decide one code lineage. Port P0-A fail-closed changes and P0-C integration into the single backend; keep `ARI_CLOUD_PROVIDER_CALLS_ENABLED` false and all field gates off.
- Acceptance: no second ledger implementation; all mobile routes use the same enforced provider factory.

**Phase 5 — Remote account/org deletion and audit (later)**
- Not P0-C; do not start now.

No phase enables field recording, live processing, or real provider calls.

---

## 9. Owner Decisions Required

1. Confirm the single authoritative ledger location: R510 `~/MMG-Field` backend as recommended, or migrate the ledger into Ari-iOS and retire the R510 copy. Do not keep two.
2. Which code lineage is canonical: R510 branch has field routes/ledger; Ari-iOS branch has on-device iOS additions and older backend. A merge/port direction is needed.
3. Approve append-only event schema and migration of the existing single-table format.
4. Approve the operator reconciliation interface (local CLI first vs authenticated admin API).
5. Provide versioned provider rate cards, or approve fail-closed behavior for Gemini/OpenAI/ElevenLabs until cards exist.
6. Confirm how `organizationId` is derived from authenticated identity (Entra/org membership is not implemented yet).
7. Confirm current deployed service status and intended ledger path/limits; no service is running now.

---

## 10. Could Not Be Verified

- Values in protected backend environment/configuration on R510 (not read by instruction).
- Whether any live provider call or ledger entry exists; no running backend, no `/var/lib/ari`, no ledger database found.
- Passing status of R510 tests (not run in read-only session).
- Exact `organizationId` source and tenant isolation; not implemented in inspected code.
- R510 conversation retry increment of `providerAttempt` (not fully traced).
- Whether iOS internal Gemini multi-attempt calls are counted as one or multiple billed provider requests (only `lastRequestCount` observed; no provider invoice data).
- Any Ari Web integration with the ledger (not inspected).

---

## 11. Recommended Next Task

With owner approval, harden the existing R510 ledger first: make accounting append-only, add a working reconciliation action, enforce organization limits from real identity, and add crash-safety tests proving no duplicate provider call after an uncertain outcome. Do not create a second ledger in Ari-iOS. Keep field recording, live processing, and provider calls disabled until this passes review.

---

**End of handoff.**
