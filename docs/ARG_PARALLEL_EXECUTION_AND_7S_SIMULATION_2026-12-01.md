# ARG Parallel Execution and 7S Simulation Completion — 2026-12-01

Status: ACTIVE ENGINEERING DIRECTION / TWO TRACKS IN PARALLEL
Architecture: FROZEN
ArgCore: 008 FROZEN
Production, deployment, spending: FROZEN

## Operator direction

Continue the main ARG system toward full functional certification while building and bringing up a smaller end-to-end commercial proving ground in parallel. The commercial track must not pause or destabilize the main track, and the main track must not be held hostage by the commercial track.

The smaller proving ground is the existing paper-trading application in `Kelziejordan/ArgusTradingBotv11`. It is a separate application and remains paper-only until explicitly reviewed and authorized otherwise.

The operator also directs that the existing 7S/ARRE work be treated as a near-complete bounded simulation candidate and completed as a functional simulation, rather than dismissed solely because its historical test path is simulated.

## Track A — Main ARG system

Objective: complete ARG Functional v1 and then verify the integrated system without redesigning accepted architecture.

Current known checkpoint:
- Active candidate: Arg PR #143, OPEN / DRAFT / UNMERGED.
- Exact candidate head: `651932b429fc5b16e79ae2445e8d92cf1a4bf9c4`.
- Four exact-head workflows passed: Orchestration CI, Memory Lifecycle, Proof Spine and B1 Denial Boundary.
- This proves the bounded tested candidate, not complete ecosystem certification.
- Outstanding gates include recovery/resume scope, planning-provider economic preflight, independent review, physical-device acceptance and remaining component integration proof.

Protected boundaries:
- ArgCore 008 and accepted architecture remain frozen.
- No production changes, deployments, migrations, protected merges or paid provider calls.
- Vercel Preview disablement remains UNVERIFIED. No additional Arg branch pushes until the setting is independently verified.
- Preserve accepted work; do not rebuild components merely to make the architecture diagram look complete.

## Track B — Commercial proving ground

Canonical repository: `Kelziejordan/ArgusTradingBotv11`.

Existing evidence:
- The paper-trading foundation is merged to main.
- The read-only paper-session dashboard is merged to main.
- A bounded 30-minute live-public-market-data paper session completed and retained a SHA-256 hash-chained journal of 435,776 records.
- The verified session recorded 220,444 market events, 5,129 trades/book events as described in its report, six closed bars, six strategy decisions, zero proposals, zero paper orders and zero fills.
- The terminal `PAPER_SESSION_STOPPED` record and full journal sequence/hash chain were independently verified.
- A corrected active-session persistence-failure regression also passed on its recorded commit.

Interpretation:
- The market-data, bounded session, clean shutdown and evidence-retention path have meaningful proof.
- Zero orders and zero fills mean the run did not prove strategy profitability or even a completed paper trade.
- No real-money execution is present or authorized.

Current integration debt:
- PR #11 (artifact-to-sanitized-summary adapter) is CLOSED / UNMERGED.
- PR #12 (secure summary delivery) is OPEN / DRAFT / UNMERGED, has no submitted review and no exact-head workflow runs. It is based on PR #11's branch, not main.
- PR #13 (CI boundary repair for #11) is CLOSED / UNMERGED.
- PR #17 is an open repository-role documentation PR.
- PR #10 is an open draft removing an unused Azure workflow.
- The repository has a package-lock.json on main.

Next bounded work:
1. Reconcile #11, #12 and #13 as one dependency chain; do not merge or retarget blindly.
2. Prefer a verified read-only phone-accessible evidence path first. Keep the raw journal private and expose only a validated allowlisted summary.
3. Keep the existing paper broker, risk limits, strategy thresholds and no-short boundary unchanged until additional evidence justifies a specific repair.
4. Repeat bounded paper sessions only through an authorized no-real-money path and after confirming the available CI/resource budget.
5. Evaluate performance only from retained verified sessions with clear denominators. Do not label a no-fill session profitable.

No Supabase migration, secret change, Vercel deployment, public exposure or live trading is authorized by this direction.

## Track B delivery checkpoint — local evidence bridge

Trading repository PR #18:
https://github.com/Kelziejordan/ArgusTradingBotv11/pull/18

Status: OPEN / DRAFT / UNMERGED / MERGEABLE

Exact head:
`8d5e56bc1859b140a4bdeb508130ed6ebcfc5e8d`

Changed files:
- Manual-only `Paper Session Artifact Summary Adapter` workflow.
- Bounded retained journal/report parser.
- Sanitized summary builder.
- Summary allowlist regression test.
- Termux/local dashboard instructions.
- Existing npm test command updated.

Exact-head CI passed:
- Trading Paper Bot Verification — run `46644996188`, job `verify`.
- Node.js CI (no deployment) — run `46644996187`, jobs `verify (ubuntu-26.04)` and `verify (ubuntu-24.04)`.
- Both workflows completed successfully; type check, trading/accounting tests and production build passed.

The new manual summary workflow itself has not yet been dispatched. PR #18 has no submitted review and remains draft/unmerged. No Supabase migration, secret change, Vercel deployment, live order or real-money action occurred.

The intended phone path is local Termux: download the sanitized summary artifact, set `ARGOS_PAPER_SESSION_SUMMARY_PATH`, and run the already-merged read-only dashboard on localhost. This avoids the unfinished PR #12 hosted delivery chain.

## 7S / ARRE — bounded simulation completion

Historical source repository: `Kelziejordan/ArgosEvolved`.
Inspected historical source commit: `6d877badd3c259b7fc67afdb0a71eccb9f7f3fff`.
The historical repository remains preserved; it is not reopened as the active ARG implementation repository.

### What exists

- A 7S diagnostic API route: `POST /api/diagnostics/simulate-7s-healing`.
- A dashboard control that explicitly labels the sequence as a simulation.
- A VCE integrity-anomaly detector.
- An ARRE repair-plan generator.
- A ValidationRun Test 6 that injects a corrupted VCE state, detects `VCE_INTEGRITY_COMPROMISED`, obtains an ARRE plan, performs a bounded in-memory correction, revalidates the artifact and exercises Governor/LEO lineage promotion.
- Historical executable ARRE repair/refinement code and related validation components.

### Exact gap found

The diagnostic API route currently emits staged event messages with delays and returns every stage as COMPLETED. It does not itself invoke VCE, ARRE, Governor or durable TCS evidence.

The validation-suite Test 6 is more substantive: it invokes VCE detection and ARRE planning, then directly assigns `vce.integrityStatus = 'perfect'`. That direct assignment bypasses `AutoRepairRefinementEngine.applyRepair()`.

The current ARRE `applyRepair()` implementation handles artifact task linkage, role alignment and empty content. It does not implement the planned `vce.integrityStatus` action.

Therefore the historical work is a meaningful near-complete simulation harness, but the API demonstration and the test do not yet prove one connected, reusable 7S service.

### Minimum functional 7S Simulation v1

Complete a bounded, explicit simulation service in the active ARG engineering path using the historical work as provenance and design input, not as automatic runtime authority.

Required flow:
1. Create an isolated test fixture and capture its baseline state.
2. Inject a deterministic, declared anomaly.
3. Run the actual VCE validation and require the expected finding.
4. Ask ARRE for a structured repair plan.
5. Validate the plan against a strict allowlist of simulation-only targets and actions.
6. Require the appropriate governed authorization before applying the simulated repair.
7. Apply the patch only to the isolated fixture through a dedicated simulation adapter.
8. Re-run VCE validation and require a clean result.
9. Record each transition, plan, authorization, before/after digest, validation result and final disposition in durable TCS evidence.
10. Promote only the verified simulation result to a non-production candidate lineage; do not mutate ArgCore or live runtime code.

Failure behavior:
- Missing/corrupt durable evidence store: fail closed before applying the repair.
- Governor denial or missing authorization: do not apply or promote.
- Unknown target or unsupported action: reject the plan.
- Post-repair validation failure: restore the fixture baseline and record failure.
- Duplicate run identity: reject replay.
- Maximum repair attempts: one per simulation run.

Explicit exclusions:
- No arbitrary code execution, eval, shell patching or dynamic production hot-patching.
- No mutation of ArgCore 008, production runtime, user data or real external systems.
- No claim of autonomous live self-healing, general recovery/resume or production repair.
- The simulation may be marked FUNCTIONAL / TESTED only after its own full end-to-end acceptance suite passes. It remains SIMULATION, not production recovery proof.

### 7S isolated implementation checkpoint

A standalone completion candidate was implemented and tested locally as `ARG_7S_Simulation_v1.zip`.

- SHA-256: `a8ec28596babfd2ed8e4862ae013e2f41e24c9f7401c3b2237a6f350f4cbe8f5`.
- Strict TypeScript build: PASS.
- Test suite: 9/9 PASS.
- Covered: successful closed loop, Governor denial, unsupported ARRE target, post-repair validation failure and rollback, TCS write failure, duplicate run identity, unsupported target, unhealthy baseline, and quarantine of an isolated lineage when post-promotion evidence recording fails.
- The package uses source-faithful minimal VCE/ARRE behavior and dependency-injected interfaces compatible with the historical components.
- It is IMPLEMENTED and TESTED in isolation only. It is NOT INTEGRATED into ArgosEvolved or active Arg, not CI-verified in either repository, and not deployed.
- Its default trace is in-memory. A caller may supply an external evidence sink; process-local run-ID registry is not restart-safe.
- It does not patch live code, files, databases or external systems.

This package is a testable integration candidate, not a claim that the historical API route has been replaced or that active ARG has a working 7S runtime. The route and ValidationRun Test 6 still require the integration described in `INTEGRATION_NOTES.md` inside the package.

### 7S acceptance tests

- Expected anomaly detected.
- ARRE produces a supported and correctly scoped plan.
- Allowed simulated patch is applied to the isolated fixture.
- VCE verifies the repaired fixture.
- Governor denial blocks patch/promotion.
- Unknown patch target fails closed.
- TCS outage blocks repair.
- Failed verification restores baseline.
- Duplicate/replayed run is rejected.
- Evidence reopens and verifies in a fresh process.
- No production/ArgCore mutation occurs.

## Certification vocabulary

A simulation can be a real, functional subsystem within its declared boundary. Its status must be explicit:
- IMPLEMENTED: code exists.
- TESTED: its defined behavior passes tests.
- INTEGRATED: it is connected to required ARG contracts.
- END-TO-END PROVEN: the full declared lifecycle passes with retained evidence.
- SIMULATION: execution is confined to controlled fixtures and does not establish live production capability.

Do not describe a simulation as fake or useless. Do not describe it as production self-healing either.

## Current disposition

SHIP:
- Existing verified ARG bounded capabilities and retained evidence.
- Existing paper-trading runtime, dashboard and verified historical paper-session evidence.

FREEZE:
- ArgCore 008, accepted architecture, production, deployment and spending.
- Trading strategy/risk boundaries and real-money execution.

IN PROGRESS:
- ARG Functional v1 certification.
- Bounded functional 7S simulation completion and integration proof.
- Commercial paper-trading proving-ground reporting and repeatability.

DEFER:
- Autonomous live self-healing.
- Real-money trading.
- New infrastructure, broad architecture expansion and ARG-X integration.

Operating rule: keep both tracks moving, preserve proven work, make the smallest evidence-backed connections, and do not claim completion before the full declared acceptance path passes.
