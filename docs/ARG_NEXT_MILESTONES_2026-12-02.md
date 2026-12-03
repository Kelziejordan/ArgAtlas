# ARG Next Milestones — 2026-12-03

Status: ACTIVE EXECUTION REGISTER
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
- Strict TypeScript build PASS; isolated tests 9/9 PASS.
- IMPLEMENTED / TESTED in isolation only.
- Not integrated into historical ArgosEvolved or active Arg. Default trace is in-memory; run-ID registry is process-local.

Next work:
1. Reconcile package interfaces against exact historical VCE, ARRE, Governor, LEO and TCS contracts.
2. Select the intended active ARG integration boundary; do not mutate ArgCore 008 or reopen architecture.
3. Replace the staged `simulate-7s-healing` route with a real invocation of the bounded simulation service only after the route's current repository/branch is reconciled.
4. Replace direct VCE state assignment in ValidationRun Test 6 with the actual ARRE apply path or a dedicated simulation adapter.
5. Make evidence durable and restart-verifiable before applying or promoting any simulated repair.
6. Preserve fail-closed behavior, one repair attempt, strict action allowlist, baseline rollback and no external mutation.

Acceptance:
- Actual VCE detection → ARRE plan → Governor authorization → isolated patch → VCE revalidation → durable TCS evidence → candidate-only lineage.
- All nine existing isolated tests retained, plus integration and fresh-process restart tests.
- Denial, unknown action/target, TCS failure, replay and post-repair validation failure block repair/promotion.
- Explicitly report SIMULATION; no live self-healing claim.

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
- No exchange credentials, real-money orders, public endpoint, Supabase migration or Vercel deployment.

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

- M1 and M4 may proceed concurrently.
- M2 begins immediately after M1's initial interface reconciliation; it does not wait for the commercial track.
- M3 reviews the resulting exact candidate after M1/M2 evidence is stable.
- M5 follows the M4 phone/dashboard bring-up and may proceed independently of final ARG certification.
- M6 is the integration closeout after the preceding required evidence is available.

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

IN PROGRESS: M1–M4, with M1 and M4 advancing in parallel; M5 follows the commercial dashboard bring-up; M6 is final integration/certification.

DEFER: live autonomous repair, real-money trading, broad architecture expansion and ARG-X integration.

Operating rule: SHIP what works. FREEZE what is accepted. PROVE what remains. Then earn the right to EXPAND.
