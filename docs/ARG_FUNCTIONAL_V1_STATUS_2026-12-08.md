# ARG Functional v1 — Current Status — 2026-12-08

Date: 2026-12-08
Status: IN PROGRESS — EXACT-HEAD CI VERIFIED; INDEPENDENT REVIEW PENDING

## Candidate identity

- Runtime repository: Kelziejordan/Arg
- PR #143: https://github.com/Kelziejordan/Arg/pull/143
- State: OPEN / DRAFT / UNMERGED
- Branch: work/arg-functional-v1-persistence-001
- Base: main at d9e7525e43335d83c752eac614fe48d7a8863faf
- Exact head: 10200da23b5fc2a67d85df0c018459e8f5efb226

## Exact-head CI

All four required workflows passed on 2026-12-08 against the exact head above:

- Arg Orchestration CI — 48122965830 — SUCCESS; orchestration and PostgreSQL integration jobs passed.
- ArgOS Memory Lifecycle — 48122965912 — SUCCESS.
- ArgOS Proof Spine — 48122966094 — SUCCESS.
- Arg B1 Denial Boundary — 48122966020 — SUCCESS.

The full-suite logs explicitly show the production-like Companion economic-denial handler test passing. It verifies denial before provider adapter initialization, HTTP 503, denial TCS event append through an injected test fixture, zero provider factory calls, and zero provider execution calls. The PostgreSQL integration job passed the TCS and Knowledge Vault persistence suites, including fresh-process recovery and fail-closed behavior.

## Implemented / tested boundaries

- PostgreSQL TCS and Knowledge Vault integration with fresh-process/restart and replay tests.
- Canonical execution identity and durable single-use recovery admission with PostgreSQL concurrency/restart/mismatch coverage.
- Companion Governor, principal/approval boundaries, durable pre-provider checkpoint and governed browser workflow at tested scope.
- Fail-closed ambiguous external-effect handling.
- Positive-cost Companion planning requests are denied while paid execution is disabled, before provider adapter initialization, regardless of a positive spend cap.
- Playwright main-frame navigation is constrained to approved HTTPS origins, including redirects and clicked links.
- Orchestration cancellation propagates through Companion and DigitalHands to close the active browser page.
- Execution-time runtime/environment provenance is persisted in TCS intent. Recovery uses this durable provenance; legacy records without it are quarantined rather than attributed to the current runtime.
- Both clean-runner Arg Orchestration CI jobs configure read-only private ArgLearn access before npm ci.

## Functional v1 recovery scope

Automatic recovery/resume is explicitly EXCLUDED from Functional v1. Ambiguous external effects remain fail-closed; no automatic replay or retry is authorized when the remote outcome is uncertain. Existing recovery-admission code is not represented as an operational recovery supervisor or trusted automatic resume path.

## Remaining acceptance gates

- Fresh independent Codex review: requested on PR #143 against exact head 10200da23b5fc2a67d85df0c018459e8f5efb226; pending.
- Physical-device acceptance: NOT PROVEN; 390x844 Playwright evidence is browser emulation.
- Production DB grants/RLS, production migration, deployment, live provider behavior and production operation: NOT VERIFIED / NOT AUTHORIZED.
- Final acceptance register and exact-commit certification: OPEN.

## Protected scope

ArgCore 008 and accepted architecture remain frozen. Production, deployments, production DB changes, paid provider calls, spending and live economic operations remain frozen/not authorized. ARG-X remains a separate experimental ecosystem and deferred. PR #143 remains draft/unmerged. No merge or deployment is authorized.

## Disposition

SHIP verified bounded implementation and exact-head CI evidence. FREEZE accepted boundaries. PROVE remaining criteria. Overall status: IN PROGRESS — ARG Functional v1 closure.


## Runtime identity proof update — 2026-12-14

Status: RUNTIME-PROVEN FOR CANONICAL EXECUTION IDENTITY; ARG FUNCTIONAL V1 REMAINS IN PROGRESS.

### Candidate and exact-head CI

- ARG PR #143 remains OPEN / DRAFT / UNMERGED: https://github.com/Kelziejordan/Arg/pull/143
- Live GitHub PR head: `00f35238133e1af817fdf5c0a94bbe96c3ae4aa3`.
- The PR description contains an older documentation checkpoint reference (`c9c123a3bf96eee828471016c54c42c14e9308a7`); live PR metadata identifies `00f35238133e1af817fdf5c0a94bbe96c3ae4aa3` as the current head. Use live GitHub head metadata for current candidate identity.
- All four required pull_request workflows completed SUCCESS on exact head `00f35238133e1af817fdf5c0a94bbe96c3ae4aa3`:
  - Arg B1 Denial Boundary — run 49172328270.
  - ArgOS Memory Lifecycle — run 49172328281.
  - ArgOS Proof Spine — run 49172328305.
  - Arg Orchestration CI — run 49172328284; orchestration and PostgreSQL integration jobs succeeded.
- Combined commit status reports Vercel SUCCESS. This is not Production deployment or physical-device acceptance.

### Fresh authenticated Operator Companion runtime evidence

Evidence source: operator-uploaded `ARG Operator Companion results 2.txt`, retained in the ChatGPT conversation as evidence reference `turn466file0`.

- Correlation ID: `048c849a-1057-4620-9e6d-14b514fe5bb9`.
- Task ID: `arg-bootstrap-27208dd8-7473-4912-89c2-eb04039da3b5`.
- Canonical execution ID: `99cc3df60c06d73b77aa937c529337c7`.
- Governor decision: `21cfa8aa-9ac7-4f71-9d38-deb70603ca25`.
- Runtime version: `00f35238133e1af817fdf5c0a94bbe96c3ae4aa3`.
- TCS principal: `argos-companion-operator-phone-acceptance-2026-11-10`.
- TCS sequence range: 208–218 (11 records).
- Provider: `arg-bootstrap-local-proof`; deterministic local proof adapter only.
- Terminal state: `COMPLETED`; `externalEffects:false`; no external provider or service was called.
- All seven reported verification checks were true.
- The four lifecycle records all carry the same canonical execution ID:
  - `EXECUTION_INTENT`, sequence 211.
  - `ARG_EXECUTION_START_CHECKPOINT`, sequence 212.
  - `EXECUTION_OUTCOME`, sequence 217.
  - `VERIFIED_RESULT`, sequence 218.
- This fresh authenticated Preview execution closes the specific checkpoint/outcome execution-identity propagation proof gap on the current code commit. It does not certify all Functional v1 criteria.
- Earlier historical run, sequences 165–175, had a checkpoint identity mismatch. Preserve that historical record; do not rewrite it. The new run demonstrates the repair on the later runtime.

### Remaining review and acceptance gates

- Independent Codex review finding P2 remains outstanding on reviewed runtime checkpoint `9dff57e4b298d93584c6173c7722a865d831e77a`: `src/orchestration/learning-enabled-orchestrator.js` reads `result.summary?.latencyMs`, but the normal orchestrator summary does not expose that field. Measured latency is available from provider results or `observation.performance`. The current live PR head still contains the null-fallback expression; no repair is claimed.
- All nine inline review threads currently returned for PR #143 are resolved. The measured-latency finding is a separate review comment, not an unresolved inline thread; it remains open as a review finding until repaired and re-reviewed.
- Physical-device acceptance remains NOT PROVEN as a formal acceptance record. The authenticated Companion workflow was performed through the phone, but this runtime evidence alone does not establish that every required phone UX/acceptance criterion was completed.
- Final user acceptance and separate merge authorization remain outstanding.
- Automatic recovery/resume remains excluded from Functional v1. Ambiguous external effects remain fail-closed; no automatic replay is authorized.
- Production database grants/RLS, Production migration/deployment, paid-provider behavior and real economic results remain NOT VERIFIED / NOT AUTHORIZED.

### Current disposition

IMPLEMENTED: canonical execution identity propagation across the pre-provider checkpoint and governed outcome.
CI-VERIFIED: all four required workflows on exact head `00f35238133e1af817fdf5c0a94bbe96c3ae4aa3`.
RUNTIME-PROVEN: fresh authenticated Preview execution confirms identical execution IDs across intent, checkpoint, outcome and verified result.
FROZEN: ArgCore 008, accepted architecture, Production and spending.
UNCHANGED: PR #143 remains OPEN / DRAFT / UNMERGED.
IN PROGRESS: measured-provider-latency review repair, formal physical-device acceptance, final acceptance register and certification.

SHIP the identity repair and its evidence. FREEZE accepted architecture and protected boundaries. PROVE the remaining Functional v1 criteria. EXPAND is not authorized.


## Physical-device acceptance evidence and new review finding — 2026-12-14

### Phone acceptance evidence (partial pass)

Operator supplied a screenshot from the physical Android phone showing the ARG Operator Companion Preview.

Observed in the screenshot:
- Operator Companion page rendered in the mobile browser.
- Operator service displayed: "Operator service ready. Enter the dedicated operator access key."
- Operator access key field was populated and masked; no credential value is recorded.
- Quick ARG connection check completed and displayed: "Retrieved 11 TCS records."
- Inspect saved evidence completed for correlation ID `048c849a-1057-4620-9e6d-14b514fe5bb9` and displayed execution ID `99cc3df60c06d73b77aa937c529337c7`, task ID `arg-bootstrap-27208dd8-7473-4912-89c2-eb04039da3b5`, principal `argos-companion-operator-phone-acceptance-2026-11-10`, Governor decision `21cfa8aa-9ac7-4f71-9d38-deb70603ca25`, and terminal state `COMPLETED`.
- The screenshot shows the separate Operator status panel as "Not connected" despite successful service readiness and TCS retrieval. Treat this as an unresolved status-indicator/acceptance discrepancy until its semantics are confirmed. Do not infer that evidence retrieval failed; it visibly succeeded.

Disposition: physical-device UI and read-only evidence retrieval are DEMONSTRATED. Full physical-device acceptance is PARTIAL / NOT YET CLOSED because the status indicator discrepancy and remaining acceptance criteria require reconciliation. Screenshot is retained in the December 14 conversation evidence; no access key is recorded.

### New independent review finding on exact PR #143 head

Codex completed its review of `ec8a5d6f3d3e0c1e3323612b96cb7a1969dd0f23` and reported a new P2 in `api/conversation.js` around line 182: the 52-second abort timer signals cancellation but does not necessarily interrupt awaited PostgreSQL TCS or Knowledge Vault operations. The storage adapters configure connection timeouts but no query/statement timeout. A stalled storage await could therefore outlive the Companion lifecycle budget and be terminated by the platform before durable finalization.

Disposition: OPEN P2; not repaired or proven resolved. Must bound/cancel storage operations within the request budget, add regression coverage for a stalled storage operation, pass exact-head CI, and obtain independent re-review. Do not treat the measured-provider-latency P2 repair as closing this separate finding.

### Updated certification gate

- Canonical execution identity: RUNTIME-PROVEN on the December 14 authenticated Preview execution.
- Measured provider latency: repair IMPLEMENTED; independent Codex review on exact head completed, but review has an additional unresolved P2 (storage await deadline).
- Physical device: mobile rendering and read-only retrieval demonstrated; formal acceptance remains PARTIAL due to the "Not connected" status discrepancy and any remaining acceptance checklist items.
- PR #143: OPEN / DRAFT / UNMERGED; current reviewed head at time of this addendum: `ec8a5d6f3d3e0c1e3323612b96cb7a1969dd0f23`.
- No merge, Production change, paid call, spending, or architecture expansion authorized.
