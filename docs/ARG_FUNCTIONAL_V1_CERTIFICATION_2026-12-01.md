# ARG Functional v1 Certification Reconciliation — 2026-12-01

Status: BOUNDED COMPANION / PERSISTENCE PATH CI-VERIFIED; FULL CERTIFICATION IN PROGRESS
Authority: Original ARG ecosystem only
Canonical continuity repository: Kelziejordan/ArgAtlas
Runtime repository: Kelziejordan/Arg
Scope: evidence reconciliation and bounded v1 certification; no architecture expansion, merge, deployment, production mutation, or paid provider call

## 1. Exact source state

- ARG repository: `Kelziejordan/Arg`
- Main baseline: `9158fdec5f7cad33727b443dcb110ed958b8ab6f`
- Current implementation branch: `work/arg-functional-v1-persistence-001`
- Current exact branch head: `651932b429fc5b16e79ae2445e8d92cf1a4bf9c4`
- Draft PR: [#143 — ARG Functional v1 persistence integration](https://github.com/Kelziejordan/Arg/pull/143)
- PR state: OPEN / DRAFT / UNMERGED
- PR base: `main`
- ArgCore dependency: `@kelziejordan/argcore@1.0.0-argcore-008`
- ArgCore 008: FROZEN

The 2026-11-26 checkpoint remains an immutable historical record. This document supersedes its current-head and current-evidence statements only where this 2026-12-01 reconciliation explicitly updates them.

## 2. Exact-head CI evidence

All four workflows passed against exact head `651932b429fc5b16e79ae2445e8d92cf1a4bf9c4`:

| Workflow | Run | Result |
|---|---:|---|
| Arg Orchestration CI | [46575423616](https://github.com/Kelziejordan/Arg/actions/runs/46575423616) | SUCCESS |
| ArgOS Memory Lifecycle | [46575423602](https://github.com/Kelziejordan/Arg/actions/runs/46575423602) | SUCCESS |
| ArgOS Proof Spine | [46575423667](https://github.com/Kelziejordan/Arg/actions/runs/46575423667) | SUCCESS |
| Arg B1 Denial Boundary | [46575423709](https://github.com/Kelziejordan/Arg/actions/runs/46575423709) | SUCCESS |

The Memory Lifecycle workflow ran the complete `npm run test:all` regression suite successfully.

The Orchestration CI run completed both the orchestration job and PostgreSQL integration job successfully. The PostgreSQL integration job exercised:
- PostgreSQL TCS canonical execution identity, claims, transitions, recovery admission, contention, restart, mismatch rejection, and hash-chain validation.
- PostgreSQL Knowledge Vault hash chain, exactly-once observation identity, concurrent idempotency, fresh-process recovery, and fail-closed storage.
- Companion operator bootstrap through ARG orchestrator, ArgCore 008, PostgreSQL TCS and Knowledge Vault.
- Companion user UI through explicit approval, governed real Playwright action, PostgreSQL TCS and Knowledge Vault, replay rejection, and fresh-process evidence verification.

The Memory Lifecycle job also recorded:
- TCS -> ArgLearn -> durable Knowledge Vault -> validation -> governed promotion -> retrieval: PASS.
- Applicability gating, post-use confidence revision, durable reopen, and protected retention: PASS.
- Current planner shape observed without treating it as multi-step proof.
- Unsupported dependencies rejected before provider invocation.
- Ambiguous in-flight execution replay held as `BLOCKED_AMBIGUOUS_CONTINUITY`; workflow resume is not claimed.

## 3. Companion end-to-end acceptance matrix

| Capability | Evidence status | Boundary |
|---|---|---|
| User and operator Companion surfaces | CI-VERIFIED | Separate identities and routes |
| Phone-sized UI interaction | CI-VERIFIED | Playwright viewport 390x844; not a physical-device test |
| Submit intent and receive proposed plan | CI-VERIFIED | CI model provider is deterministic mock |
| Inspect exact proposed actions | CI-VERIFIED | Plan is displayed before approval |
| Explicit approval | CI-VERIFIED | Approval bound to principal, correlation, exact intent/task and expiry |
| Governor decision | CI-VERIFIED | Persisted before ArgCore admission |
| ArgCore 008 admission and grant lifecycle | CI-VERIFIED | Existing frozen dependency |
| Pre-provider checkpoint | CI-VERIFIED | Durable checkpoint is awaited; failure blocks provider invocation |
| Real browser actuation | CI-VERIFIED | Playwright Chromium; `synthetic: false`; bounded Selenium test page |
| Observation and validation | CI-VERIFIED | Verified result and browser evidence recorded |
| Durable TCS | CI-VERIFIED | PostgreSQL journal/hash-chain validation |
| Durable Knowledge Vault | CI-VERIFIED | Derived observation and provenance refs |
| Fresh-process evidence retrieval | CI-VERIFIED | Separate process reopens PostgreSQL and verifies records |
| Replay denial | CI-VERIFIED | Consumed approval and existing execution cannot be replayed |
| Cross-process recovery admission contention | CI-VERIFIED | Two independent processes; one claim accepted, competitor blocked |
| Ambiguous external-effect recovery | SAFE HOLD VERIFIED | Duplicate replay is blocked; automatic resume is not implemented |

The real Companion PostgreSQL E2E test used a 390x844 Playwright viewport, ran both operator and user surfaces, and recorded a 12-event durable lifecycle including proposal, approval, Governor decision, execution intent, start checkpoint, ArgCore admission/grant lifecycle, execution outcome and verified result.

### Retained exact-head artifacts

From Orchestration CI run `46575423616`:

- Companion PostgreSQL evidence: artifact ID `15452278552`, 214,061 bytes, SHA-256 `aa2c643fc34e4d22e53091aaef3837dd2795f30e8f65f39649c6bdf5b04918f4`.
- DigitalHands evidence: artifact ID `15451967449`, 49,575 bytes, SHA-256 `317806890dda9533f9364b0aff99145f70b9abc50765f3bf3695c68e5ba822c1`.
- Both artifacts were unexpired at reconciliation and expire 2026-12-31.

## 4. Runtime capabilities and explicit limits

### Connected and verified at the bounded v1 path

- Companion routes call the existing ARG orchestrator.
- The user browser path persists a Governor decision before ArgCore admission.
- The orchestrator persists execution intent and awaits the durable grant-bound pre-provider checkpoint before provider invocation.
- ArgCore 008 admission/grant events are bridged into TCS.
- The browser outcome is observed and validated.
- TCS remains authoritative execution history; Knowledge Vault stores derived memory with references to authoritative TCS records.
- Restart reconciliation can derive a missing Vault observation from a completed TCS outcome without repeating the external action.
- A previously verified dependency can be checked by exact task, execution, correlation, principal and action identity; a subsequent dependent task can run after the prerequisite has been durably verified and the process has restarted.

### Not proven / not implemented

- General automatic multi-node DAG scheduling is not implemented. The planner currently creates a one-node execution graph. Existing dependency support verifies already-completed prerequisites; it is not a dependency scheduler.
- In-flight workflow resume is not implemented. After an ambiguous external effect, durable intent prevents replay and the system holds fail-closed. There is no orchestrator-level resume entry point or persisted task-lifecycle restore entry point.
- Remote-provider exactly-once effects are not proven.
- The Companion planning-provider call is not wired to the economic preflight gate. Economic preflight is tested at the execution-core boundary, but no live provider call was made. Live provider use remains unauthorized while spending is frozen.
- The CI model provider is mocked. This proves the governed workflow boundary, not live LLM planning quality or provider portability.
- Generic `api/execute.js` remains intentionally disabled with HTTP 503 and `providerInvoked: false`; the governed Companion routes are the tested execution path.
- Physical-device acceptance on the operator's phone has not been performed. A 390x844 browser viewport is not a physical-device test.
- Production database role/grant/RLS compatibility, production migration, production deployment and production behavior remain NOT VERIFIED / NOT AUTHORIZED.
- Independent second-AI cross-audit remains outstanding. PR #143 has no submitted GitHub reviews or review threads.

## 5. PR #144 — Development Orchestrator reconciliation

- Repository: `Kelziejordan/Arg`
- Draft PR: [#144 — Governed multi-agent engineering verification loop v1](https://github.com/Kelziejordan/Arg/pull/144)
- Exact head after test-harness repair: `244616ac7d8fe1df48018a61ae1c232ca3f68a5f`
- Orchestration CI [run 46593666075](https://github.com/Kelziejordan/Arg/actions/runs/46593666075): SUCCESS.
- Memory Lifecycle [run 46593666066](https://github.com/Kelziejordan/Arg/actions/runs/46593666066): SUCCESS.

The original failure was a defective `assert.throws()` test assertion; it was corrected without changing the coordinator implementation.

Code inspection still found acceptance blockers:
- Missing implementer/reviewer `providerId` values are accepted; identity inequality is enforced only when both are supplied.
- Missing reviewer `findings` defaults to an empty list and can be treated as a clean review.
- Real GitHub repository, independent reviewer-provider, and durable TCS adapters are not implemented.
- No live reviewer or repository repair was exercised.
- No submitted PR review exists.

Disposition: CI-VERIFIED injected-adapter coordinator contract only. Development Orchestrator expansion remains DEFERRED. PR #144 remains draft and unmerged.

## 6. ARG-X — separate experimental system; no claim merged into ARG

Canonical experimental repositories:
- `ARG-Experimental/ARG-X`
- `ARG-Experimental/ArgCore-X`
- `ARG-Experimental/ArgAtlas-X`
- `ARG-Experimental/ArgLearn-X`

ARG-X governed evidence bridge:
- Branch: `experiment/governed-evidence-bridge-v1`
- Exact code/test commit: `56b3130ea50e87ddf6142f4717090b41a4b290d8`
- Draft PR: [ARG-X #1](https://github.com/ARG-Experimental/ARG-X/pull/1)
- CI run [44797812725](https://github.com/ARG-Experimental/ARG-X/actions/runs/44797812725): SUCCESS.
- 30 tests discovered; 29 passed, 0 failed, 1 live integration test skipped.
- A01, A16 and A17 remain open/partial in the canonical evidence matrix.
- The skipped live integration harness requires the separate ArgCore-X checkout/runtime path; live ArgCore-X journal -> ARG-X ledger integration is NOT RUN.

ARG-X Companion:
- PR #4 preserves the original ARG Companion PR #140 source under an isolated import boundary; it does not provide an executable ARG-X Companion.
- PR #5 adds only the ARG-X Companion functional v1 integration contract. Its own description explicitly states implementation and E2E tests remain future gates.
- PR #2/#3/#4/#5 remain draft/unmerged.
- Therefore no completed end-to-end ARG-X Companion/governed orchestration has been independently demonstrated.

ArgCore-X Governor runtime and recovery-resume work have prior exact-commit CI evidence, but local Termux verification remains outstanding in the current ArgAtlas-X handoff. That evidence does not close the skipped ARG-X live integration harness.

ARG-X remains separate. No ARG-X completion claim is promoted into original ARG status.

## 7. Certification disposition

- IMPLEMENTED: bounded ARG Functional v1 Companion/governance/persistence path.
- TESTED: yes, at the committed CI test boundaries.
- CI-VERIFIED: yes, exact head `651932b429fc5b16e79ae2445e8d92cf1a4bf9c4`.
- RETAINED EVIDENCE: yes, exact-head CI artifacts and hashes recorded above.
- MERGED: no.
- DEPLOYED: no.
- PROVEN IN PRODUCTION: no.
- FULL CANONICAL LIFECYCLE: NOT PROVEN.
- GENERAL MULTI-NODE SCHEDULING: NOT IMPLEMENTED.
- IN-FLIGHT WORKFLOW RESUME: NOT IMPLEMENTED.
- PHYSICAL PHONE ACCEPTANCE: NOT RUN.
- INDEPENDENT SECOND-AI AUDIT: OUTSTANDING.

Certification outcome: the bounded Companion-to-Governor-to-ArgCore-008-to-Playwright-to-PostgreSQL-TCS/Knowledge-Vault path is CI-VERIFIED. Full ARG Functional v1 certification remains IN PROGRESS until the independent cross-audit and remaining accepted v1 gates are closed. Production readiness is a separate authorization and proof boundary.

## 8. Frozen boundaries and next gate

FREEZE:
- ArgCore 008 and accepted ARG architecture.
- Production, Vercel configuration/deployment, and production database.
- Spending and paid provider calls.
- ARG-X separation.

Do not add a new scheduler, workflow-resume engine, microservices, Kafka, Kubernetes, or another orchestrator to close a proof gap. First establish whether those capabilities are actually in the accepted ARG Functional v1 scope. If they are, define a separate bounded change and acceptance matrix before implementation.

Next gate:
1. Obtain an independent second-AI cross-audit of PR #143 exact head `651932b429fc5b16e79ae2445e8d92cf1a4bf9c4`.
2. Resolve only evidence-backed findings within the existing approved scope.
3. Perform physical phone acceptance only through an explicitly authorized non-production path; do not deploy or activate Preview as part of this record.
4. Decide whether general DAG scheduling and in-flight workflow resume are v1 requirements or separately deferred capabilities.
5. Re-run exact-head CI after any source change.
6. Keep PR #143 draft/unmerged until review and explicit operator merge authorization.

No merge, deployment, production database mutation, credential use, paid provider call, or ARG-X integration occurred during this reconciliation.


## 9. PR portfolio reconciliation

The complete current open-PR inventory, closed/superseded lineage, exact-head evidence, blockers, utility dispositions, and deployment-containment findings are recorded in [ARG PR Portfolio Reconciliation — 2026-12-01](./ARG_PR_PORTFOLIO_RECONCILIATION_2026-12-01.md). The register covers Arg, ArgCore, ArgLearn, and ArgAtlas. ARG-X remains a separately governed and deferred workspace. Inventory reconciliation does not mean every PR is accepted, merged, or production-ready.
