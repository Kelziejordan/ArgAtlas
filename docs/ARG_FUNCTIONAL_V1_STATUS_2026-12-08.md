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
