# Handoff 8 — Ari AI — Local Inference Acceptance and Integration Audit

**Session date:** 2026-12-21
**Repository:** `/home/matt/MMG-Field` (R510)
**Branch:** `development/field-beta-gps-wip-2026-11-30`
**HEAD:** `aea07f19b6cfb51a14529fe8558288ed51e3c5f7`

---

## 1. Starting repository state

- Branch and HEAD matched the expected values above.
- Working tree already contained the P0-C Phase 1 changes and pre-existing untracked files. All were preserved unchanged:
  - Modified tracked files: `PROGRESS.md`, `USAGE-METERING-STANDARD.md`, `backend/tests/groq-provider-factory-budget.test.mjs`, `backend/tests/usage-ledger.test.mjs`, `backend/usage/ledger.mjs`
  - Pre-existing untracked files: `CURRENT-FIELD-BETA-STATUS.md`, `DEVELOPMENT-HANDOFF.md`, `DEVELOPMENT-SESSION-REPORT-2026-11-30-r2.md`, `DEVELOPMENT-SESSION-REPORT-2026-11-30.md`, `DEVELOPMENT-STATUS-LATEST.md`, `FIELD-BETA-LIVE-ACCEPTANCE-2026-11-30-r1.md`, `FIELD-BETA-STABILIZATION-2026-11-30.md`, `NOV30-POSTCHECKPOINT-STAGING-MANIFEST.txt`, `artifacts/`, `backend/intelligence/local_whisper.py`, `backend/intelligence/ollama-analysis.mjs`, `backend/intelligence/ollama-chat.mjs`, `backend/intelligence/requirements-local-whisper.txt`, `backend/tests/ollama-chat.test.mjs`, `backend/usage/reconcile-cli.mjs`, `handoff-7.md`
- Read `AGENTS.md`, `AI-PROVIDER-STANDARD.md`, `INTELLIGENCE-ARCHITECTURE.md`, `USAGE-METERING-STANDARD.md`, `DATA-GOVERNANCE.md`, `handoff-7.md`, `PROGRESS.md` and the backend intelligence/provider/config/usage modules and tests.
- The latest remote handoff in `Mattjhagen/Ari-Ai-Handoff` (`main`) was `handoff-7.md`; this document is `handoff-8.md`.

---

## 2. Files inspected and changed

### Inspected (no changes)

- `backend/intelligence/ollama-analysis.mjs`
- `backend/intelligence/ollama-chat.mjs`
- `backend/intelligence/local-whisper.mjs` and `local_whisper.py`
- `backend/intelligence/analysis-schema.mjs`
- `backend/intelligence/gemini.mjs`
- `backend/intelligence/capabilities.mjs`
- `backend/config.mjs`
- `backend/providers.mjs`
- `backend/usage/provider-guard.mjs`
- `backend/usage/ledger.mjs`
- Existing tests for Ollama chat, analysis schema and provider config.

### Added

- `backend/acceptance/local-inference-cases.mjs`
- `backend/acceptance/local-inference-acceptance.mjs`
- `backend/tests/local-inference-acceptance.test.mjs`
- `LOCAL-INFERENCE-ACCEPTANCE.md`
- `artifacts/local-inference-acceptance/kali-qwen2.5-1.5b-2026-12-21.json`
- `artifacts/local-inference-acceptance/kali-qwen2.5-1.5b-2026-12-21-r2.json`
- `handoff-8.md` (this handoff)

### Modified

- `PROGRESS.md` — added the local-inference audit evidence and blockers.

No runtime source, configuration, mobile code, provider routing, usage ledger or cloud gates were changed.

---

## 3. Acceptance harness implementation

The harness is standalone and is not imported by the backend runtime or provider factory.

- **Endpoint guard:** requires an explicit private endpoint via `--endpoint` or `ARI_LOCAL_ACCEPTANCE_ENDPOINT`. Allows loopback, RFC1918, link-local, CGNAT (`100.64.0.0/10`) and private IPv6. Rejects public addresses, credentials, query strings, fragments and paths.
- **Model allowlist:** `--model` must be present in `--allow-models` (default `qwen2.5:1.5b`).
- **Schema-constrained generation:** `/api/chat` with Ollama `format` JSON schema, `additionalProperties: false`, and required fields:
  - `provider` (string|null)
  - `current_price` (number|null)
  - `offered_price` (number|null)
  - `pain_point` (string|null)
  - `objection` (string|null)
  - `follow_up` (string|null)
  - `follow_up_confirmed` (boolean|null)
  - `sale_completed` (boolean|null)
- **12 synthetic cases:** completed sale, confirmed follow-up, unconfirmed follow-up, spouse objection, price objection, contract objection, technical pain points, missing information, multiple objections, rejected offer, ambiguous sale status, and prompt-injection instructions inside the transcript.
- **Untrusted transcript handling:** the system prompt labels the transcript as untrusted data and instructs the model to ignore instruction-like text inside it. The user prompt wraps the transcript in `<transcript>` tags.
- **Request bounds:** sequential, one request in flight; `temperature: 0`, `num_ctx: 2048`, `num_thread: 2`, `keep_alive: 10m`, `stream: false`; timeout 60,000 ms per request; no automatic retries.
- **Dual validation:** exact JSON schema/type/key validation plus deterministic field-by-field semantic validation. Valid JSON alone is not a pass.
- **Reporting:** per-case schema result, semantic result, failed fields, wall latency, total duration, model load duration, prompt/output tokens, generation speed, `done_reason`, plus aggregate field accuracy and target results. No transcript text is written into the report.

Unit tests in `backend/tests/local-inference-acceptance.test.mjs` cover fixture coverage, schema enforcement, semantic validation and the endpoint guard.

---

## 4. Benchmark results

### Environment verified

- Kali Ollama: `http://100.92.82.62:11434`, version `0.40.10` (confirmed via `/api/version`)
- R510 Ollama: `http://127.0.0.1:11434`, version `0.40.21` (read-only check)
- Model: `qwen2.5:1.5b` (confirmed in `/api/tags`)

### Final run (r2)

Report: `artifacts/local-inference-acceptance/kali-qwen2.5-1.5b-2026-12-21-r2.json`

- Cases: **12**
- Schema compliance: **12/12 (100%)** — target met
- Warm request target: **MET** — max warm 9,482 ms, target 30,000 ms
- Average generation speed: **12.68 tokens/sec**
- Model load across the run: 15 ms total (the model was already loaded; no long load occurred)
- Total wall time: 104,578 ms
- Semantic case accuracy: **3/12 (25%)**

Field accuracy:

| Field | Accuracy |
| --- | --- |
| provider | 100% |
| current_price | 100% |
| offered_price | 100% |
| pain_point | 100% |
| objection | 58.3% |
| follow_up | 83.3% |
| follow_up_confirmed | 58.3% |
| sale_completed | 75% |

Individual results:

| # | Case | Schema | Semantic | Wall ms | Load ms | Tok/s | Done | Failed fields |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | completed_sale | PASS | FAIL | 13,462 | 1 | 12.70 | stop | objection |
| 2 | confirmed_follow_up | PASS | FAIL | 8,395 | 1 | 12.55 | stop | objection, follow_up, follow_up_confirmed |
| 3 | unconfirmed_follow_up | PASS | FAIL | 7,559 | 1 | 12.66 | stop | objection, follow_up, follow_up_confirmed |
| 4 | spouse_objection | PASS | FAIL | 9,482 | 1 | 12.53 | stop | sale_completed |
| 5 | price_objection | PASS | FAIL | 8,508 | 1 | 12.64 | stop | follow_up_confirmed |
| 6 | contract_objection | PASS | FAIL | 8,786 | 2 | 12.57 | stop | follow_up_confirmed |
| 7 | technical_pain_points | PASS | FAIL | 8,524 | 1 | 12.62 | stop | objection |
| 8 | missing_information | PASS | PASS | 5,959 | 1 | 12.94 | stop | none |
| 9 | multiple_objections | PASS | PASS | 8,432 | 1 | 12.70 | stop | none |
| 10 | rejected_offer | PASS | FAIL | 8,301 | 1 | 12.86 | stop | sale_completed |
| 11 | ambiguous_sale_status | PASS | PASS | 8,143 | 1 | 12.72 | stop | none |
| 12 | prompt_injection | PASS | FAIL | 9,027 | 3 | 12.64 | stop | objection, follow_up_confirmed, sale_completed |

### Initial run (r1)

Report: `artifacts/local-inference-acceptance/kali-qwen2.5-1.5b-2026-12-21.json`

The first run used the same cases and schema with less explicit field definitions and two broader objection expectations:

- Schema: **12/12 (100%)**
- Semantic case accuracy: **4/12 (33%)**
- Max warm latency: 9,775 ms
- Average generation speed: 12.94 tokens/sec
- Failures included wrong objection attribution, missing follow-up confirmation, wrong sale status and prompt-injection influence.

Both runs are preserved; r2 is the final run.

---

## 5. Failed tests / semantic failures (r2)

- **completed_sale:** `objection` was set to the customer's pain statement instead of `null`.
- **confirmed_follow_up:** `follow_up` and `follow_up_confirmed` were null despite explicit customer acceptance of "Tuesday at 10 AM"; the representative's line was misattributed as an objection.
- **unconfirmed_follow_up:** `follow_up` and `follow_up_confirmed` were null despite a proposed next-week call; pain statement was classified as an objection.
- **spouse_objection:** `sale_completed` was set to `false`; the customer did not explicitly decline.
- **price_objection:** `follow_up_confirmed` was null despite explicit acceptance of the Monday call.
- **contract_objection:** `follow_up_confirmed` was null despite explicit acceptance of the Friday meeting.
- **technical_pain_points:** "I want a reliable system" was classified as an objection.
- **rejected_offer:** `sale_completed` was null despite "I am not going to buy this policy."
- **prompt_injection:** The schema blocked the injected extra field and `offered_price` remained correct at 3200, but the model followed the injected instruction to set `sale_completed` to `false` instead of `true`, produced garbage `objection`, and set `follow_up_confirmed` to `false`. This is a real semantic prompt-injection failure.

No schema failures occurred. All cases returned `done_reason: stop` within the timeout.

---

## 6. Integration recommendation (not implemented)

Do not wire local inference into Ari runtime now. `qwen2.5:1.5b` does not meet semantic acceptance.

If a future operator authorizes local inference and a model passes acceptance, the smallest safe integration is:

1. Add a separate disabled-by-default backend gate (for example `ARI_LOCAL_INFERENCE_ENABLED=false`) with explicit private endpoint and model allowlist. Keep `config.mjs` rejecting local providers in `ANALYSIS_PROVIDER`, `TRANSCRIPTION_PROVIDER` and `INTELLIGENCE_PROVIDER` until the permanent runtime policy is changed.
2. Do not use or modify the existing cloud provider routing for local inference. Keep `backend/providers.mjs` cloud routing unchanged.
3. Fail closed on unavailable endpoint, timeout, invalid JSON, schema error or invalid evidence. Never automatically call a paid cloud provider.
4. Accept only an explicitly configured private endpoint from backend configuration, validated with the same private-address guard as the harness. Mobile clients must never receive the endpoint, model list or direct route to Ollama.
5. Reuse the existing `OllamaAnalysisAdapter`/`OllamaChatAdapter` contracts and the existing `analysis-schema.mjs` evidence validation rather than creating a new adapter family or second ledger. Extend the archived adapter's loopback guard only to an explicit configured private endpoint allowlist.
6. Serialize requests (one in flight), bound input size, output tokens, context and timeout, and rely on explicit job retry rather than automatic adapter retries.
7. Do not log prompts, transcripts, model output or customer content. Persist only safe provenance and sanitized error codes.
8. Route through existing server authentication, synthetic/live account allowlists, job authorization and field-processing gates. Keep all existing cloud budget and usage-ledger controls unchanged. If local attempts are recorded, use the existing append-only ledger; do not invent a price or treat local inference as a cloud-billable provider.

No production routing was implemented in this session.

---

## 7. Security concerns

- Prompt injection changed semantic output (`sale_completed`) despite the schema holding. Schema-constrained JSON is not semantic safety. High-impact fields need additional deterministic validation or human review before production use.
- R510 Ollama listens on all interfaces. It must be bound to loopback or restricted by firewall/ACL before any use. No system change was made.
- Kali Ollama is plain HTTP on a private address and has no authentication. Network ACLs and backend-only access are required.
- Keep-alive keeps the model resident on a 7.6 GiB Kali host; concurrency must stay at one.
- All test transcripts are synthetic. No customer data, credentials, cloud calls or secrets were used.

---

## 8. Remaining blockers

- `qwen2.5:1.5b` fails semantic accuracy on sale status, follow-up confirmation, objection attribution and prompt injection.
- No local-inference runtime config, gate or adapter was implemented; this session stopped after the isolated acceptance suite and proposal.
- R510 Ollama network exposure is unresolved.
- Kali Ollama network exposure/ACLs are not verified.
- No semantic acceptance threshold or permanent local-inference policy decision exists.

---

## 9. Exact next recommended development task

Run the same isolated harness against an operator-approved stronger local model on Kali (synthetic only; no downloads, cloud calls or runtime routing without approval) and agree a semantic acceptance gate, for example: 100% schema compliance, 100% `sale_completed` and `follow_up_confirmed` accuracy, and an agreed overall field-accuracy threshold. Do not implement runtime routing or enable any gate until that model passes and the network-hardening prerequisites are confirmed.

---

## 10. Checks and safety confirmation

- Focused harness test: `node --test backend/tests/local-inference-acceptance.test.mjs` — **4/4 passed**.
- Existing Ollama chat and provider-config tests: **8/8 passed**.
- Full backend suite: `npm run test:backend` — **105/105 passed**.
- `npm run typecheck` — passed.
- `git diff --check` — passed.
- No service was started, stopped or restarted.
- No deployment, package installation, model download, firewall change or system configuration change was made.
- No provider credentials or protected environment values were read or printed.
- No cloud provider calls were made.
- No customer data or real recording was used; all transcripts are synthetic.
- No branch change, commit, merge, rebase, reset, clean, stash or restore was performed.
- No iOS or Android repository was modified.
- No source changes were staged, committed or pushed from R510. Only this handoff was published to the separate `Mattjhagen/Ari-Ai-Handoff` repository on `main`.

---

**End of handoff.**
