# ArgAtlas Project State

Date: 2026-12-13
Status: CURRENT — ARG FUNCTIONAL V1 IN PROGRESS; EXACT RUNTIME CHECKPOINT CI GREEN; ONE P2 REVIEW FINDING AND PHYSICAL-DEVICE ACCEPTANCE OPEN

## Current source-state update — 2026-12-03

The December 1 exact-head certification snapshot remains immutable at [ARG Functional v1 Certification — 2026-12-01](./docs/ARG_FUNCTIONAL_V1_CERTIFICATION_2026-12-01.md). The live source delta is recorded in [ARG Functional v1 Status — 2026-12-03](./docs/ARG_FUNCTIONAL_V1_STATUS_2026-12-03.md).

- Arg main: `d9e7525e43335d83c752eac614fe48d7a8863faf`.
- Arg PR #143 branch: `work/arg-functional-v1-persistence-001`.
- Current PR #143 head: `8595c9460eee7a02466d1cc88c932b3a762fce70`.
- Current-head workflows: Arg B1 Denial Boundary PASS; ArgOS Proof Spine PASS; ArgOS Memory Lifecycle FAIL; Arg Orchestration CI FAIL.
- PR #143 remains OPEN / DRAFT / UNMERGED. Current main/branch comparison is 110 commits ahead and 2 behind, with mergeability reported false.
- The earlier `651932b429fc5b16e79ae2445e8d92cf1a4bf9c4` four-workflow pass remains valid historical evidence only.

## Current project position

The Arg ecosystem is being advanced as one governed intelligence lifecycle, not as a collection of disconnected AI applications.

The current architectural family is:

ArgCore
-> constitutional authority

Arg / ArgOS
-> governed runtime and orchestration

ArgAtlas
-> continuity, provenance, project state, and architectural memory

ArgLearn
-> governed learning, analysis, discovery, and improvement proposals

TCS
-> canonical chronological runtime evidence

VTM
-> temporal reconstruction and bounded counterfactual analysis

DigitalHands
-> intended external digital actuation boundary

ACL-001
-> canonical intelligence lifecycle

## Canonical lifecycle

ACL-001 defines the lifecycle:

Intent
-> Translation (ATL)
-> Planning
-> Execution
-> Validation
-> Observation
-> Memory
-> Next Intent

Recovery is a controlled exception path.
Learning is a governed feedback loop that cannot directly modify constitutional law or the frozen runtime.

ACL-001 is canonical as an architectural specification. Implementation alignment is proven only where executable evidence exists.

## ATL status

ATL is constitutionally defined as the semantic Translation Layer between Intent and Planning.

Responsibilities:
- terminology normalization
- ontology mapping
- audience abstraction
- reversible meaning preservation
- deterministic interpretation
- canonical intent and translation metadata

A separate historical argos-atl C-ABI/interface usage remains an explicit forensic reconciliation item. The two meanings must not be silently merged.

Current status:
CONSTITUTIONALLY DEFINED / IMPLEMENTATION PROOF REQUIRED.

## VTM status

VTM is an existing Arg runtime subsystem for temporal reconstruction, bounded counterfactual analysis, trajectory comparison, and provenance-preserving reconstruction.

Current implementation proves reconstruction/comparison behavior at defined test boundaries.

The broader ACL-001 Observation/Validation role and any canonical temporal authority remain subject to explicit integration proof.

Current status:
IMPLEMENTED / PARTIALLY PROVEN / INTEGRATION TARGET.

## DigitalHands status

DigitalHands is the intended external actuation boundary for the ArgOS ecosystem.

It is not yet accepted as a fully proven production capability.

The next meaningful implementation target is one bounded real-world digital action exercised through the governed lifecycle, with observable outcome and evidence.

Current status:
ARCHITECTURAL TARGET / END-TO-END IMPLEMENTATION REQUIRED.

## Current Arg runtime state

Canonical implementation repository:
Kelziejordan/Arg

Historical Arg implementation baseline before the 2026-09-27 documentation reset:
2ed9867219d7ae3a931a094f0f9931181ed6ffea

Historical Arg main head as reconciled on 2026-11-26:
9158fdec5f7cad33727b443dcb110ed958b8ab6f

Current Arg Functional v1 working branch:
work/arg-functional-v1-persistence-001

Exact CI-verified branch head:
651932b429fc5b16e79ae2445e8d92cf1a4bf9c4

Draft PR:
https://github.com/Kelziejordan/Arg/pull/143

Current Arg dependency boundary:
@kelziejordan/argcore 1.0.0-argcore-008

Current ArgCore repository package:
@kelziejordan/argcore 1.0.0-argcore-008

ArgLearn dependency pin:
d129803e6ef09920c47b8a3d8550e84bb97c1ff7

ArgCore 008 remains frozen. Any future ArgCore contract upgrade is a separate explicit gate.

## ARG Functional v1 persistence integration

Status: IMPLEMENTED / TESTED / CI-VERIFIED / NOT MERGED / NOT DEPLOYED

The current checkpoint is `docs/ARG_FUNCTIONAL_V1_CERTIFICATION_2026-12-01.md`. The immutable `docs/PROJECT_STATE_2026-11-26.md` remains the historical persistence checkpoint. PR #143 adds the PostgreSQL Knowledge Vault journal beside PostgreSQL TCS, a shared asynchronous persistence factory, awaited ArgLearn interfaces, Companion completion capture, and restart reconciliation from authoritative TCS records.

Exact-head CI passed all four workflows at `651932b429fc5b16e79ae2445e8d92cf1a4bf9c4`:
- Arg Orchestration CI — success, including PostgreSQL TCS integration.
- ArgOS Memory Lifecycle — success.
- ArgOS Proof Spine — success.
- Arg B1 Denial Boundary — success.

The PostgreSQL acceptance run verified TCS claims/transitions/concurrency/fresh-process recovery, Vault hash-chain integrity, exactly-once observation identity, concurrent idempotency, Companion bootstrap, real Companion browser execution, replay rejection, and fail-closed storage. The actual UI E2E used a 390x844 Playwright viewport and retained Companion/PostgreSQL and DigitalHands artifacts. Existing file-backed regressions also passed.

This is bounded CI verification, not full certification. Physical-device acceptance, live provider planning, economic-gate integration on the planning-provider call, general multi-node DAG scheduling, in-flight workflow resume, and independent second-AI cross-audit remain open. No live paid provider call, merge, deployment or production database mutation occurred.

TCS remains authoritative execution history; Knowledge Vault is derived memory. If a TCS outcome is durable but Vault capture is interrupted, restart reconciliation creates the missing observation without repeating the external action. Missing or corrupt Vault storage blocks provider invocation.

Production status remains NOT DEPLOYED / NOT PROVEN IN PRODUCTION. The new migration ran only against disposable CI PostgreSQL. PR #143 is draft and unmerged. ArgCore 008 and both accepted architectures remain frozen.

## Proven boundaries

- Phase 0 governance certification.
- Domain B Universal Task Lifecycle at its scoped boundary.
- Lifecycle correlation through consequential ArgCore evidence at the scoped boundary.
- ArgCore execution/state evidence bridge to TCS.
- Durable TCS append/reopen and fail-closed malformed-history handling.
- B1 denial boundary.
- External Action HTTP POST through ArgCore governance to completed lifecycle and TCS evidence.
- VTM reconstruction/comparison at its tested boundaries.
- Multi-provider orchestration at its tested boundaries.

## Not yet proven

- Complete Intent -> ATL -> Planning -> Execution -> Validation -> Observation -> Memory loop.
- Semantic ATL implementation as a complete runtime phase.
- Production-grade DigitalHands.
- Complete VTM integration across the canonical lifecycle.
- In-flight orchestrator workflow resume after an ambiguous external effect; safe replay hold is proven, automatic resume is not.
- General automatic multi-node DAG scheduling; only exact preverified dependency admission and dependent continuation are proven.
- Physical-device Companion acceptance; current 390x844 evidence is browser emulation.
- Live conversation-provider execution and economic preflight integration for that planning call.
- Independent second-AI cross-audit of PR #143.
- Fully merged and reverified Multi-LLM-001.
- Full ecosystem certification as one continuous runtime.

## Current checklist strategy

The historical PR inventory and dispositions remain preserved in [ARG PR Portfolio Reconciliation — 2026-12-01](./ARG_PR_PORTFOLIO_RECONCILIATION_2026-12-01.md). The ordered current work is in [ARG Next Milestones](./ARG_NEXT_MILESTONES_2026-12-02.md), whose current contents are dated 2026-12-03.

1. M1: interface audit complete per the operator's latest direction; implement the narrow ARG-side adapter and prove its bounded integration.
2. M2: inspect and repair the two failing exact-head workflows on PR #143; obtain all required green exact-head evidence.
3. Complete the independent second-AI cross-audit and disposition every finding.
4. Perform physical phone acceptance through an explicitly authorized non-production path.
5. Decide whether general DAG scheduling and in-flight workflow resume are v1 requirements or explicitly deferred capabilities.
6. Merge only with explicit operator authorization, then perform post-merge verification.
7. Keep production migration and external deployment separate and explicitly authorized.
 

## Evidence hierarchy

Current executable implementation and CI evidence
>
verified repository state
>
current architectural decisions
>
historical architecture
>
conversation/proposal.

Unknown or conflicting state remains explicitly unknown or conflicting until evidence resolves it.

## Continuity rule

After every meaningful engineering transition, update this file and the relevant current checkpoint. Historical checkpoints remain immutable records of their time and are not retroactively rewritten.


## Live repository reconciliation — 2026-12-13

Source of truth checked directly against Kelziejordan/Arg PR #143 and GitHub Actions.

- Arg main: `d9e7525e43335d83c752eac614fe48d7a8863faf`.
- PR #143 branch: `work/arg-functional-v1-persistence-001`.
- Runtime/code checkpoint reviewed: `9dff57e4b298d93584c6173c7722a865d831e77a`.
- Documentation-only evidence-ledger commit appended on that branch: `c9c123a3bf96eee828471016c54c42c14e9308a7`; this is now the PR head. It does not change runtime source, but exact-head CI for this new documentation commit has not yet been re-established.
- PR #143 remains OPEN / DRAFT / UNMERGED. Its metadata reports 70 changed files after the ledger update. GitHub currently reports mergeable=false; do not infer the cause without fresh branch/base reconciliation.
- Four workflows completed SUCCESS on runtime/code checkpoint `9dff57e4b298d93584c6173c7722a865d831e77a`: Arg Orchestration CI run `49007155336`, ArgOS Memory Lifecycle run `49007155347`, ArgOS Proof Spine run `49007155352`, and Arg B1 Denial Boundary run `49007155379`. The commit's combined status also reports Vercel success. These are evidence for the runtime/code checkpoint, not a new full CI claim for documentation commit `c9c123a`.
- Exact-head independent Codex review is complete for runtime/code checkpoint `9dff57e`. One outstanding P2: `src/orchestration/learning-enabled-orchestrator.js:127` reads `result.summary.latencyMs`, but normal orchestrator summaries expose requested/succeeded/failed counts; measured latency is available from provider results or observation. No repair is included in this documentation-only update.
- Physical-device acceptance remains NOT DONE. Playwright viewport evidence is not physical-device acceptance.
- Operator bootstrap event text for correlation `450af6c0-b43b-4059-b044-214b33a4c3ea`, sequences 165–175, was supplied in conversation and reports a deterministic local no-external-effect run reaching VERIFIED_RESULT. It has not been independently re-read from the TCS database. The uploaded MHTML is a Companion page snapshot, not the raw TCS export. The checkpoint executionId differs from the intent/result executionId; this remains UNVERIFIED pending original event retrieval and contract reconciliation. Separate earlier runs do not by themselves explain the mismatch.
- Production DB grants/RLS, production migration/deployment, paid/live-provider behavior, and real economic results remain NOT VERIFIED / NOT AUTHORIZED. ArgCore 008 and accepted architecture remain frozen; ARG-X remains separate/deferred.

Disposition: ARG Functional v1 remains IN PROGRESS. Preserve candidate and evidence; resolve the P2 and complete physical-device/user acceptance before merge consideration. No merge or production action is authorized.
