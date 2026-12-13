# ARG Next Milestones — 2026-12-13

Status: ACTIVE SEQUENTIAL EXECUTION REGISTER

## Operator sequencing decision — 2026-12-05 (supersedes prior parallel-track order)

The active plan is one development repository at a time, with two sequential objectives:

1. **ARG Functional v1 persistence — ACTIVE / FIRST.** Finish the existing PR #143 implementation. Preserve accepted work; do not rebuild it. Complete exact-head evidence, preserve accepted work, implement and test the actual TCS-to-ArgCore 008 recovery-admission bridge, obtain independent review, and complete the agreed acceptance gate.
2. **ArgQuant integration — QUEUED / SECOND.** Start only after ARG Functional v1 persistence is accepted. Implement ArgQuant inside the original `Kelziejordan/Arg` ecosystem on a separate feature branch, using existing governance, economic controls, TCS and ArgLearn. Establish provenance/licensing before importing source.
3. **ARG-X — DEFERRED.** Keep the experimental ecosystem separate and untouched until both main ARG objectives are complete or priorities are explicitly changed.

No parallel development across repositories or unrelated tracks while these two objectives are active. Earlier M1–M6 material below is preserved as backlog and historical context; its previous parallel execution order is superseded by this decision.

ArgCore 008, accepted architecture, production, deployment and spending remain frozen. No protected merge, production mutation, deployment, paid provider use, cloud-spending expansion or real-money operation is authorized.

## Current PR #143 checkpoint — 2026-12-05 (post-repair)

- ARG main: `d9e7525e43335d83c752eac614fe48d7a8863faf`.
- PR #143 branch: `work/arg-functional-v1-persistence-001`.
- Exact head: `c62703350d3959a03050820c11c238f4fea9b388`.
- PR: OPEN / DRAFT / UNMERGED; 126 commits ahead, 0 behind; 61 changed files.
- All four required workflows passed on this exact head:
  - Orchestration CI — run `47592480771`.
  - Memory Lifecycle — run `47592480727`.
  - Proof Spine — run `47592480742`.
  - B1 Denial Boundary — run `47592480713`.
- Exact-head artifacts retained and unexpired:
  - Companion PostgreSQL: artifact `15963441676`, 213,170 bytes.
  - DigitalHands: artifact `15962869665`, 49,763 bytes.
  - Proof Spine: artifact `15963535753`, 1,245 bytes.
- No submitted GitHub reviews or inline review threads; independent second-AI review remains outstanding.
- ARG-side recovery-admission adapter is IMPLEMENTED / TESTED / CI-VERIFIED for binding actual TCS EXECUTION_INTENT identity and source-event IDs to frozen ArgCore 008 authorization and durable single-use TCS admission. Operational runtime invocation, authoritative interruption evidence, and binding to a persisted Governor decision/approval remain NOT PROVEN.
- The bridge persists ArgCore recovery provenance/integrity and denies synthetic, mismatched, missing-source, already-verified and replay attempts.
- Ambiguous external effects remain BLOCKED. The bridge returns no execution permission and never invokes a provider or automatic resume.
- ArgCore 008 and accepted architecture remain untouched. No merge, deployment, production mutation, provider call or spending occurred.

### Remaining acceptance boundaries

- Independent second-AI review and finding reconciliation.
- Confirm the agreed v1 resume boundary without broadening into a general DAG scheduler; ambiguous external outcomes remain blocked.
- The bridge consumes an explicitly supplied interrupted-lifecycle context; caller-side interruption truth remains an input boundary.
- Remote-provider exactly-once behavior, automatic in-flight resume, physical-device acceptance, Companion planning-provider economic preflight, production DB grants/RLS, production migration and deployment remain unproven / unauthorized.
- PR #114 file-level disposition remains unverified and should be reopened only if the independent review demonstrates a relevant overlap.

### Pre-review integration audit — 2026-12-06

Read-only inspection of the exact candidate found:
- The bridge module is imported by tests, but no call site was found in the inspected runtime entrypoints `api/arg-bootstrap.js`, `api/conversation.js`, `src/orchestration/orchestrator.js`, or `src/runtime/argcore-adapter.js`. Operational runtime recovery invocation is NOT PROVEN.
- `input.interruption.status` and `lifecyclePosition` are caller-supplied. The bridge constructs an in-memory RUNNING → INTERRUPTED ArgCore state using TCS source IDs; it does not verify a durable interruption/checkpoint event.
- `authority`, `policy`, and `budget` are caller-supplied. The bridge does not itself retrieve or verify a persisted Governor decision/approval as their source.
- The narrower actual TCS intent identity → ArgCore 008 authorization/admission binding passes tests and all four required workflows on `c62703350d3959a03050820c11c238f4fea9b388`. This is adapter-level evidence, not proof of a complete operational recovery path.
- Independent second-AI review remains outstanding. GitHub Copilot code review was identified as an option, but it consumes AI credits and may use GitHub Actions minutes; no review was requested while spending remains frozen.

## ArgQuant acceptance direction

- Preserve ArgQuant's existing capabilities; do not rebuild it.
- Verify source origin, exact version/commit, ownership and dependency licenses before importing implementation.
- Keep ArgQuant as an intelligence/domain layer; ARG Governor remains the sole execution authority.
- Route consequential work through existing economic controls and explicit approval.
- Persist decisions and outcomes through existing TCS; promote only verified learning through ArgLearn.
- First integration tests use deterministic fixtures only: no paid provider calls, external effects or real-money operations.

## Operating sequence

SHIP → FREEZE → PROVE → EXPAND.


Operating mode: EVIDENCE-DRIVEN ENGINEERING
Architecture: FROZEN
ArgCore 008: FROZEN
Production / deployment / spending: FROZEN

## Objective

Complete ARG Functional v1 certification through bounded, evidence-backed integration. Preserve accepted implementation. Do not restart, redesign or expand scope without a demonstrated need and explicit authorization.

## Execution lanes

- Track A — ARG Functional v1: primary engineering and certification track.
- Track B — Commercial proving ground: separate, paper-only delivery track.
- 7S Simulation: a bounded subsystem completion lane within Track A. Its isolated implementation can progress without claiming live autonomous repair.

Tracks may share verified foundations but must not share unverified state or destabilize one another.

## Ordered milestones

### M1 — Integrate and prove 7S Simulation v1

Current baseline:
- Standalone package `ARG_7S_Simulation_v1.zip`, SHA-256 `a8ec28596babfd2ed8e4862ae013e2f41e24c9f7401c3b2237a6f350f4cbe8f5`.
- Original strict TypeScript build and isolated tests: PASS, 9/9; archive remains unchanged.
- Active ARG integration candidate: PR [#145](https://github.com/Kelziejordan/Arg/pull/145), OPEN / DRAFT / UNMERGED.
- Branch: `feat/arg-7s-simulation-integration-v1`.
- Exact candidate head: `38a80496c3a617c86c828e492f6e20ab5c0d2775`; base: active ARG main `d9e7525e43335d83c752eac614fe48d7a8863faf`.
- ArgCore 008 and PostgreSQL TCS are consumed without modifying ArgCore or adding a migration.
- Actual fixture patch runs inside the ArgCore 008 governed executor; an inert fixture provider descriptor satisfies the request contract and is never invoked.
- Canonical PostgreSQL claim precedes execution; durable 7S stages and ArgCore lifecycle events are appended; failure restores the fixture baseline.
- Candidate-only lineage evidence is persisted in TCS. This is simulation evidence, not promotion of a live LEO node or stable lineage.
- Exact-head CI PASS:
  - Arg Orchestration CI run `47215815351` — both orchestration regression and PostgreSQL TCS jobs PASS; M1 adapter and PostgreSQL restart/replay steps PASS.
  - ArgOS Memory Lifecycle run `47215815328` — PASS.
  - ArgOS Proof Spine run `47215815610` — PASS.
  - Arg B1 Denial Boundary run `47215815272` — PASS.
- PostgreSQL M1 test verifies ordered stage history, terminal claim status, complete journal hash chain, fresh-process read and replay rejection.

Remaining work:
1. Obtain independent review of PR #145 at the exact head; disposition all findings with evidence.
2. Reconcile the active ARG adapter's candidate-only TCS evidence semantics against the M1 acceptance register; do not claim live LEO promotion.
3. Preserve the original standalone package and its 9/9 tests.
4. Keep historical ArgosEvolved route cleanup separate. The staged `simulate-7s-healing` route and direct VCE assignment in ValidationRun Test 6 are in the historical ArgosEvolved repository, not active ARG. They were not modified by PR #145 and are deferred as a separate scope decision.

Acceptance:
- Active ARG path: VCE detection → strict one-action ARRE proposal → ArgCore 008 admission → isolated fixture patch inside the governed executor → VCE revalidation → durable PostgreSQL TCS evidence → candidate-only lineage evidence.
- Original nine isolated tests remain intact; active ARG adapter tests and fresh-process PostgreSQL restart/replay proof pass.
- Denial, duplicate identity, TCS write failure before patch, TCS write failure after patch but before verification, and post-repair validation failure restore baseline and fail closed.
- Explicitly report SIMULATION; no live self-healing or stable-promotion claim.
- PR #145 independent review and acceptance remain outstanding before merge.
### M2 — Independent review and ARG Functional v1 certification

Current candidate:
- Arg PR #143, OPEN / DRAFT / UNMERGED.
- Exact head at last verified checkpoint: `651932b429fc5b16e79ae2445e8d92cf1a4bf9c4`.
- Four exact-head workflows passed: Orchestration CI, Memory Lifecycle, Proof Spine and B1 Denial Boundary.
- PR #114 contains a canonical execution identity helper byte-identical to the helper in #143; remaining recovery files/tests require file-level disposition.

Next work:
1. Reconcile #114 against #143 file by file; retain only non-duplicate behavior with evidence.
2. Bind recovery admission to the actual interrupted execution, action, principal, task and correlation identity.
3. Prove a single-use durable authorization record and reject synthetic, mismatched, stale and replayed identities.
4. Determine the exact v1 resume boundary from the accepted criteria; do not silently turn this into a general DAG scheduler.
5. Preserve ambiguous external effects as blocked unless authoritative evidence resolves them.

Acceptance:
- A real interrupted execution identity is required for recovery.
- Mismatched execution/action/principal/task/correlation is denied.
- Single-use durable admission is enforced across process restart.
- Ambiguous provider outcomes do not cause duplicate external effects.
- Exact-head CI and retained evidence pass.

### M3 — Paper-only commercial proving ground

Next work:
1. Obtain an independent second-AI/code review of the exact candidate head.
2. Reconcile each finding as valid / invalid / already-fixed / deferred with evidence.
3. Close the economic preflight gap so planning-provider calls cannot bypass the approved spending boundary; no paid calls while spending remains frozen.
4. Complete physical-device acceptance using the operator's phone, without confusing browser viewport simulation with device acceptance.
5. Reconcile remaining v1 component PRs and verify actual integration rather than aggregating isolated green tests.

Acceptance:
- Independent review identity, exact commit and review report retained.
- Every finding has a disposition and evidence.
- Agreed v1 acceptance criteria pass on one exact commit.
- Explicit exclusions remain documented.
- No production/deployment authorization is implied.

### M4 — Complete paper-trading lifecycle

Current candidate:
- Trading PR #18: OPEN / DRAFT / UNMERGED.
- Exact head: `8d5e56bc1859b140a4bdeb508130ed6ebcfc5e8d`.
- Exact-head CI passed:
  - Trading Paper Bot Verification run `46644996188`.
  - Node.js CI (no deployment) run `46644996187`, Ubuntu 24.04 and 26.04.
- PR #18 has no submitted review; manual summary adapter has not yet been exercised against a fresh source run.

Next work:
1. Review PR #18 and its source-artifact trust boundary, sanitizer allowlist, file-size/record-count limits and local dashboard instructions.
2. Obtain required review/authorization before merge.
3. After merge, run the manual summary adapter only against a successful trusted-branch paper-session workflow run.
4. Download the sanitized summary to the phone and run the existing read-only dashboard locally in Termux.
5. Retain source run ID, artifact digest, summary and session evidence.

Acceptance:
- Fresh bounded paper-only session completes successfully.
- Original journal and report pass full integrity verification.
- Only the allowlisted sanitized summary is emitted.
- Phone-local dashboard opens and renders retained historical evidence.
- No exchange credentials, real-money orders, public endpoint or production migration.

### M5 — Integrated ARG assembly and certification

Next work:
1. Exercise strategy decision, risk gates, proposal, paper order, fill/partial-fill handling, accounting and shutdown using the existing paper broker.
2. Preserve current risk limits and no-short boundary.
3. Test duplicate, stale, malformed and out-of-order events; test broker halt and session interruption.
4. Collect multiple retained sessions with clear denominators before evaluating strategy performance.

Acceptance:
- At least one complete, auditable paper order lifecycle including a fill.
- Accounting reconciles against the paper broker and journal.
- Risk controls and shutdown behavior pass boundary tests.
- Multiple sessions retained for performance evaluation.
- No profitability claim until sample size and methodology justify it.

### M6 — Integrated ARG assembly and certification

Next work:
1. Reconcile the full PR portfolio against the frozen architecture.
2. Classify each PR as integrated, merged/verified, superseded, deferred utility with re-entry condition, or blocked with specific evidence gap.
3. Prove connected lifecycle across governance, orchestration, TCS, Knowledge Vault, ArgLearn, DigitalHands, recovery and 7S simulation.
4. Verify restart behavior, authority boundaries, idempotency, retention and evidence integrity as one system.

Acceptance:
- One coherent end-to-end system on a pinned commit.
- Required component interactions and failure boundaries proven, not inferred from individual test suites.
- Fresh-process restart/reopen verification retained.
- All PRs have explicit disposition.
- Certification report lists proven capabilities, limitations and excluded capabilities.

## Gate order and concurrency

The previous parallel gate order is superseded by the 2026-12-05 operator sequencing decision at the top of this register. ARG Functional v1 persistence is the only active engineering objective. ArgQuant follows after acceptance. ARG-X and other preserved tracks remain queued/deferred; do not run them in parallel with the active objective.

No milestone authorizes protected merge, production activation, external deployment, paid provider usage, production migration, secret changes, real-money trading or architecture expansion.

## Current controls

- ArgCore 008 and accepted architecture remain frozen.
- Hosting-provider selection, account inspection and deployment configuration are outside the current ARG Functional v1 scope. Do not investigate or reference a hosting platform unless the user explicitly reopens that requirement.
- No production DB or migration changes.
- No paid provider calls or cloud spending expansion.
- No real-money trading or exchange credentials.
- PR #143 and PR #18 remain draft/unmerged pending their respective gates.
- Preserve all accepted work and existing evidence. Missing evidence is UNVERIFIED, not presumed failure or success.

## Status vocabulary

- IMPLEMENTED — source exists.
- TESTED — defined tests pass.
- CI-VERIFIED — exact commit's CI passes.
- INTEGRATED — connected to the required interfaces.
- END-TO-END PROVEN — complete declared lifecycle passes with retained evidence.
- DEPLOYED — deployed to an identified environment.
- PROVEN — only the precise capability covered by the evidence.

## Current disposition

SHIP: existing verified bounded capabilities and retained evidence.

FREEZE: ArgCore 008, accepted architecture, production, external deployment and spending.

IN PROGRESS: ARG Functional v1 persistence (PR #143) first. ArgQuant is queued second. ARG-X is deferred. Other preserved milestones remain backlog until the operator reorders them.

DEFER: live autonomous repair, real-money trading, broad architecture expansion and ARG-X integration.

Operating rule: SHIP what works. FREEZE what is accepted. PROVE what remains. Then earn the right to EXPAND.


## Current gate reconciliation — 2026-12-13

ARG Functional v1 remains the sole active primary objective. The live PR #143 state and exact runtime evidence are recorded in the current master/project state and the PR portfolio addendum. The last runtime/code checkpoint reviewed was `9dff57e4b298d93584c6173c7722a865d831e77a`; four required workflows passed on that checkpoint (runs `49007155336`, `49007155347`, `49007155352`, `49007155379`). A documentation-only evidence-ledger commit `c9c123a3bf96eee828471016c54c42c14e9308a7` was then added to the PR branch; CI has not yet been re-established on that new head.

Remaining active acceptance gates:
1. Resolve the independent Codex P2 measured-provider-latency finding on the learning-enabled orchestrator, with regression coverage and exact-head CI.
2. Complete physical-device acceptance; browser/Playwright emulation is not device proof.
3. Reconcile the Operator bootstrap checkpoint executionId discrepancy against original TCS records; supplied event text and MHTML do not independently prove the database record or hash chain.
4. Complete final operator acceptance and obtain separate explicit merge authorization.

ArgQuant remains QUEUED / SECOND. ARG-X remains DEFERRED. No runtime code, merge, deployment, production mutation, paid provider usage, spending, or architecture expansion is authorized by this records update.
