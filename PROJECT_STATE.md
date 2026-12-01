# ArgAtlas Project State

Date: 2026-11-30
Status: CURRENT — ARG FUNCTIONAL V1 IN PROGRESS / REPAIRS CI-VERIFIED / G2 ACTIVE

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

Current Arg implementation baseline before this documentation reset:
2ed9867219d7ae3a931a094f0f9931181ed6ffea

Current Arg main head as reconciled on 2026-11-26:
9158fdec5f7cad33727b443dcb110ed958b8ab6f

Current Arg Functional v1 working branch:
work/arg-functional-v1-persistence-001

Verified PR #143 branch head:
76f4f9f2e01b060567c5a3054fe85148650da2a3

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

The current checkpoint is `docs/ARG_FUNCTIONAL_V1_RECOVERY_RECONCILIATION_2026-11-29.md`. The historical `docs/PROJECT_STATE_2026-11-26.md` remains unchanged. PR #143 adds the PostgreSQL Knowledge Vault journal beside PostgreSQL TCS, a shared asynchronous persistence factory, awaited ArgLearn interfaces, Companion completion capture, and restart reconciliation from authoritative TCS records.

Exact-head workflow status at repaired head `76f4f9f2e01b060567c5a3054fe85148650da2a3`:
- Arg Orchestration CI — SUCCESS: [run 46565559425](https://github.com/Kelziejordan/Arg/actions/runs/46565559425).
- ArgOS Proof Spine — SUCCESS: [run 46565559525](https://github.com/Kelziejordan/Arg/actions/runs/46565559525).
- Arg B1 Denial Boundary — SUCCESS: [run 46565559444](https://github.com/Kelziejordan/Arg/actions/runs/46565559444).
- ArgOS Memory Lifecycle — SUCCESS: [run 46565561352](https://github.com/Kelziejordan/Arg/actions/runs/46565561352).

The Orchestration CI PostgreSQL job applied the new recovery-admission migration to its disposable PostgreSQL service and passed:
- Canonical execution identity agreement across the PostgreSQL claim, EXECUTION_INTENT, and VERIFIED_RESULT storage contract.
- PostgreSQL recovery admission target binding, mismatch rejection, repeated-attempt rejection, competing-attempt exclusion, and fresh-process restart rejection.
- Existing TCS claims, transitions, concurrency, hash-chain validation, and unavailable-database fail-closed tests.
- PostgreSQL Knowledge Vault, Companion bootstrap, real browser/fresh-process proof, and existing orchestration regression suite.

Exact test output: `PASS: PostgreSQL TCS canonical execution identity, recovery admission single-use/concurrency/restart/mismatch, claims, transitions, hash-chain validation, and fail-closed`.

Retained artifacts from Orchestration CI run 46565559425:
- `companion-postgres-evidence-46565559425-1` — 213,763 bytes; expires 2026-12-31.
- `digital-hands-evidence-46565559425-1` — 49,574 bytes; expires 2026-12-31.
The Companion artifact is recorded as GitHub artifact ID `15447975965`. Both artifacts were present and unexpired at verification.

The repairs are implemented in `src/tcs/postgres-adapter.js`; integration coverage is in `tests/tcs-postgres-integration.mjs`; the additive CI-only migration is `supabase/migrations/20261130010000_tcs_recovery_admission.sql`; the Orchestration workflow applies it only to the disposable CI database. No production migration was applied.

Important proof boundary: PostgreSQL single-use recovery admission is now TESTED and CI-VERIFIED at the adapter boundary. It records admission evidence only and does not authorize replay of an external action with an unknown outcome. Full ArgCore 008 recovery authorization binding, orchestrator workflow resume, dependency-aware continuation, persisted human-approval wait/resume, and real remote-provider exactly-once semantics remain NOT PROVEN.

TCS remains authoritative execution history; Knowledge Vault is derived memory. If a TCS outcome is durable but Vault capture is interrupted, restart reconciliation creates the missing observation without repeating the external action. Missing or corrupt Vault storage blocks provider invocation.

This is a bounded G2 deliverable, not closure of the G2 register or full canonical lifecycle. Production status remains NOT DEPLOYED / NOT PROVEN IN PRODUCTION. PR #143 remains draft and unmerged. ArgCore 008 and both accepted architectures remain frozen. The independent second-AI cross-audit remains outstanding.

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
- Authoritative recovery/resume.
- Fully merged and reverified Multi-LLM-001.
- Full ecosystem certification as one continuous runtime.

## Current checklist strategy

1. Review PR #143 and its exact-head CI evidence.
2. Merge only with explicit operator authorization.
3. Run post-merge verification against the resulting main commit.
4. Keep production migration and deployment separate and explicitly authorized.
5. Continue remaining G2 items from the existing G1-G10 register; the ARG Functional v1 persistence slice does not close G2.
6. After ARG Functional v1 is shipped, proceed to the next user-selected milestone: LinkedIn profile and professional positioning.
7. Preserve the Governance Benchmark, VTM, ACL-001, and remaining lifecycle gates as separate tracks.

Do not rebuild accepted foundations, reopen settled Preview deployment concerns, or expand scope because an adjacent improvement is discoverable.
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


## 2026-12-01 timeout replay-safety and production permission update

ARG PR #143 advanced to `2a6bd2fdddcd2d07d01f2fc6d62661124146949c` on its existing branch. The execution core now requires either an explicit pre-effect failure (`effectStarted === false`) or a provider-enforced idempotency declaration before retrying; the same deterministic request ID is passed as the idempotency key. Regression tests cover an external effect followed by timeout (exactly one provider call), explicit pre-effect rejection (safe retry), and stable idempotency-key reuse. Exact-head CI was still running when this state was recorded; do not call this CI-verified until the workflows finish successfully.

Production permission gate remains UNVERIFIED and untouched. The adapter's required runtime operations are SELECT/INSERT on journal events, SELECT/UPDATE on journal head, SELECT/INSERT/UPDATE on execution claims, and SELECT/INSERT on recovery admissions. Verify effective grants, role memberships, RLS behavior, ownership/bypass capabilities, and absence of DELETE/TRUNCATE/DDL privileges as applicable before any separately authorized production activation. No production database was accessed or changed. See the appended section 10 in `docs/ARG_FUNCTIONAL_V1_RECOVERY_RECONCILIATION_2026-11-29.md`.

PR #143 remains OPEN / DRAFT / UNMERGED. ArgCore 008, accepted architecture, production, deployment, and spending remain FROZEN. ARG Functional v1 remains IN PROGRESS.


### Final exact-head verification — 2026-12-01

ARG PR #143 final repair head `2a6bd2fdddcd2d07d01f2fc6d62661124146949c` passed all four exact-head workflows: Orchestration CI [46570125951](https://github.com/Kelziejordan/Arg/actions/runs/46570125951), Proof Spine [46570125983](https://github.com/Kelziejordan/Arg/actions/runs/46570125983), B1 Denial Boundary [46570126001](https://github.com/Kelziejordan/Arg/actions/runs/46570126001), and Memory Lifecycle [46570125932](https://github.com/Kelziejordan/Arg/actions/runs/46570125932). Orchestration and PostgreSQL integration jobs both passed. Exact-head Companion PostgreSQL, Digital Hands, and Proof Spine artifacts were retained. Timeout replay safeguard and regression tests are therefore CI-VERIFIED at the bounded execution-core contract. Real remote-provider idempotency is not claimed proven. Production runtime permissions, including effective grants, RLS, role escalation and TRUNCATE restrictions, remain UNVERIFIED; no production database was accessed or changed. PR #143 remains draft/unmerged. See checkpoint section 10.
