# Arg Ecosystem — Master Project State

Status: CURRENT
Last Updated: 2026-12-05

## Identity

ArgAtlas is the engineering continuity and provenance system for the Arg ecosystem. It records authoritative current state, verified evidence, decisions, uncertainty, and the next justified engineering gate.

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

## Active delivery checkpoint — 2026-12-03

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

### Live ARG reconciliation — 2026-12-05

- ARG main: `d9e7525e43335d83c752eac614fe48d7a8863faf`.
- PR #143 branch: `work/arg-functional-v1-persistence-001`.
- PR #143 exact head: `e1823b1d010b314d5b7039b8adf874132df32d43`.
- Comparison: 113 commits ahead, 0 behind; merge base is current main.
- PR state: OPEN / DRAFT / UNMERGED.
- Four required workflows passed on the exact head: Orchestration CI, Memory Lifecycle, Proof Spine and B1 Denial Boundary.
- Three latest evidence artifacts are present and unexpired at reconciliation.
- GitHub reports no submitted PR reviews or inline review threads.
- No ARG source, branch, merge, deployment or production state was changed during this read-only reconciliation.

### Recovery evidence qualification

The PostgreSQL TCS adapter has a durable, identity-bound, single-use recovery-admission API. Its PostgreSQL integration test verifies mismatched identity rejection, competing admission rejection and duplicate rejection from a fresh process.

The separate ArgCore 008 diagnostic is not an integrated TCS-to-ArgCore recovery test. The exact-head log reports that the real interrupted TCS intent contains an executionId. The diagnostic then uses a synthetic recovery identity and supplies the effect action where ArgCore 008 expects the governance action; its explanatory text incorrectly says the TCS intent lacks executionId. The diagnostic's isolated fresh-process control shows that ArgCore's in-memory recovery-authority set alone is not durable across processes.

Therefore:
- TCS durable recovery admission: IMPLEMENTED / TESTED at its adapter boundary.
- Integrated ArgCore 008 authorization bound to the actual TCS intent and durable admission: NOT PROVEN.
- Automatic resume or replay after an ambiguous external effect: NOT IMPLEMENTED and remains fail-closed.

Next justified gate: implement and test the narrow ARG-side bridge from the actual TCS intent to the existing frozen ArgCore 008 recovery authority and durable TCS admission. Do not modify ArgCore 008 and do not invoke a provider or resume an ambiguous external effect.

### ArgQuant gate

ArgQuant remains QUEUED / NOT STARTED. Its integration must not begin until PR #143 has completed its acceptance gate. Use a separate ARG feature branch, preserve existing ARG governance authority, enforce the economic gate, persist evidence through the existing TCS, and feed verified outcomes to ArgLearn. ARG-X is not an integration target for this phase.

Operating rule: SHIP → FREEZE → PROVE → EXPAND.
