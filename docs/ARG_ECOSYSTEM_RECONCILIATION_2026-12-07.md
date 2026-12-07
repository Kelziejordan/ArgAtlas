# ARG Ecosystem Reconciliation — 2026-12-07

Status: CURRENT RECONCILIATION / ARG FUNCTIONAL V1 IN PROGRESS
ARG candidate: Kelziejordan/Arg PR #143, head `27679423bf0191155b9ccbfda378af30bb570fe8`.
ARG base: main at `d9e7525e43335d83c752eac614fe48d7a8863faf`.
ArgAtlas baseline: main at `0bd3824121d9e8ebcf7e2d4f535496fbf61a6188`.

## Objective and execution order

Finish ARG; do not expand it.

1. Reconcile ecosystem state and preserve one authoritative current record.
2. Complete ARG Functional v1 acceptance against exact source commits and evidence.
3. Only after acceptance, proceed to the economic proving ground under separately authorized paper/live boundaries.

SHIP what works. FREEZE what is accepted. PROVE what remains.

## Frozen boundaries

- ArgCore 008 and accepted architecture remain frozen.
- Production, deployment, production database changes, paid provider calls, cloud-spending expansion and real-money operation remain frozen/not authorized.
- ARG-X remains separate and deferred.
- PR #143 remains draft and unmerged. This checkpoint does not authorize merge.
- Historical records are preserved. This checkpoint supersedes stale current-state claims only.

## PR #143 — active Functional v1 candidate

- OPEN / DRAFT / UNMERGED.
- Branch: `work/arg-functional-v1-persistence-001`.
- Exact live head: `27679423bf0191155b9ccbfda378af30bb570fe8`.
- Base: `main`, `d9e7525e43335d83c752eac614fe48d7a8863faf`.
- GitHub metadata: 135 commits, 62 changed files; no submitted reviews or inline review threads in the retrieved review records.
- Four required exact-head workflows report success:
  - Arg Orchestration CI: `47694338096`.
  - ArgOS Memory Lifecycle: `47694338114`.
  - ArgOS Proof Spine: `47694338037`.
  - Arg B1 Denial Boundary: `47694338094`.
- Job metadata confirms PostgreSQL TCS/Knowledge Vault integration, Companion-to-ArgCore-008-to-PostgreSQL fresh-process proof, Companion browser-to-PostgreSQL fresh-process proof, full memory regression, Proof Spine, ArgCore 008 consumption and B1 denial jobs completed successfully.
- Retained exact-head artifacts present and unexpired at inspection:
  - Companion PostgreSQL evidence: `16005804459`, expires 2027-01-05.
  - DigitalHands evidence: `16005544323`, expires 2027-01-05.
  - Proof Spine artifact was also present and unexpired.
- PR description records clean `npm ci --no-audit --no-fund` bootstrap run `47694260164`. package.json and package-lock.json pin ArgCore 008 and ArgLearn commit `d129803e6ef09920c47b8a3d8550e84bb97c1ff7`.

### Implemented and verified boundaries

Source and CI evidence support the bounded PostgreSQL TCS/Knowledge Vault persistence path, ArgLearn memory-cycle integration, Companion governed execution path, durable pre-effect intent, canonical task/correlation execution identity, durable single-use recovery admission, replay denial and fail-closed ambiguous external-effect handling.

These are bounded implementation/test claims. They do not establish production deployment, production DB grants/RLS, physical-device acceptance, live paid provider behavior, remote-provider exactly-once semantics or full canonical lifecycle certification.

### Recovery-admission integration finding

`src/tcs/argcore-recovery-admission.js` exists and its adapter contract is tested. Exact-head inspection found no import or invocation in:

- `api/arg-bootstrap.js`
- `api/conversation.js`
- `src/orchestration/orchestrator.js`
- `src/runtime/argcore-adapter.js`

The bridge accepts caller-supplied interruption status/lifecycle position and authority/policy/budget objects. It checks durable TCS EXECUTION_INTENT identity and source-event evidence, then persists single-use admission, but does not independently establish a trusted durable interruption or retrieve authoritative persisted Governor evidence. It explicitly does not resume execution or invoke a provider.

Disposition:
- Canonical execution identity and durable single-use admission: IMPLEMENTED / TESTED / CI-VERIFIED on candidate.
- Operational runtime invocation of recovery bridge: NOT PROVEN.
- Trusted interruption/reconciliation authority and persisted Governor provenance: NOT PROVEN.
- Automatic resume or replay of ambiguous external effect: NOT IMPLEMENTED; fail-closed hold remains.

Any repair must first inspect exact live source and use a trusted interruption/reconciliation path. Lease expiry alone is not proof of process death. A stale worker must be fenced from durable writes. No provider invocation or automatic resume is authorized here.

## Open PR portfolio

| PR | State | Relationship / scope | Disposition |
|---|---|---|---|
| #143 | OPEN / DRAFT / UNMERGED | Functional v1 persistence; active branch | ACTIVE |
| #144 | OPEN / DRAFT / UNMERGED | Multi-agent verification; base is old PR #143 commit `651932b429fc5b16e79ae2445e8d92cf1a4bf9c4`, not current head | DEFER; stale stack and known fail-open review gaps |
| #145 | OPEN / DRAFT / UNMERGED | 7S simulation integration; based on ARG main | DEFER until Functional v1 accepted |
| #146 | OPEN / DRAFT / UNMERGED | Read-only repository watchdog | DEFER; outside Functional v1 |
| #147 | OPEN / DRAFT / UNMERGED | Watchdog incomplete-scan reliability | DEFER; outside Functional v1 |

PR #144's tested coordinator contract does not establish live independent reviewer, GitHub repair or durable TCS integration. Missing reviewer/implementer identities are accepted by its current contract, and a reviewer response without a findings field can be normalized as clean. Do not use it as a certification gate in its current state.

PR #145's bounded 7S simulation proof remains separate and requires independent review/acceptance. PRs #146–#147 remain separate watchdog work. None is a reason to expand active Functional v1 scope.

## Functional v1 acceptance register

1. Exact candidate, base, dependency pins, required CI and retained artifacts — VERIFIED at head `27679423bf0191155b9ccbfda378af30bb570fe8`.
2. Independent exact-head review and disposition of every finding — OUTSTANDING.
3. Recovery bridge trusted interruption evidence and operational invocation — OUTSTANDING; inspect and repair only if confirmed as a v1 requirement.
4. Companion planning-provider economic-preflight integration — NOT PROVEN.
5. Physical-device Companion acceptance — OUTSTANDING; browser viewport emulation is not device proof.
6. Explicit v1 disposition for general DAG scheduling, automatic in-flight resume, production behavior and other deferred boundaries — OUTSTANDING.
7. Final exact-commit Functional v1 certification — OUTSTANDING.

Each outstanding item must be proven, repaired within authorized scope, or explicitly excluded/deferred against the agreed v1 acceptance boundary. This list does not assume every item requires new implementation.

## Next execution steps

1. Keep PR #143 as the sole active ARG development candidate.
2. Complete an independent source review on the exact current head; no paid reviewer/provider call without separate approval.
3. Resolve the recovery operational integration boundary using exact-source evidence and trusted interruption authority. Preserve fail-closed behavior; no automatic external-effect replay.
4. Verify planning-provider economic-preflight boundary without a live paid provider call.
5. Perform physical-device acceptance only through a non-production path and explicit authorization.
6. Record explicit v1 inclusions/exclusions and issue final exact-commit certification.
7. Only after Functional v1 acceptance, reopen the economic proving-ground milestone.

## Evidence and status language

Tie source/test/CI claims to exact commit SHA. Distinguish IMPLEMENTED, TESTED, CI-VERIFIED, INTEGRATED, DEPLOYED and PROVEN. Missing evidence is UNVERIFIED. CI success proves only the paths actually executed. Historical checkpoints remain immutable.
