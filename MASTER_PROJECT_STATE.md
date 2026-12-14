# Arg Ecosystem — Master Project State

Status: CURRENT
Last Updated: 2026-12-08

## Current reconciliation — 2026-12-08

Status: AUTHORITATIVE CURRENT EXECUTION GATE
Detailed exact-head evidence, PR dispositions, open acceptance boundaries and next steps: `docs/ARG_FUNCTIONAL_V1_STATUS_2026-12-08.md`.

- Active ARG Functional v1 candidate: PR #143, branch `work/arg-functional-v1-persistence-001`, exact head `10200da23b5fc2a67d85df0c018459e8f5efb226`, base main `d9e7525e43335d83c752eac614fe48d7a8863faf`.
- Four required exact-head workflows passed: Arg Orchestration CI run 48122965830; ArgOS Memory Lifecycle run 48122965912; ArgOS Proof Spine run 48122966094; Arg B1 Denial Boundary run 48122966020.
- Codex review of the previous candidate found five runtime findings. Bounded repairs have been committed and are awaiting a fresh exact-head Codex review.
- Automatic recovery/resume is explicitly excluded from Functional v1. Ambiguous external effects remain fail-closed; no automatic replay is authorized.
- PR #143 remains OPEN / DRAFT / UNMERGED. Final acceptance and certification remain outstanding.
- Documentation reconciliation PRs: Arg #148, ArgCore #15, ArgLearn #4, ArgAtlas #7; all remain OPEN / DRAFT / UNMERGED pending review/disposition. No merge is authorized.
- ArgCore 008, accepted architecture, production, deployment and spending remain frozen.
- ARG-X remains separate and deferred.
- Next gate: fresh exact-head Codex review, disposition any new findings, physical-device acceptance, final acceptance register, and exact-commit certification.

## Historical reconciliation — 2026-12-07 (superseded)

## Reconciliation snapshot — 2026-12-07

Status: HISTORICAL CHECKPOINT — SUPERSEDED BY 2026-12-08
Detailed exact-head evidence, PR dispositions, open acceptance boundaries and next steps: `docs/ARG_ECOSYSTEM_RECONCILIATION_2026-12-07.md`.

- Active ARG candidate: PR #143, branch `work/arg-functional-v1-persistence-001`, head `27679423bf0191155b9ccbfda378af30bb570fe8`, base main `d9e7525e43335d83c752eac614fe48d7a8863faf`.
- Four required exact-head workflows passed; retained Companion PostgreSQL, DigitalHands and Proof Spine evidence was present and unexpired at reconciliation.
- PR #143 remains OPEN / DRAFT / UNMERGED. Independent review and final acceptance remain outstanding.
- Recovery-admission bridge is tested as an adapter, but runtime invocation and trusted durable interruption/Governor provenance are NOT PROVEN.
- PRs #144–#147 are deferred. ARG-X remains deferred.
- ArgCore 008, accepted architecture, production, deployment and spending remain frozen.
- Next gate: independent exact-head review, bounded recovery/economic-preflight acceptance work, physical-device acceptance, explicit v1 scope disposition, then final exact-commit certification.
- Older dated records below are historical checkpoints and do not override this December 7 reconciliation.

## Current project position

The Arg ecosystem is being advanced as a governed, economical, observable, recoverable, and provable AI execution system rather than as a collection of disconnected AI applications.

ArgCore remains the frozen constitutional/runtime foundation.
ArgOS is the governed execution layer.
ArgAtlas is the continuity/provenance layer.
ArgLearn is the intended adaptive intelligence/economic learning layer.
Knowledge Vault is the intended canonical knowledge substrate.
The Multi-LLM Orchestrator is now infrastructure within the ecosystem, not the destination.
VTM/CSRE, 7S/ARRE, Experience, DigitalHands, and application branches remain governed expansion boundaries and must be advanced only when evidence justifies them.

The active delivery order is governed by the 2026-12-05 operator sequencing decision recorded in `docs/ARG_NEXT_MILESTONES_2026-12-02.md`: complete ARG Functional v1 persistence in `Kelziejordan/Arg` first, then implement ArgQuant in that same primary ecosystem. ARG-X remains deferred. Earlier parallel-track wording in historical checkpoints is superseded for current execution.

## Current benchmark state

### ArgOS Governance Benchmark v1

Status: FROZEN SPECIFICATION / HARNESS IMPLEMENTATION NEXT

The Governance Benchmark Specification v1 is now canonicalized in the active ArgOS repository at:
`docs/benchmark/ARGOS_GOVERNANCE_BENCHMARK_SPEC_V1.md`

Source artifact SHA-256:
`d657fc24c8a4d653c3bac17c3c7628036b631f1e6f8c338b2e9e86ff8a667d34`

The benchmark freezes the research question, hypotheses H0-H6, systems S1-S4, governed integrations G1-G3, workload suite WL-01 through WL-07, outcome taxonomy, metric definitions and denominators, evidence schema, failure budget, reproducibility requirements, and acceptance criteria AC-01 through AC-12.

The benchmark is explicitly independent of ArgOS. The harness must not depend on ArgOS internals to determine success, and it must remain external to both governed and ungoverned execution paths.

The required scientific sequence is:
`IMPLEMENT → VALIDATE HARNESS → BASELINE → GOVERN → MEASURE → REPRODUCE → ANALYZE → PUBLISH`

When the preserved Governance Benchmark track is resumed, its next gate is implementation and validation of the independent harness and standardized adapter contract. It is not the current primary engineering gate while ARG Functional v1 certification is active. The frozen ArgOS governance boundary is not to be modified to facilitate benchmark execution.

The benchmark's primary paired comparisons are:
- Temporal baseline vs ArgOS + Temporal
- Akka baseline vs ArgOS + Akka
- Conventional microservice baseline vs ArgOS + conventional orchestration

ArgOS native execution is an additional reference point.

The benchmark is scientifically successful even if H1 is rejected, provided the result is measured, reproducible, and reported without post-hoc modification.

## Current execution state

### Multi-LLM Orchestrator v2.3

Status: SHIPPED / FROZEN

The orchestrator transitioned through the following explicit states:

1. ADVANCED — implementation substantially established.
2. FINISH + SHIP — remaining product integration, economic controls, executable facade, deterministic verification, and CI were completed.
3. SHIPPED / FROZEN — v2.3 was merged to the canonical Arg main branch and its current scope is now frozen.

Verified ship commit:
`b350ae939aaa68c117a2da129d6689050ac7f20c`

Commit message:
`Ship multi-LLM orchestration v2.3`

The shipped boundary includes provider abstraction, multi-LLM execution, concurrency/timeout/cancellation/retry handling, partial-failure isolation, deterministic request IDs, provider adapters, economic authorization/preflight, executable orchestration, deterministic test coverage, and CI verification.

Policy: do not reopen orchestrator scope merely because adjacent architecture could be improved. Future changes require a separately justified boundary and explicit decision.

## Preserved secondary forensic state

### H-094 / Knowledge Vault investigation

Status: PRESERVED SECONDARY FORENSIC TRACK / NOT CURRENT BENCHMARK GATE

H-094 remains unverified. The previously discussed savings claim must not be treated as established fact until the original experiment, denominator, methodology, and evidence are recovered and independently reproduced.

Primary investigation targets include the historical Knowledge Vault / Knowledge Object / Context Pack / data-saving material and any evidence connecting those mechanisms to the reported savings.

Historical evidence may include archived conversations, PDFs, repository artifacts, Gemma/TXT material, data-saving experiments, and other preserved project artifacts. Historical material is evidence, not automatically current architecture.

The investigation must determine what H-094 actually measured, what mechanism produced the result, whether the result is reproducible, and whether the mechanism belongs in the current Knowledge Vault/runtime architecture.

H-094 is not the current engineering gate unless evidence shows that it blocks the benchmark target, executable measured path, correctness/fixtures/assertions/interpretation, required constitutional dependency identity/version, or security/integrity conditions.

## Architectural preservation rules

1. Frozen constitutional/core boundaries are not changed during forensic work or benchmark implementation.
2. Historical artifacts are preserved as evidence and are not silently rewritten to match current architecture.
3. Unknown or conflicting state is recorded as unknown/conflicting until evidence resolves it.
4. No new subsystem is added solely to satisfy an architecture diagram.
5. Production capabilities must be real and verifiable; no simulated or placeholder behavior is accepted as implementation evidence.
6. The orchestrator remains infrastructure unless a new, independently justified requirement reopens its scope.
7. Knowledge Vault must have a clear canonical authority model before replicas, caches, or localized views are promoted.
8. Claims such as the H-094 savings percentage require reproducible evidence before becoming architectural invariants.
9. Benchmark workload semantics, metric denominators, evidence requirements, failure budget, and acceptance criteria are immutable for v1 once execution begins.
10. Benchmark infrastructure must remain independently versioned and must not use ArgOS-generated scores as authoritative benchmark results.

## Historical delivery checkpoint — 2026-12-03 (superseded by the 2026-12-05 operator sequencing and live reconciliation)

Status: ARG FUNCTIONAL V1 IN PROGRESS / CURRENT PR #143 CI MIXED / NOT MERGED / NOT DEPLOYED

The December 1 exact-head certification record remains preserved at:
`docs/ARG_FUNCTIONAL_V1_CERTIFICATION_2026-12-01.md`

The current source-state delta is recorded in:
`docs/ARG_FUNCTIONAL_V1_STATUS_2026-12-03.md`

The December 1 certification head `651932b429fc5b16e79ae2445e8d92cf1a4bf9c4` passed all four recorded workflows. The current Arg PR #143 branch has since advanced to `8595c9460eee7a02466d1cc88c932b3a762fce70`; two workflows pass and two fail on that newer head. Do not carry the December 1 all-green status forward as current certification.

ArgCore 008 and accepted architectures remain frozen. No production migration, external deployment, paid provider call, or production mutation is authorized by this status.

## Current next gate

Follow the ordered execution register in `docs/ARG_NEXT_MILESTONES_2026-12-02.md`.

- **M1 — 7S Simulation:** interface audit is complete per the operator's latest direction. Next is the narrow ARG-side adapter, followed by exact-boundary integration and durable evidence. Preserve the frozen foundations and fail-closed controls.
- **M2 — ARG Functional v1:** inspect and resolve the two failing exact-head workflows on PR #143 at `8595c9460eee7a02466d1cc88c932b3a762fce70`; rerun all required workflows on the resulting exact head. The December 1 all-green evidence remains historical, not a substitute for current-head CI.
- **M3 — Independent review and acceptance:** perform the independent review and physical-device acceptance only after the exact candidate and its evidence are stable. Browser emulation is not physical-device proof.
- **M4 — Paper-only proving ground:** proceed in parallel within its existing paper-only and no-spending boundaries.

The current operator sequencing update takes precedence over older milestone wording where it records later progress. The Governance Benchmark remains a preserved secondary track until the active certification gates are complete or the operator selects it.

## Evidence hierarchy

Current frozen canonical implementation > verified repository state > documented current decision > historical architectural decision > historical conversation/proposal.

## Housekeeping rule

After every meaningful engineering transition, update this file's `Last Updated` field and the affected state sections. A stale master state is itself a continuity defect.


## Engineering decision and implementation continuity — 2026-12-03

The durable engineering intake and execution lifecycle is governed by this operating contract:

1. Capture substantive discoveries and decisions from conversations in the active milestone register or a linked Opportunity Ticket.
2. Classify each as ACTIVE REPAIR, ACCEPTED IMPLEMENTATION, OPPORTUNITY/DEFERRED, REJECTED/SUPERSEDED, or UNVERIFIED.
3. Record authorization, repository/branch, acceptance criterion, test/evidence requirement and re-entry condition before implementation.
4. Implement only within the authorized scope; record commit and changed paths.
5. Verify against the exact commit; retain test/CI/review evidence and disposition every finding.
6. Briefings must distinguish captured, authorized, implemented, tested, CI-verified, integrated, deployed and proven work, and state what is queued versus active.

Conversation history is not automatically implementation. Durable decisions and useful ideas must be captured so they remain discoverable; deferred work is revisited when its re-entry condition is met or the priority changes.

Current engineering priority: ARG Functional v1 certification. See `docs/ARG_NEXT_MILESTONES_2026-12-02.md` for the active milestone register.


## Operator sequencing decision — 2026-12-05

Status: ACTIVE / AUTHORITATIVE CURRENT ORDER

The operator has selected one active development repository and a sequential two-objective plan:

1. **ARG Functional v1 persistence first.** Finish the existing ARG PR #143 work. Preserve its accepted implementation and retained evidence; do not rebuild it.
2. **ArgQuant integration second.** Begin only after the ARG Functional v1 persistence objective is accepted. Integrate ArgQuant into the original ARG ecosystem through the existing governance, economic-control, TCS and ArgLearn boundaries. Establish source provenance and licensing before importing any implementation.

**ARG-X is deferred.** Keep ARG-X and its experimental repositories separate and untouched until the main ARG objectives are complete or the operator explicitly changes priority.

Operating constraints:
- One active development repository and one active objective at a time.
- ArgCore 008 and accepted architecture remain frozen.
- No protected merge, production mutation, deployment, paid provider usage, cloud-spending expansion or real-money operation without explicit authorization.
- Preserve accepted work and evidence; repair only demonstrated gaps.
- Do not claim production behavior, automatic recovery resume, remote-provider exactly-once behavior or full lifecycle certification without exact evidence.

### Live ARG reconciliation — 2026-12-05 (post-repair)

- ARG main: `d9e7525e43335d83c752eac614fe48d7a8863faf`.
- PR #143 branch: `work/arg-functional-v1-persistence-001`.
- Exact candidate head: `c62703350d3959a03050820c11c238f4fea9b388`.
- Comparison: 126 commits ahead, 0 behind; merge base is current main.
- PR #143: OPEN / DRAFT / UNMERGED; 61 changed files.
- All four required workflows passed on this exact head:
  - Orchestration CI run `47592480771`.
  - Memory Lifecycle run `47592480727`.
  - Proof Spine run `47592480742`.
  - B1 Denial Boundary run `47592480713`.
- Retained exact-head artifacts: Companion PostgreSQL `15963441676`; DigitalHands `15962869665`; Proof Spine `15963535753`. All were unexpired at reconciliation.
- No submitted GitHub reviews or inline review threads.
- ArgCore 008 and accepted architecture remain untouched and frozen. No merge, deployment, production mutation, paid provider call or spending occurred.

### Recovery evidence qualification — post-repair

ARG now contains `src/tcs/argcore-recovery-admission.js`, a narrow bridge that:
- Reads the actual correlated TCS journal and requires exactly one matching durable `EXECUTION_INTENT`.
- Enforces canonical taskId/correlationId execution identity and binds principal, governance action, effect action, resource and actual TCS source event IDs.
- Uses frozen ArgCore 008 recovery authorization with `intelligence.execute` as the governance action while preserving the external effect action separately.
- Persists ArgCore authorization metadata, recovery-state integrity/provenance and the durable single-use TCS admission.
- Does not return execution permission, invoke a provider or call `resumeGovernedLifecycle`. Ambiguous external effects remain blocked.

Status:
- PostgreSQL durable recovery admission: IMPLEMENTED / TESTED.
- ARG-side actual-TCS-to-ArgCore 008 adapter bridge: IMPLEMENTED / TESTED / CI-VERIFIED on exact head `c62703350d3959a03050820c11c238f4fea9b388`. Operational runtime invocation and authoritative interruption/Governor provenance: NOT PROVEN.
- Fresh-process replay denial through the bridge: TESTED in file-backed and PostgreSQL integration.
- Automatic resume or replay after an ambiguous external effect: NOT IMPLEMENTED; fail-closed behavior remains.
- Caller-provided interruption context remains an input boundary; this bridge is authorization/admission evidence, not proof of automatic recovery or remote-provider exactly-once behavior.

Next justified gate: obtain an independent second-AI review of exact head `c62703350d3959a03050820c11c238f4fea9b388`, reconcile every finding, and complete the remaining agreed acceptance criteria. Do not modify ArgCore 008 or invoke a provider / resume an ambiguous external effect.


### Pre-review integration audit — 2026-12-06

Read-only inspection of the exact candidate found:
- The bridge module is imported by tests, but no call site was found in the inspected runtime entrypoints `api/arg-bootstrap.js`, `api/conversation.js`, `src/orchestration/orchestrator.js`, or `src/runtime/argcore-adapter.js`. Operational runtime recovery invocation is NOT PROVEN.
- `input.interruption.status` and `lifecyclePosition` are caller-supplied. The bridge constructs an in-memory RUNNING → INTERRUPTED ArgCore state using TCS source IDs; it does not verify a durable interruption/checkpoint event.
- `authority`, `policy`, and `budget` are caller-supplied. The bridge does not itself retrieve or verify a persisted Governor decision/approval as their source.
- The narrower actual TCS intent identity → ArgCore 008 authorization/admission binding passes tests and all four required workflows on `c62703350d3959a03050820c11c238f4fea9b388`. This is adapter-level evidence, not proof of a complete operational recovery path.

Independent second-AI review remains outstanding. GitHub Copilot code review was identified as an option, but it consumes AI credits and may use GitHub Actions minutes; no review was requested while spending remains frozen. No code, deployment, production state or spending changed during this audit.

### ArgQuant gate

ArgQuant remains QUEUED / NOT STARTED. Its integration must not begin until PR #143 has completed its acceptance gate. Use a separate ARG feature branch, preserve existing ARG governance authority, enforce the economic gate, persist evidence through the existing TCS, and feed verified outcomes to ArgLearn. ARG-X is not an integration target for this phase.

Operating rule: SHIP → FREEZE → PROVE → EXPAND.


## Current reconciliation — 2026-12-08

The current exact-head ARG Functional v1 status is recorded in [ARG Functional v1 Status — 2026-12-08](./docs/ARG_FUNCTIONAL_V1_STATUS_2026-12-08.md). PR #143 is OPEN / DRAFT / UNMERGED at `f57f17742496cd03ca2bfd1100ef4a81cb96549b`; all four required workflows passed on that exact head. The Companion planning-provider economic denial test now proves authorization occurs before provider adapter initialization, with zero provider factory and execution calls on denial. Codex independent review has been requested and is pending. Trusted interruption detection/automatic resume, physical-device acceptance, production DB grants/RLS, production migration/deployment and live-provider behavior remain NOT PROVEN / NOT AUTHORIZED. ArgCore 008, architecture, production, spending and ARG-X boundaries remain frozen/deferred.


## Current reconciliation — 2026-12-14

Status: AUTHORITATIVE CURRENT EXECUTION GATE. This section supersedes earlier current-state statements above only where they conflict; dated historical checkpoints remain preserved.

- Active ARG Functional v1 candidate: PR #143, OPEN / DRAFT / UNMERGED. Live GitHub head: `00f35238133e1af817fdf5c0a94bbe96c3ae4aa3`; base main: `d9e7525e43335d83c752eac614fe48d7a8863faf`.
- All four required workflows passed on that exact head: B1 Denial Boundary 49172328270; Memory Lifecycle 49172328281; Proof Spine 49172328305; Orchestration CI 49172328284 (including PostgreSQL integration).
- Fresh authenticated Operator Companion Preview evidence (correlation `048c849a-1057-4620-9e6d-14b514fe5bb9`, TCS sequences 208–218) confirms the same canonical execution ID across EXECUTION_INTENT, ARG_EXECUTION_START_CHECKPOINT, EXECUTION_OUTCOME and VERIFIED_RESULT. Evidence reference: operator-uploaded `ARG Operator Companion results 2.txt` (ChatGPT conversation file reference `turn466file0`).
- PR #143's measured-provider-latency P2 remains outstanding; current source still reads `result.summary?.latencyMs` although normal orchestrator summaries do not expose it. Repair and exact-head re-review remain required.
- Formal physical-device acceptance remains NOT PROVEN. Phone use during the authenticated Preview workflow is not, by itself, a complete physical-device acceptance record.
- All nine returned inline review threads on #143 are resolved; the latency P2 is a separate review comment and remains outstanding.
- PR #143 remains draft/unmerged. No merge, Production deployment, production DB mutation, paid provider call, spending, or live economic operation is authorized.
- ArgCore 008 and accepted architecture remain frozen. Automatic recovery/resume remains excluded from Functional v1; ambiguous external effects remain fail-closed. ArgQuant remains queued until Functional v1 acceptance; ARG-X remains deferred.
- Next gate: repair the measured-latency metric using an authoritative measured source; obtain exact-head CI and independent re-review; complete and record physical-device acceptance; reconcile the final acceptance register; then request a separate merge decision.


## December 14, 2026 — physical-device evidence and new blocker

The operator supplied a physical-phone screenshot of the ARG Operator Companion Preview. It shows the mobile page rendered, the operator service ready, the quick connection check retrieving 11 TCS records, and successful read-only inspection of the saved execution for correlation `048c849a-1057-4620-9e6d-14b514fe5bb9` (execution `99cc3df60c06d73b77aa937c529337c7`, terminal state COMPLETED). This proves mobile rendering and evidence retrieval. Formal physical-device acceptance remains PARTIAL because the separate Operator status panel says "Not connected" despite successful retrieval; clarify that status before closing acceptance.

Independent Codex review of PR #143 head `ec8a5d6f3d3e0c1e3323612b96cb7a1969dd0f23` found a new P2: the Companion request abort timer does not necessarily cancel awaited PostgreSQL TCS/Vault operations. A stalled query can outlive the request budget and prevent durable finalization. This is OPEN and must be repaired, regression-tested, CI-verified and independently re-reviewed.

PR #143 remains OPEN / DRAFT / UNMERGED. Canonical identity remains runtime-proven; measured-latency repair is implemented; full Functional v1 certification is not achieved. ArgCore 008, architecture, Production and spending remain frozen. No merge or Production action is authorized.
