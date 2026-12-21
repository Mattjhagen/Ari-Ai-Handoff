# Handoff 1 — Ari AI — Freebuff Session Handoff

**Session date/time:** 2026-12-21 12:07 CST  
**Prepared for:** ChatGPT  
**Session type:** Read-only architecture, security, and production-readiness audit. No implementation was authorized or performed.

---

## 1. Session Overview

### Main objective
Conduct a comprehensive, evidence-based audit of the Ari AI codebase at `/Users/matt/Developer/Ari-iOS` on branch `feature/ios-on-device-ai`. The audit had to establish what is implemented, what works, what is partial, what is documentation only, what blocks commercial deployment, and what must happen before a real MMG customer pilot.

### Work completed
- Recorded the initial Git state and working-tree state.
- Read the project instructions in `AGENTS.md` and the main status, acceptance, architecture, licensing, billing, deployment, cross-platform, release, and API-contract documents.
- Inspected the mobile Expo/React Native source, iOS native Swift module, backend Node source, storage/provider adapters, conversation service, research/Intel service, Ari Connect floor control, database layer, and tests.
- Produced a full audit report with sections A through J: executive summary, verified capabilities, incomplete/unverified capabilities, critical blockers, security findings, architecture assessment, pilot-readiness answers, prioritized P0–P5 roadmap, decisions needed, and evidence appendix.
- Did not modify any repository file, run tests or builds, contact external services, or read `.env` files.
- Created this handoff outside the repository at the user's direction.

### Current project status
Ari is a development prototype with strong safety scaffolding, but it is **not commercially deployable and not ready for a real MMG customer pilot**. The repository's own `CURRENT-FIELD-BETA-STATUS.md` records a **NO-GO** for customer-facing field testing. That is consistent with the code reviewed.

---

## 2. Changes Made

### Files created
- `/Users/matt/Ari-Handoffs/FREEBUFF-HANDOFF.md` — this handoff.
- `/Users/matt/Ari-Handoffs/archive/` — archive directory, created empty because no previous handoff existed.

### Files modified
- None inside `/Users/matt/Developer/Ari-iOS`.
- No source, test, configuration, or documentation file was modified.

### Files deleted
- None.

### Important functions or components changed
- None.

### Git commits created
- None. Commits were not requested or authorized.

### Branch information
- Current branch: `feature/ios-on-device-ai`
- HEAD: `acab4777b5d9394a40d6f8953dc99d78e05cd96a`
- Commit subject: `feat(ios): run on-device transcription and analysis after local recordings`
- Tag `v0.8.0-preview.6` resolves to annotated tag object `f658d55e7ae8b316907fc42591ea2eb66810b7b3`, peeled to commit `0b56591fddeb31c36c08deba11395c1ed0d6705e`.
- `v0.8.0-preview.6` is **not** an ancestor of HEAD. Merge base is `ae9caab` (Preview 4).
- `development/ari-ios-preview6` points to `4dc54b3` and is an ancestor of HEAD. HEAD adds seven on-device AI commits after `4dc54b3`: `98cd2c0`, `53d01c5`, `fa203e2`, `15748bf`, `c767e37`, `4697f48`, `acab477`.

### Existing uncommitted work preserved
Modified files:
- `app/on-device-debug.tsx`
- `modules/ari-on-device/ios/AriOnDeviceModule.swift`
- `modules/ari-on-device/ios/OnDeviceLanguageModel.swift`
- `modules/ari-on-device/src/index.ts`
- `src/components/PrivateConversationPanel.tsx`
- `src/onDevice/ariOnDevice.ts`
- `src/onDevice/chunking.ts`
- `src/onDevice/types.ts`
- `src/services/ariApi.ts`
- `tests/on-device-ai.test.ts`

Untracked files:
- `.DS_Store`
- `CURRENT-FIELD-BETA-STATUS.md`
- `src/onDevice/privateChatFallback.ts`
- `src/onDevice/privateChatStore.ts`
- `tests/on-device-private-chat.test.ts`

The untracked work includes on-device private chat fallback and its local store and tests.

---

## 3. Technical Findings

### Bugs and contract mismatches discovered
1. **Critical field API mismatch.** The mobile client and the backend in this repository disagree.
   - Client (`src/services/ariApi.ts`) expects `GET /v1/session` to return `recordingAuthorization: { fieldCapture, fieldUpload, fieldProcessing, retentionDays }`.
   - Client calls `POST /v1/recordings/upload-grants`.
   - Client calls `POST /v1/recordings/{id}/process`.
   - Client sends `X-Ari-Audio-Scope: field-consented` and `X-Ari-Upload-Grant`.
   - Client expects field-related token scopes.
   - Backend (`backend/server.mjs`) returns only `{ accountId }` from `/v1/session`.
   - Backend rejects non-synthetic uploads with HTTP 403.
   - Backend has no upload-grant route and no processing-authorization route.
   - Backend `auth.mjs` allows only the base scopes plus `recordings:synthetic` and `connect:transmit`.
   - Backend `mint-token.mjs` issues only `recordings:synthetic` and `connect:transmit`.
   - Backend `config.mjs` has no field capture, field upload, or field processing gates.
   - Result: field-consented capture cannot start against this backend, and field upload/processing cannot succeed. The synthetic iOS on-device path can still run.

2. **Documentation/code drift.** `SHARED-BACKEND-API-CONTRACT.md` describes `GET /healthz`, field routes, field scopes, and a durable usage ledger. The backend in this repository has none of those. `CURRENT-FIELD-BETA-STATUS.md` and `DEVELOPMENT-HANDOFF-LATEST.md` describe older or cross-repository states.

3. **No durable spend control in backend code.** `backend/processing/jobs.mjs` records provider attempts and marks cost `unpriced`, but there is no usage ledger, no pre-call reservation, and no hard cap. `recoverJobs` reschedules jobs left in `transcribing`, `analyzing`, or `speaking`, so a crash can cause a repeated provider call.

4. **Sign-out leaves local data behind.** `clearAccountData` deletes database rows, but sign-out does not delete encrypted audio files under `ari-recordings/`, on-device private chat JSON, stored API tokens, or the local audio key. See `src/bootstrap/localDemo.ts`, `src/persistence/database.ts`, and `src/services/secureAudioQueue.ts`.

5. **On-device private chat is plaintext at rest.** `src/onDevice/privateChatStore.ts` writes JSON with `FileSystem.writeAsStringAsync` to the app documents directory. This work is uncommitted and not in the recorded device evidence.

6. **Conversation encryption key is tied to the auth token secret.** `backend/conversations/service.mjs` derives the storage key from `ARI_API_TOKEN_SECRET`. Rotating that secret makes existing conversation files unreadable.

7. **A cloud conversation crash can leave a stuck pending message.** The retry route only selects messages with state `retryable`; a crash during generation can leave a message in `pending`.

8. **Quote grounding is partial on-device.** `src/onDevice/grounding.ts` checks only `coaching[].evidenceQuote`. Key points, objections, and next steps are not verified against the transcript by TypeScript.

### Architectural discoveries
- Mobile is React Native/Expo with TypeScript, SQLite persistence, SecureStore, and a Swift Expo module for iOS on-device AI.
- Backend is a single-process Node HTTP server using JSON job files, JSON conversation files, JSON floor state, file locks, in-memory rate limits, and loopback binding.
- No real user authentication exists. Development auth uses HMAC bearer tokens minted manually and pasted into the app, plus a fixed local demo account.
- No commercial licensing exists in code: no organizations, users, memberships, roles, trials, seats, subscriptions, entitlements, activation keys, billing events, webhooks, or audit log.
- `LICENSING-ARCHITECTURE.md`, `ENTERPRISE-ARCHITECTURE.md`, `BILLING-ARCHITECTURE.md`, and `SUBSCRIPTION-ENTITLEMENTS.md` are architecture documents only.
- No Microsoft Entra, OIDC, SAML, MSAL, Stripe, or webhook code exists in the repository.
- Ari Web is not in this repository and was not inspected.
- Existing `ios/` and `android/` native folders are ignored and absent. iOS reproduction inputs exist under `native-config/ios/`.

### Dependencies and compatibility
- Expo SDK 54, React Native 0.81.5, React 19.1.0.
- `app.json` declares app name `Ari Ai`, version `0.8.0`, Android versionCode `20`, package/bundle `com.mmg.field.dev`.
- On-device AI requires iOS 26+ and the `AriOnDevice` native module. Android reports `platform_unsupported`.
- LiveKit dependencies are installed, but LiveKit is disabled unless all credentials, the enable switch, and per-account memberships are configured. No two-client voice test exists.

### Security findings
| Severity | Finding | Evidence |
| --- | --- | --- |
| Critical | No real authentication; shared HMAC secret and manually issued tokens; fixed local demo account | `backend/auth.mjs`, `backend/mint-token.mjs`, `src/bootstrap/localDemo.ts` |
| Critical | No tenant, organization, role, or entitlement authorization | `backend/server.mjs` routes; no organization or license code |
| High | Field content authorization contract is absent | `src/services/ariApi.ts` vs `backend/server.mjs` |
| High | On-device private chat stored unencrypted | `src/onDevice/privateChatStore.ts` |
| High | Sign-out leaves sensitive local state | `src/bootstrap/localDemo.ts`, `clearAccountData` in `src/persistence/database.ts` |
| High | No durable provider spend control or guaranteed idempotency across restart | `backend/processing/jobs.mjs`, no ledger module |
| Medium | Conversation data key derived from token-signing secret | `backend/conversations/service.mjs` |
| Medium | Rate limits and locks are process-local | `backend/server.mjs`, job and floor file locks |
| Medium | Active audio is plaintext in app cache until finalization | `NativeRecordingControl.tsx`, documented in `ACCEPTANCE.md` |
| Medium | Account ID appears raw in debrief object keys | `backend/processing/jobs.mjs` |
| Medium | Only coaching quotes are grounded on-device | `src/onDevice/grounding.ts` |
| Medium | No CORS/browser-origin policy defined for future web use | `backend/server.mjs` |
| Low | Credential/history scanning incomplete; untracked `.DS_Store` present | `PROGRESS.md`, `git status` |

Positive controls observed in source: constant-time token signature checks, scope checks, request/header bounds, upload checksum validation, R2 read-back verification, provider error sanitization, XML DTD/entity rejection, public-address checks for Intel fetch, encrypted cloud conversations, fail-closed provider gates, and explicit 401/403 client handling.

### Test results
- **Tests were not run in this session.** The audit rules restricted test execution to cases proven not to change project state, and no recorded test evidence was produced by this session.
- Test inventory: 20 mobile test files in `tests/`; 10 backend test files in `backend/tests/` with 56 top-level `test(...)` declarations.
- Recorded repository evidence (not re-run):
  - `PROGRESS.md` records iPhone 16e on-device checks on 2026-12-11: a 9.2-second synthetic WAV transcribed and analyzed on-device, and a multi-turn synthetic transcript analysis. It records Swift compilation and Jest 19 suites / 62 tests passing for milestone 2.
  - Earlier documents record 60 backend tests and 53/54 mobile tests at other checkpoints.
- Source inspection confirms the tests exist, but passing status for the current dirty tree is unverified.

---

## 4. Current State

### Verified in source
- Mobile recording control, consent confirmation, local encryption, checksum upload queue, recovery paths, and root audio playback ownership exist.
- iOS native module implements SpeechTranscriber and Foundation Models paths with availability checks and structured output.
- Backend implements token auth, synthetic-only upload with checksum/R2 verification, persistent job records, bounded provider adapters for Gemini/OpenAI/Groq, fail-closed cloud gates, encrypted private conversations, Intel ingestion protections, and Connect floor control.
- Mobile and backend source exists for account-scoped local and remote records.
- App metadata uses the Ari Ai name and assets.

### Implemented but unverified
- End-to-end live cloud transcription, reasoning, coaching, and spoken debrief.
- Field capture, upload, and processing against this backend (blocked by missing contract).
- On-device private chat fallback and local store (uncommitted; not device-tested).
- Two-client Ari Connect media and floor lifecycle.
- Android behavior on the current branch.
- iOS build of the current uncommitted tree.
- Full physical acceptance for background, lock screen, interruptions, route changes, accessibility matrix, and responsive layouts on current builds.

### Blocked
- Real customer field recording and cloud processing.
- Any paid provider call or live activation.
- Production auth and organization administration.
- Subscription, trial, seat, activation, and billing management.
- Production deployment, monitoring, backup/restore, and support.

### Current blockers
1. No real authentication or employee identity.
2. No organization, role, or licensing authority.
3. Field API contract mismatch between mobile and backend.
4. No verified live cloud pipeline and no hard spend ledger.
5. Single-process JSON/file backend unsuitable for multi-user or multi-instance operation.
6. Incomplete local data cleanup and unencrypted local private chat.
7. Dirty worktree with uncommitted, unverified changes.
8. No approved production deployment and operations baseline.

### Requires owner approval
- Choice of identity provider and tenant mapping for MMG.
- External customer identity path for Ari Web.
- Timing and scope of commercial entitlement enforcement; development account must not break.
- Billing provider and commercial model; Stripe is only a candidate in documentation.
- Corporate trial policy; 14 days is a proposal, not an approved offer.
- Whether field upload and cloud processing are approved before any pilot.
- Hosting, region, data residency, retention, and deletion policy.
- Offline licensing requirement.
- Any live provider call, spend, deployment, or production activation.

---

## 5. Decisions

### Decisions made by the owner
- Standing instruction to save this handoff outside the repository and preserve prior handoffs in `/Users/matt/Ari-Handoffs/archive/`.
- No implementation or repository modification was authorized in this session.

### Decisions proposed but not approved
- Fix the field API contract in P0.
- Add Entra OIDC, organization membership, roles, and audit logging.
- Build a server-authoritative licensing domain on PostgreSQL.
- Add durable spend controls before any live provider call.
- Encrypt on-device private chat and fix sign-out deletion.
- Keep existing modular architecture; do not create a second Ari Core.

### Architectural assumptions
- Ari Core must remain the single authority for subscription and entitlement decisions.
- Ari Web must never independently decide whether a customer paid or which features are accessible.
- iOS on-device AI is preferred on eligible iOS 26+ devices. Cloud processing stays an explicit opt-in with no silent fallback.
- Development auth and development data are not commercial licensing.

### Decisions that should not be reversed without discussion
- Do not modify or import from MMG-Recovery.
- Do not copy proprietary code, assets, prompts, credentials, or endpoints from reference repositories.
- Do not enable real customer recording, external AI processing, production CRM writes, continuous location collection, paid services, or production deployment without explicit authorization.
- Do not publish or overwrite existing release tags, artifacts, reports, or checksums.
- Keep package `com.mmg.field.dev` and existing signing/data continuity.
- Do not place handoff files inside the Ari-iOS repository unless authorized.

---

## 6. Next Steps (Prioritized)

1. **P0 — Reconcile the field API contract.** Decide whether this build supports field capture now. Either implement `/v1/recordings/upload-grants`, `/v1/recordings/{id}/process`, `recordingAuthorization`, and field token scopes in `backend/`, or explicitly limit the build to synthetic capture and iOS on-device processing. Add contract tests for `src/services/ariApi.ts` against `backend/server.mjs`.
2. **P0 — Fix local data cleanup and private chat storage.** Update sign-out/deletion to remove encrypted audio, on-device chat files, API tokens, and audio keys according to an approved retention policy. Encrypt `src/onDevice/privateChatStore.ts` or remove the fallback until it is encrypted and device-tested.
3. **P0/P1 — Add durable spend controls and idempotent provider stages.** Add a usage ledger, pre-call reservation, cumulative/account caps, and crash-safe idempotency in `backend/processing/jobs.mjs` before any live provider call. Do not run live provider requests without explicit data, provider, and budget approval.
4. **P1 — Prove one bounded synthetic pipeline and one iOS on-device build.** From a clean reviewed commit, run typecheck and tests, build on Mac/Xcode, and record a synthetic on-device result plus any explicitly authorized synthetic cloud result with provenance, usage, latency, and limitations. Do not count mocks as live acceptance.
5. **P2/P3 — Design and implement authentication, organization membership, and licensing.** Start with Entra OIDC validation and a PostgreSQL-backed organization/membership/role model. Then add a single server-side entitlement resolver, trials, seats, activation keys, usage metering, and audited billing events. Do not proceed to a real MMG pilot until these are tested and approved.
6. **P4/P5 — Ari Web and production deployment.** Integrate Ari Web only through Core APIs with no independent entitlement logic. Prepare approved hosting, TLS, monitoring, backup/restore, data lifecycle, and a clean-commit release before any pilot.

---

## 7. Safety Report

- **Git history changed:** No.
- **Branches changed:** No. Branch remains `feature/ios-on-device-ai`.
- **Commits created:** No.
- **Git index changed:** No.
- **Uncommitted work preserved:** Yes. The 10 modified files and 5 untracked files remain as recorded at the start of the session.
- **External services contacted:** No. No network calls, provider calls, deployments, or service restarts occurred.
- **Credentials or secrets accessed:** No `.env` file, API key, token, or private credential was read or printed.
- **Tests or builds run:** No.
- **Unexpected changes:** None. The final `git status --short` matched the initial state. The only files written were outside the repository under `/Users/matt/Ari-Handoffs/`.
- **Repository protection:** No prohibited Git command, branch change, reset, checkout, clean, stash, rebase, merge, or file overwrite occurred.

---

## 8. Evidence Index

### Baseline
- Repository: `/Users/matt/Developer/Ari-iOS`
- Branch: `feature/ios-on-device-ai`
- HEAD: `acab4777b5d9394a40d6f8953dc99d78e05cd96a`
- Preview 6 tag peeled: `0b56591fddeb31c36c08deba11395c1ed0d6705e`
- Merge base with Preview 6: `ae9caab77f62f9cc04f768706b9cb1de6c29df7b`
- `development/ari-ios-preview6`: `4dc54b386e222de104d1e896d7b449de709046c4`

### Key source paths
- `app/index.tsx`
- `app.json`
- `src/components/NativeRecordingControl.tsx`
- `src/services/ariApi.ts`
- `src/services/uploadQueue.ts`
- `src/services/secureAudioQueue.ts`
- `src/security/audioEncryption.ts`
- `src/security/session.ts`
- `src/bootstrap/localDemo.ts`
- `src/bootstrap/useBootstrap.ts`
- `src/persistence/database.ts`
- `src/onDevice/ariOnDevice.ts`
- `src/onDevice/processRecording.ts`
- `src/onDevice/grounding.ts`
- `src/onDevice/privateChatStore.ts`
- `src/onDevice/privateChatFallback.ts`
- `modules/ari-on-device/ios/AriOnDeviceModule.swift`
- `modules/ari-on-device/ios/OnDeviceSpeech.swift`
- `modules/ari-on-device/ios/OnDeviceLanguageModel.swift`
- `modules/ari-on-device/ios/OnDeviceAvailability.swift`
- `backend/server.mjs`
- `backend/auth.mjs`
- `backend/mint-token.mjs`
- `backend/config.mjs`
- `backend/providers.mjs`
- `backend/processing/jobs.mjs`
- `backend/processing/authorization.mjs`
- `backend/intelligence/capabilities.mjs`
- `backend/intelligence/gemini.mjs`
- `backend/intelligence/openai.mjs`
- `backend/intelligence/groq.mjs`
- `backend/storage/r2.mjs`
- `backend/conversations/service.mjs`
- `backend/research/service.mjs`
- `backend/research/safe-fetch.mjs`
- `backend/connect/floor-control.mjs`
- `backend/connect/livekit-transport.mjs`

### Key documents
- `AGENTS.md`
- `PROGRESS.md`
- `CURRENT-FIELD-BETA-STATUS.md`
- `ACCEPTANCE.md`
- `SHARED-BACKEND-API-CONTRACT.md`
- `DEVELOPMENT-HANDOFF-LATEST.md`
- `LICENSING-ARCHITECTURE.md`
- `ENTERPRISE-ARCHITECTURE.md`
- `BILLING-ARCHITECTURE.md`
- `SUBSCRIPTION-ENTITLEMENTS.md`
- `DEPLOYMENT-GUIDE.md`
- `CROSS-PLATFORM-STANDARD.md`
- `RELEASE-WORKFLOW.md`

### Routes missing from this backend despite client or contract references
- `GET /healthz`
- `POST /v1/recordings/upload-grants`
- `POST /v1/recordings/{id}/process`
- Any organization, membership, licensing, entitlement, activation, billing, or ownership admin route

### Handoff location
- Latest handoff: `/Users/matt/Ari-Handoffs/FREEBUFF-HANDOFF.md`
- Archive directory: `/Users/matt/Ari-Handoffs/archive/`
- No prior handoff existed at the start of this session, so no archive copy was needed.

---

**End of handoff.**
