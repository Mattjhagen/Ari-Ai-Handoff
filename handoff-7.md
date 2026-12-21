# Handoff 7 — Ari AI — P0-C Phase 1: Usage Ledger Hardening

**Session date:** 2026-12-21
**Repository:** `/home/matt/MMG-Field` (R510)
**Branch:** `development/field-beta-gps-wip-2026-11-30`
**HEAD:** `aea07f19b6cfb51a14529fe8558288ed51e3c5f7`

---

## 1. Repository state

### Starting state (verified before edits)

- Branch and HEAD matched the expected values above.
- Working tree had these pre-existing untracked files, all preserved unchanged:
  - `CURRENT-FIELD-BETA-STATUS.md`
  - `DEVELOPMENT-HANDOFF.md`
  - `DEVELOPMENT-SESSION-REPORT-2026-11-30-r2.md`
  - `DEVELOPMENT-SESSION-REPORT-2026-11-30.md`
  - `DEVELOPMENT-STATUS-LATEST.md`
  - `FIELD-BETA-LIVE-ACCEPTANCE-2026-11-30-r1.md`
  - `FIELD-BETA-STABILIZATION-2026-11-30.md`
  - `NOV30-POSTCHECKPOINT-STAGING-MANIFEST.txt`
  - `artifacts/`
  - `backend/intelligence/local_whisper.py`
  - `backend/intelligence/ollama-analysis.mjs`
  - `backend/intelligence/ollama-chat.mjs`
  - `backend/intelligence/requirements-local-whisper.txt`
  - `backend/tests/ollama-chat.test.mjs`
- No SQLite database file was found in the repository. `/var/lib/ari` does not exist. Handoff 6 also reported no running ledger database on R510. Protected environment paths were not read.
- Read `AGENTS.md`, `PROGRESS.md`, `ROADMAP.md`, Handoff 6 (`Mattjhagen/Ari-Ai-Handoff/handoff-6.md`), the existing ledger, provider guard, callers, configuration and tests before editing.

### Final state

- Same branch and HEAD; no branch change, commit, stash, reset or history operation.
- Modified tracked files:
  - `backend/usage/ledger.mjs`
  - `backend/tests/usage-ledger.test.mjs`
  - `backend/tests/groq-provider-factory-budget.test.mjs` (stale mock prompt string only)
  - `USAGE-METERING-STANDARD.md`
  - `PROGRESS.md`
- New files:
  - `backend/usage/reconcile-cli.mjs`
  - `handoff-7.md` (this handoff)
- No source changes were staged. `.git` and prior untracked files were not modified.

---

## 2. Architecture changes

The existing `backend/usage/ledger.mjs` is now event-sourced and append-only. No second ledger was created.

- Every state transition inserts a new immutable `usage_events` row:
  - `reservation` when budget is reserved;
  - `settlement` when a priced success is recorded;
  - `release` when a request is definitively rejected or failed with zero billing;
  - `ambiguous` when billing outcome is uncertain;
  - `reconciliation` when an operator resolves an ambiguous request.
- `settle()` never changes the reservation event. It appends a new event.
- SQLite triggers reject `UPDATE` and `DELETE` on `usage_events`.
- `usage_entries` remains available as a compatibility SQLite view derived from the latest event per request. Existing callers using `snapshot().entries`, retry blocking, provider guard and Groq rate-window checks continue to work.
- SQLite reliability is preserved: WAL, `synchronous=FULL`, `busy_timeout=5000`, `BEGIN IMMEDIATE`, owner-only directory mode `0700`, file mode `0600` (including WAL/SHM lockdown attempts).
- A legacy database containing the old `usage_entries` table is refused at open with an explicit error. No automatic irreversible migration is performed.
- New read/reconciliation methods: `listUnresolved()`, `inspect(requestId)`, `events(requestId?)`, `reconcile(requestId, { action, actualCostUsdMicros, actor, reason, evidence })`.
- `backend/usage/provider-guard.mjs` and `backend/providers.mjs` were not changed; existing reservation/settlement calls are compatible.

---

## 3. Schema changes

Replaces the old single mutable `usage_entries` table on fresh databases with:

- `usage_events`:
  - `event_id` primary key (random UUID)
  - `request_id`, `seq` unique per request
  - `type` in `reservation`, `settlement`, `release`, `ambiguous`, `reconciliation`
  - `account_id`, nullable `organization_id`, `provider`, `model`, `day`, `month`
  - `amount_usd_micros`, nullable `actual_usd_micros`
  - `rate_card_id`, `rate_units_json`
  - `actor`, `reason`, `evidence`, `resolution` (`settled` or `released`)
  - `created_at`
- Indexes for request, account day/month, organization day/month, and provider/model/time window.
- Append-only triggers: `usage_events_no_update`, `usage_events_no_delete`.
- Compatibility view `usage_entries` exposes the latest event as the current `status`, exposure and actual amounts, original reservation `rate_units_json`, and original `created_at`.
- Current exposure while `reserved` or `ambiguous` equals the reservation amount. A normal success records `max(reserved, actual)` for compatibility; an operator-settled reconciliation records the verified actual cost; a release records zero.
- A legacy `usage_entries` table is not auto-migrated.

---

## 4. Operator reconciliation instructions

Local operator-only CLI (no HTTP endpoint, no mobile route):

```bash
# List unresolved reserved and ambiguous requests
node backend/usage/reconcile-cli.mjs list --directory /path/to/usage-ledger

# Inspect one request and its event history
node backend/usage/reconcile-cli.mjs inspect --directory /path/to/usage-ledger --request-id <requestId>

# Settle an ambiguous request with verified actual cost in micro-USD
node backend/usage/reconcile-cli.mjs settle --directory /path/to/usage-ledger \
  --request-id <requestId> --actual-usd-micros <non-negative-integer> \
  --actor <operator-id> --reason "<reason>" --evidence "<evidence reference>"

# Release an ambiguous request when evidence proves it was not billed
node backend/usage/reconcile-cli.mjs release --directory /path/to/usage-ledger \
  --request-id <requestId> \
  --actor <operator-id> --reason "<reason>" --evidence "<evidence reference>"
```

- The directory may be set with `--directory` or `ARI_USAGE_LEDGER_DIRECTORY`.
- Actor, reason and evidence are required and non-empty.
- Invalid amounts (negative, fractional, missing, unsafe, or positive release amount) are rejected.
- Only `ambiguous` requests can be reconciled. A settled or released request refuses duplicate reconciliation and does not create another event.
- The CLI never calls providers and never changes budgets; it only appends audited events. Optional `ARI_USAGE_*` environment values are read only to construct the ledger object.

---

## 5. Organization identity dependency

- No organization IDs or memberships were invented.
- Organization daily/monthly budget enforcement is preserved only when the authenticated backend identity provides a real `organizationId`. Entra entitlement resolution is the intended future source; development bearer tokens do not provide an organization ID.
- Global and account-level budgets remain enforced. Account-level budget enforcement was preserved.
- Organization limits are inactive for identities without an organization ID. Membership/tenant authorization, Entra authentication and org derivation were not changed in this phase.
- Remaining limitations are documented in `USAGE-METERING-STANDARD.md`.

---

## 6. Tests and actual results

Commands run on R510:

- Focused ledger tests: `node --test backend/tests/usage-ledger.test.mjs`
  - **19 passed, 0 failed.**
  - Covers append-only reservation history and immutability triggers, settlement event creation, release event creation, ambiguous exposure preservation, successful reconciliation, release reconciliation, duplicate reconciliation rejection, invalid amount rejection, missing actor/reason/evidence rejection, duplicate request protection, concurrent budget enforcement, database reopening/event persistence, owner-only storage permissions, existing caller compatibility, unresolved/ambiguous retry refusal, and local CLI behavior.
- Provider guard and factory tests were run as part of the backend suite. The Groq factory fixture initially failed because its mock matched an outdated analysis prompt string; the fixture string was corrected (`Analyze this sales conversation` -> `Analyze this conversation`) without weakening assertions.
- Full backend suite: `npm run test:backend`
  - **101 passed, 0 failed.**
- `git diff --check` passed.
- No TypeScript/mobile source was changed, so the mobile typecheck/Jest suite was not rerun.

All tests used temporary databases under `/tmp` only. No live SQLite database was modified.

---

## 7. Remaining risks and limitations

- No automatic migration exists for a legacy `usage_entries` table; a real legacy database must be backed up and migrated explicitly before use.
- Reconciliation currently acts only on `ambiguous` requests. A stuck `reserved` request (for example after a crash) is listed for inspection but has no operator settle/release action in this phase.
- Organization budget enforcement remains dependent on authenticated identity supplying a real organization ID; Entra/org membership is not implemented.
- The compatibility view derives current state from latest events; future query volume or multi-host deployments may need index/query tuning or a shared transactional database. SQLite remains single-host local state.
- The provider guard, provider pricing, job/retry paths, server routes, configuration and mobile clients were not changed in this phase. P0-C Phases 2-5 remain out of scope.

---

## 8. Safety confirmation

- No service was started, stopped or restarted.
- No deployment, publish of source, or Git history change was performed.
- No provider calls were made.
- No secrets or protected environment values were read or printed.
- No protected environment configuration was changed.
- No live database was modified and no irreversible migration was run.
- No Ari-iOS file was modified.
- No second ledger was created.
- Field recording and live processing were not enabled.
- No source changes were staged, committed or pushed from R510. Only this handoff was published to the separate `Mattjhagen/Ari-Ai-Handoff` repository on `main`.

---

**End of handoff.**
