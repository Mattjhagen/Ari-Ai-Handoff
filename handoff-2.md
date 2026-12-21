# Handoff 2 — Ari AI — Freebuff Session Handoff

**Session date/time:** 2026-12-21 12:26 CST  
**Prepared for:** ChatGPT  
**Session type:** Read-only P0 implementation planning audit. No implementation was authorized or performed.

**Standing instruction from the owner:** After every prompt, write the session summary to this file: `/Users/matt/Ari-Handoffs/FREEBUFF-HANDOFF.md`. Archive the previous handoff under `/Users/matt/Ari-Handoffs/archive/` first. Do not place handoff files inside the Ari-iOS repository.

---

## 1. Session Overview

### Main objective
Produce a read-only P0 implementation plan for the three blockers found in the earlier audit:
1. Mobile/backend API contract mismatch.
2. Local data privacy and deletion.
3. AI provider spending and job idempotency.

The deliverable was a consolidated report with sections A–H and a final preservation check. No code, repository file, Git state, test, build, migration, deployment, or external call was authorized.

### Work completed
- Verified the initial Git state and preserved the existing uncommitted work.
- Inspected the mobile contract and recording flow, backend routes, auth scopes, configuration, job worker, provider adapters, local storage, sign-out flow, deletion paths, and relevant tests.
- Produced the consolidated P0 report in chat with sections:
  - A. Executive Summary
  - B. Findings
  - C. Implementation Sequence
  - D. File-by-File Change Plan
  - E. Acceptance Criteria
  - F. Test Strategy
  - G. Owner Decisions
  - H. Recommended Next Action
- Ran the final read-only Git preservation check.
- Did not modify any repository file, run tests or builds, contact external services, or read `.env` files.
- Archived the previous handoff at `/Users/matt/Ari-Handoffs/archive/FREEBUFF-HANDOFF-20261221-122627.md` and wrote this updated handoff.

### Prior session handoff
The previous handoff covered the whole-repository audit from 2026-12-21 12:07 CST. It is now archived at:
- `/Users/matt/Ari-Handoffs/archive/FREEBUFF-HANDOFF-20261221-122627.md`

Its conclusion still applies: Ari is a development prototype with strong safety scaffolding, but it is **not commercially deployable and not ready for a real MMG customer pilot**. `CURRENT-FIELD-BETA-STATUS.md` records **NO-GO** for customer-facing field testing.

---

## 2. Changes Made

### Files created
- `/Users/matt/Ari-Handoffs/FREEBUFF-HANDOFF.md` — updated with this session summary and the standing instruction.
- `/Users/matt/Ari-Handoffs/archive/FREEBUFF-HANDOFF-20261221-122627.md` — archive copy of the previous handoff.

### Files modified
- None inside `/Users/matt/Developer/Ari-iOS`.
- No source, test, configuration, or documentation file was modified.

### Files deleted
- None.

### Git commits created
- None.

### Branch and working tree
- Branch: `feature/ios-on-device-ai`
- HEAD: `acab4777b5d9394a40d6f8953dc99d78e05cd96a`
- Existing uncommitted work is unchanged:
  - Modified: `app/on-device-debug.tsx`, `modules/ari-on-device/ios/AriOnDeviceModule.swift`, `modules/ari-on-device/ios/OnDeviceLanguageModel.swift`, `modules/ari-on-device/src/index.ts`, `src/components/PrivateConversationPanel.tsx`, `src/onDevice/ariOnDevice.ts`, `src/onDevice/chunking.ts`, `src/onDevice/types.ts`, `src/services/ariApi.ts`, `tests/on-device-ai.test.ts`.
  - Untracked: `.DS_Store`, `CURRENT-FIELD-BETA-STATUS.md`, `src/onDevice/privateChatFallback.ts`, `src/onDevice/privateChatStore.ts`, `tests/on-device-private-chat.test.ts`.

---

## 3. P0 Planning Findings

### B1. Mobile/backend API contract mismatch

**Current mobile contract:**
- `GET /v1/session` is expected to return `accountId` plus `recordingAuthorization` with `fieldCapture`, `fieldUpload`, `fieldProcessing`, and `retentionDays` (`src/services/ariApi.ts:198-204`).
- Field start requires `fieldCapture === true` before microphone use (`src/components/NativeRecordingControl.tsx:251-258`).
- Field upload requests a grant from `POST /v1/recordings/upload-grants`, then uploads with field consent metadata and headers `x-ari-audio-scope: field-consented` and `x-ari-upload-grant` (`src/services/ariApi.ts:237-264`).
- The grant is held in memory only (`src/services/uploadQueue.ts:61`).
- Field processing requires a successful upload, `fieldProcessing === true`, and consent fields, then calls `POST /v1/recordings/{jobId}/process` (`src/services/ariApi.ts:206-212`; `app/index.tsx:513-529`).
- Field-consented recordings are excluded from automatic retry sweeps unless explicitly selected (`src/persistence/database.ts:158-162`).

**Current backend implementation:**
- `GET /v1/session` returns only `{ accountId }` (`backend/server.mjs:143`).
- Upload accepts only synthetic recordings and rejects field scope (`backend/server.mjs:233-245`).
- New jobs are always created with `synthetic: true` (`backend/processing/jobs.mjs:98-108`).
- Existing upload jobs are queued and processed immediately (`backend/server.mjs:233-275`).
- Token scopes support only base scopes plus `recordings:synthetic` and `connect:transmit` (`backend/auth.mjs:5-14`; `backend/mint-token.mjs:8-12`).
- Configuration has no field capture, upload, or processing gates or allowlists (`backend/config.mjs:108-135`).
- There are no `/v1/recordings/upload-grants` or `/v1/recordings/{id}/process` routes.
- Processing authorization has only synthetic and generic live branches; the live branch is effectively unreachable for field jobs (`backend/processing/authorization.mjs:3-10`).

**Risk:** Field capture cannot start against this backend, and field upload/processing cannot succeed. Careless route additions could let client headers authorize unconsented audio.

**Recommended solution:** Add field capabilities to `/v1/session`, separate field scopes and server-side gates/allowlists, a short-lived signed grant bound to account, field session, recording ID, checksum, bytes, MIME type, duration, and consents, and a field upload branch that stores jobs in `stored_unprocessed` with no provider scheduling. Add a separate field processing endpoint with its own scope, consent, gates, allowlist, and later spending reservation. Keep synthetic-only protections intact. Never rely on client headers alone.

### B2. Local data privacy and deletion

**Sensitive local data found:**
- Plain SQLite database `mmg-field.db` and WAL/SHM (`src/persistence/database.ts:8-20`), including plaintext transcripts, coaching, activity, outbox, and Intel data (`src/persistence/database.ts:36-40,58-77`).
- Encrypted original audio in `documentDirectory/ari-recordings/{recordingId}.ari` with per-account key in SecureStore (`src/services/secureAudioQueue.ts:6-47,65-68`).
- Incomplete encrypted `.part` writes (`src/services/secureAudioQueue.ts:32-44`).
- Plaintext derived audio cache files `ari-upload-*`, `ari-playback-*`, and `ari-on-device-*` (`src/services/secureAudioQueue.ts:49-58`).
- Plaintext on-device private chat JSON under `documentDirectory/ari-on-device-chat/` (`src/onDevice/privateChatStore.ts:8-15,63-76`).
- SecureStore API token and base URL (`src/services/ariApi.ts:6-7,173-187`).
- SecureStore per-account audio key (`src/services/secureAudioQueue.ts:6-20`).
- SecureStore agent name and voice preference, plus global appearance preferences (`src/onboarding/agentProfile.ts:10-22`; `src/onboarding/voicePreferences.ts:11,21-29`; `src/preferences/AppearanceContext.tsx:13,37-41`).

**Sign-out behavior:**
- `signOutLocalDemo` calls `clearAccountData(accountId)` and clears the session marker (`src/bootstrap/localDemo.ts:16-19`).
- `clearAccountData` deletes SQLite rows only (`src/persistence/database.ts:247-258`). It does not delete audio files, `.part` files, cache files, private chat, API token, base URL, audio key, agent name, or voice preference.
- It does not run `wal_checkpoint(TRUNCATE)` or `VACUUM`, so deleted plaintext may remain in WAL or free pages.
- `cleanupSensitiveTemporaryFiles` covers upload/playback cache files but not `ari-on-device-*` files (`src/services/secureAudioQueue.ts:91-106`).
- No account-deletion workflow was found. Recording deletion exists (`backend/server.mjs:290-291`; `src/services/uploadQueue.ts:120-126`) but is not account deletion.
- Server private conversation encryption derives its key from `tokenSecret` (`backend/conversations/service.mjs:6,25-26,40,46`), which couples conversation data to token-signing material and has no clean rotation path.

**Risk:** Sensitive audio, plaintext private conversations, API credentials, and encryption keys remain after sign-out. Plaintext transcripts and chat are exposed to local backup or device compromise. Crash-left on-device temp audio is missed by cleanup.

**Recommended solution:** Create a single account-data lifecycle service used by sign-out, account deletion, recording deletion, and retention. Purge all account files, cache, SQLite rows plus checkpoint/vacuum, private chat, API token, audio key, and account preferences; clear the session last. Encrypt private chat at rest with a per-account key. Broaden temp cleanup. Exclude sensitive files from backups where feasible. Separate server conversation encryption keys from token-signing material. Define account deletion, organization removal, retention expiry, and key rotation policies with owner approval.

### B3. AI provider spending and job idempotency

**Current behavior:**
- Upload creates a job and schedules processing (`backend/server.mjs:233-275`; `backend/processing/jobs.mjs:98-108`).
- The worker calls transcription, analysis, and speech providers when corresponding results are missing (`backend/processing/jobs.mjs:132-205`).
- Provider adapters are guarded by cloud gates and allowlists (`backend/providers.mjs:9-19,48-58`; `backend/intelligence/capabilities.mjs:52-57`) but do not reserve spending.
- Gemini can issue multiple internal retries/model fallbacks per logical call (`backend/intelligence/gemini.mjs:49-97`). OpenAI, Groq, and ElevenLabs requests send no provider idempotency key.
- Usage attempts are stored inside job JSON and capped at 100 entries, with `costStatus` defaulting to `unpriced` (`backend/processing/jobs.mjs:20-39`).
- Wakeup/recovery requeues `transcribing`, `analyzing`, and `speaking` jobs (`backend/processing/jobs.mjs:241-247`). A crash during or after a provider request can repeat a paid call.
- Private chat calls the reasoning provider directly (`backend/conversations/service.mjs:106-124`). Voice preview calls speech synthesis directly (`backend/server.mjs:218-224`). Neither uses job spend accounting.
- There is no spending ledger, per-account limit, organization limit, global limit, per-job cap, or dedicated kill switch. The only quota is global R2 storage bytes (`backend/storage/r2.mjs:9-17`).

**Risk:** Paid calls can repeat after crashes or ambiguous timeouts. Usage can be lost on crash and is not financially meaningful. Chat and voice preview can spend outside job accounting. No hard limit exists.

**Recommended solution:**
- Add a durable usage ledger with atomic reserve/settle/release/ambiguous states.
- Configure provider/model rate cards; unknown prices must not be guessed and should block live spending by default.
- Reserve before every actual provider HTTP attempt, including retries and fallbacks.
- Persist stage results before settling the reservation.
- Mark timeout/network/process-loss outcomes `ambiguous` and do not auto-retry without operator reconciliation.
- Add per-account, optional organization, global, and per-job caps plus attempt and usage bounds.
- Add a dedicated kill switch checked before every reservation and provider request.
- Wrap all provider call sites: worker stages, private chat, voice preview, diagnostics, and smoke tests.
- Keep all live provider calls disabled by default behind existing gates and explicit allowlists.
- Document that without provider-side idempotency, duplicate charges after a lost response cannot be fully ruled out; the safe guarantee is no automatic retry of ambiguous non-idempotent calls.

---

## 4. Planned Sequence and Recommended Next Action

### Proposed phases
1. **Phase 0:** Owner decisions and scope freeze.
2. **Phase 1:** Local mobile data lifecycle and deletion foundation.
3. **Phase 2:** Server data lifecycle and key isolation.
4. **Phase 3:** Field API contract with processing disabled.
5. **Phase 4:** Field processing authorization, revocation, retention, and worker enforcement.
6. **Phase 5:** Durable spending controls and all-call-site coverage.
7. **Phase 6:** Controlled pilot enablement and physical acceptance.

### Recommended first phase
Begin with **Phase 1: local mobile data lifecycle**. It is the safest first implementation because it needs no external provider, no live cloud call, and no new infrastructure. It reduces immediate privacy risk and creates the deletion and encryption primitives needed for account deletion and organization removal. Field contract work can follow in Phase 3. Do not enable live field processing until Phase 5 spending controls and all owner approvals are complete.

### File-by-file plan summary
- **Existing mobile:** `src/bootstrap/localDemo.ts`, `src/persistence/database.ts`, `src/services/secureAudioQueue.ts`, `src/onDevice/privateChatStore.ts`, `src/services/ariApi.ts`, `src/components/BackendConnectionPanel.tsx`, `src/onboarding/agentProfile.ts`, `src/onboarding/voicePreferences.ts`, `src/preferences/AppearanceContext.tsx`, `app/index.tsx`, `src/services/uploadQueue.ts`, `src/components/NativeRecordingControl.tsx`.
- **Existing backend:** `backend/auth.mjs`, `backend/mint-token.mjs`, `backend/config.mjs`, `backend/server.mjs`, `backend/processing/authorization.mjs`, `backend/processing/jobs.mjs`, `backend/providers.mjs`, `backend/intelligence/capabilities.mjs`, `backend/intelligence/gemini.mjs`, `backend/intelligence/groq.mjs`, `backend/intelligence/openai.mjs`, `backend/conversations/service.mjs`, `backend/storage/r2.mjs`, plus existing backend tests.
- **Proposed new:** `src/services/localAccountData.ts`, `src/security/localChatEncryption.ts`, `tests/local-account-lifecycle.test.ts`, `tests/field-contract.test.ts`, `backend/field/grants.mjs`, `backend/usage/ledger.mjs`, `backend/usage/pricing.mjs`, `backend/usage/policy.mjs`, `backend/tests/field-recording.test.mjs`, `backend/tests/spend-control.test.mjs`.

---

## 5. Owner Decisions Required

Before implementation or pilot enablement, the owner must decide:
- Field capture/upload/processing account allowlists and whether each is enabled.
- Cloud processing consent text, versions, and scope.
- Retention periods for audio, transcripts, coaching, private chat, jobs, debriefs, deletions, and usage records.
- Account deletion behavior, local purge on sign-out, and handling of unsynced recordings.
- Organization/membership model, ownership of work data, and removal behavior.
- Encryption at rest for local SQLite/private chat, backup exclusion, key recovery, and key rotation.
- Per-account, organization, and global spending limits; per-job caps; rate cards; unknown-price denial; operator override.
- Organization usage allocation.
- Kill-switch operator and reconciliation procedure.
- Production activation, provider allowlists, and privacy/security/legal review.
- Whether the existing uncommitted iOS/private-chat work is committed separately or carried forward.

---

## 6. Verification and Preservation

- **Tests/builds run:** No.
- **Git history/index/branch changed:** No.
- **Repository files changed:** No.
- **External calls or provider requests:** No.
- **Secrets or `.env` files read:** No.
- **Final repository status:** Matched the initial state exactly at the end of the P0 audit.
- **Only files written:** Outside the repository, under `/Users/matt/Ari-Handoffs/`.

---

## 7. Current Project Status

Ari remains a development prototype. The field flow cannot work against this backend. Local deletion and private-chat storage are not safe for customer data. Provider spending is not durably controlled. These P0 items must be fixed, tested, reviewed, and approved before a controlled MMG pilot with real customer recordings.

Positive controls remain in the source: token signature and scope checks, request bounds, upload checksum/R2 verification, provider error sanitization, fail-closed provider gates, encrypted server conversations, Intel fetch protections, and explicit 401/403 client handling.

---

**End of handoff.**
