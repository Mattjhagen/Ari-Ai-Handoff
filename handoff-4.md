# Handoff 4 — Ari AI — Freebuff Session Handoff

**Session date/time:** 2026-12-21 12:41 CST
**Prepared for:** ChatGPT
**Session type:** Read-only P0 investigation and implementation planning. No implementation was authorized or performed.

---

## 1. Owner Instruction

The owner asked for a read-only investigation and engineering plan for three P0 blockers in `/Users/matt/Developer/Ari-iOS` (branch `feature/ios-on-device-ai`). The owner also instructed that after every prompt a new numbered handoff must be added to `https://github.com/Mattjhagen/Ari-Ai-Handoff`.

---

## 2. Actions Completed

- Confirmed the connected Freebuff worktree is stale (`freebuff/ari-ios-recording-api-blocker-plan`, HEAD `d92b7b1`) and investigated the real project at `/Users/matt/Developer/Ari-iOS` (`feature/ios-on-device-ai`, HEAD `acab477`).
- Read instructions and docs: `AGENTS.md`, `PROGRESS.md`, `ROADMAP.md`, `ACCEPTANCE.md`, `SHARED-BACKEND-API-CONTRACT.md`, `AI-PROVIDER-STANDARD.md`, `USAGE-METERING-STANDARD.md`, `DATA-GOVERNANCE.md`, `CURRENT-FIELD-BETA-STATUS.md`, `DEVELOPMENT-HANDOFF-LATEST.md`.
- Inspected backend (`server.mjs`, `auth.mjs`, `config.mjs`, `processing/*`, `intelligence/*`, `providers.mjs`, `conversations/service.mjs`), mobile (`src/services/ariApi.ts`, `uploadQueue.ts`, `secureAudioQueue.ts`, `recordingPolicy.ts`, `security/*`, `persistence/database.ts`, `onDevice/privateChatStore.ts`, `onDevice/processRecording.ts`, `components/*`, `app/index.tsx`), and tests.
- Delivered a full plan covering P0-A, P0-B, and P0-C with exact file and line references, change plan, acceptance criteria, tests, risks, and decisions needed.
- Added this handoff 4 and pushed it to `main`.

---

## 3. Key Findings

### P0-A — Recording API contract
- Mobile already calls the field API in `SHARED-BACKEND-API-CONTRACT.md` lines 105-119: `GET /v1/session` `recordingAuthorization`, `POST /v1/recordings/upload-grants`, and `POST /v1/recordings/{id}/process`.
- Backend implements none of these: `server.mjs:143` returns only `accountId`; grant and process routes are missing; `auth.mjs:5,9,25` and `mint-token.mjs` cannot issue `recordings:field-capture`, `recordings:field-upload`, or `recordings:field-process`; upload only accepts `synthetic` (`server.mjs:237-240`); `jobs.mjs:105` always sets `synthetic: true`.
- Field capture is blocked today, mostly by client gate checks (`NativeRecordingControl.tsx:256`, `app/index.tsx:519-528`).
- iOS on-device analysis (`src/onDevice/processRecording.ts`) runs locally and does not use these routes.
- Recommendation: keep all field gates off and field recording disabled until the full flow is implemented and verified.

### P0-B — Local privacy, encryption, deletion
- Audio is AES-GCM encrypted (`.ari` in `documentDirectory/ari-recordings/`); key is in SecureStore per account.
- SQLite `mmg-field.db` is plaintext (transcripts, coaching, location, consent). Private on-device chat JSON is plaintext.
- Sign-out (`localDemo.ts:16-19`) deletes only account rows via `clearAccountData` (`database.ts:247-259`). It misses `field_sessions`, encrypted audio files, the audio key, API tokens, private-chat JSON, and cache files.
- No account-deletion feature exists.
- Cleanup regex in `secureAudioQueue.ts:97` misses `ari-on-device-*.m4a` temp files, so a crash can leave plaintext audio.
- Plan proposes an account-scoped, crash-resumable local deletion lifecycle with per-account keys and filters; no implementation was done.

### P0-C — AI provider spending and retry safety
- No durable ledger, budget cap, pre-call reservation, or reconciliation exists in this repo. Costs are always `unpriced`.
- `recoverJobs` (`jobs.mjs:246`) reschedules `transcribing`, `analyzing`, and `speaking` jobs, so a crash during a provider call can cause a duplicate charge.
- `provider_outcome_requires_reconciliation` is documented in the contract but not implemented.
- Voice preview and private chat provider calls bypass usage accounting.
- Docs claim a ledger exists in Ari Core (R510 untracked); that was not verified from here.
- Plan proposes durable reservations before every provider call, atomic budget checks, settle/release/uncertain states, and 409 reconciliation blocking automatic retry. No live provider calls were made.

---

## 4. Current Status

- No files in `/Users/matt/Developer/Ari-iOS` were changed.
- Project state remained `feature/ios-on-device-ai` at HEAD `acab4777b5d9394a40d6f8953dc99d78e05cd96a`.
- Existing dirty state preserved: 10 modified files, 4 untracked files plus `.DS_Store`.
- No builds, tests, dependency changes, or provider calls were run.
- No credentials or `.env` files were read or exposed.
- Handoff files 1-4 are now in `Mattjhagen/Ari-Ai-Handoff`.

---

## 5. Decisions Needed Before Implementation

1. Where the durable usage ledger lives: this repo, Ari Core, or shared.
2. Whether to use a worst-case rate ceiling or fail closed while costs are unpriced.
3. Sign-out policy: delete all local account data or keep encrypted data and clear only secrets.
4. Whether sign-out removes the backend token from SecureStore.
5. Whether local account wipe also requests remote recording deletion.
6. Whether to encrypt private-chat JSON now or after deletion is fixed.
7. Confirm the field scope names and consent version strings from the contract.
8. What to do with the stale Freebuff worktree.

---

## 6. Recommended Next Task

Implement the P0-A backend contract with all field gates default off: config gates, token scopes, session authorization, upload-grants route, field upload branch, `/process` route that denies until the ledger exists, and worker authorization. Add mocked backend tests. Do not enable field recording or live processing.

---

**End of handoff.**
