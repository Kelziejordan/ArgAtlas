# ARG Functional v1 — Evidence and Recovery Reconciliation Checkpoint

Date: 2026-11-29 (America/Edmonton)
Status: IN PROGRESS — exact-head test steps exercised; CI workflow completion blocked by GitHub Actions artifact storage quota; recovery/resume acceptance NOT PROVEN.

## 1. Canonical source state

- Runtime repository: `Kelziejordan/Arg`
- Current main baseline: `9158fdec5f7cad33727b443dcb110ed958b8ab6f`
- Active implementation PR: [#143 — ARG Functional v1 persistence integration](https://github.com/Kelziejordan/Arg/pull/143)
- Branch: `work/arg-functional-v1-persistence-001`
- Corrected exact head: `d2ef5db68b071efad52015407a4aa9bb3176ec60`
- PR state: OPEN / DRAFT / UNMERGED; 83 commits ahead, 0 behind at reconciliation.
- ArgCore dependency: `@kelziejordan/argcore@1.0.0-argcore-008` — FROZEN.
- ARG and ARG-X accepted architectures remain FROZEN and separate.

The former PR #143 evidence section referenced head `41a8989ca87ad1bcce770ac90d473e9ccd4847ab`. Those runs are historical evidence for that earlier head, not evidence for the corrected head. PR #143's description has now been corrected to distinguish both evidence sets.

## 2. Exact-head CI evidence for corrected PR #143 head

Fresh workflow runs associated with `d2ef5db68b071efad52015407a4aa9bb3176ec60`:

| Workflow | Run | Workflow conclusion | Verified detail |
|---|---:|---|---|
| Arg B1 Denial Boundary | [46260443907](https://github.com/Kelziejordan/Arg/actions/runs/46260443907) | SUCCESS | Exact-head workflow passed |
| ArgOS Memory Lifecycle | [46260443984](https://github.com/Kelziejordan/Arg/actions/runs/46260443984) | SUCCESS | Exact-head workflow passed |
| ArgOS Proof Spine | [46260443942](https://github.com/Kelziejordan/Arg/actions/runs/46260443942) | FAILURE | Proof execution and ArgCore 008 R8 consumption passed; final artifact upload failed |
| Arg Orchestration CI | [46260443874](https://github.com/Kelziejordan/Arg/actions/runs/46260443874) | FAILURE | Orchestration and PostgreSQL acceptance test steps passed; final artifact uploads failed |

The exact failure reported in the Proof Spine, orchestration, and PostgreSQL integration job logs is:

`Failed to CreateArtifact: Artifact storage quota has been hit. Unable to upload any new artifacts. Usage is recalculated every 6-12 hours.`

No assertion/test failure was observed as the cause of those workflow conclusions. The jobs are nevertheless FAILED and the workflows are not CI-green.

Observed successful test steps on the corrected head include:
- PostgreSQL TCS claims, transitions, concurrency, fresh-process recovery, hash-chain validation, and unavailable-database fail-closed.
- PostgreSQL Knowledge Vault hash-chain, exactly-once observation identity, concurrent idempotency, fresh-process recovery, and fail-closed storage.
- Companion -> ARG orchestrator -> ArgCore 008 -> PostgreSQL TCS + Knowledge Vault integration.
- Actual Companion UI -> explicit approval -> governed Playwright action -> PostgreSQL TCS + Knowledge Vault -> replay rejection -> fresh-process evidence verification.
- Companion principal isolation, Governor decision persistence, grant-bound pre-provider checkpoint, and principal-bound TCS evidence.
- Generic execution-route rejection of caller-supplied identity and allow policy.
- ArgCore 008 R8 consumption proof.
- B1 Denial Boundary and Memory Lifecycle workflows.

Important: test-step PASS is not the same as a successful workflow conclusion or retained artifact. No exact-head artifacts were retained because the upload steps failed.

## 3. Screenshot run attribution

The run IDs shown in the operator's screenshots:
- Orchestration: `46263136738`
- Memory Lifecycle: `46263136756`
- Proof Spine: `46263136792`
- B1 Denial Boundary: `46263136781`

belong to PR #138 head `7a378bd16b95d620929d58abf4a8b165e5a55cb5`, not PR #143. They must not be cited as PR #143 evidence.

PR #138 is the separate ArgCore-008 authority-continuity PR. It remains open and has an older base SHA (`ce25202cd600ad59e2abd3544619ee05f771b0b8)) than current main. Its branch requires base reconciliation and fresh exact-head CI before disposition.

## 4. Artifact storage investigation

The failure is GitHub Actions artifact storage, not the monthly runner-minute allowance.

For the previous PR #143 head `41a8989...`, the inspected retained artifacts were:
- Proof Spine: 1,250 bytes.
- Companion PostgreSQL evidence: 214,096 bytes.
- Digital Hands evidence: 49,571 bytes.

The inspected corrected-head runs and PR #138 screenshot runs currently expose no retained artifacts. Additional retained artifacts inspected:
- PR #121 Memory Lifecycle run `38501410385`: `argos-learning-effectiveness-38501410385-1`, 6,896 bytes, 90-day retention, expires 2027-01-12.
- PR #140 Orchestration run `42208234598`: Companion PostgreSQL evidence 326,381 bytes and Digital Hands evidence 49,571 bytes, expires 2026-12-06.
- Prior PR #143 head artifacts listed above: 264,917 bytes combined, with 30-day retention for the two orchestration artifacts and the Proof Spine artifact expiring 2027-02-25.

The total across these specifically inspected retained artifacts is 647,765 bytes (about 0.62 MiB). This is far below even the 500 MB Free-plan allowance and therefore does not explain the exhausted quota. This is a partial inventory, not an account-wide total. The actual storage consumer remains UNIDENTIFIED and may include other workflow artifacts in other repositories or GitHub Packages within the shared allowance.

Do not purchase additional usage or delete evidence until the account-level billing/storage view and retained-artifact inventory have been reconciled. Preserve accepted evidence. Remove only artifacts proven obsolete/superseded and no longer required, after recording their identifiers and provenance. GitHub's storage usage may take 6–12 hours to recalculate after deletion.

Future workflow changes should use bounded artifact contents and appropriate retention periods. Do not suppress required evidence merely to make a workflow green.

## 5. Historical PR dependency reconciliation

### Directly related to the current recovery/resume gap

- **PR #114 — execution identity and durable recovery admission.** Open, unmerged, draft, stale base. It adds a canonical task/correlation execution identity and a durable `RECOVERY_ADMISSION_CLAIMED` surface, but its own scope explicitly does not implement complete workflow resume, clear ambiguous external-effect holds, or prove independent-process recovery-claim contention. This is directly related to the current recovery-authority gap. Reconcile its implementation and tests against PR #143 before deciding whether to port the minimum missing contract into the active integration branch or retain a separate follow-up.
- **PR #115 — bounded branching discovery.** Open, unmerged, draft, stale base. It explicitly leaves branch-state durability and interruption/resume unimplemented. This is relevant to the eventual autonomous discovery system but is not a prerequisite for shipping the current TCS/Knowledge Vault persistence slice.

### Knowledge Vault and learning chain

- **PR #118** is merged and establishes the governed ArgLearn/Knowledge Vault lifecycle baseline.
- **PR #119** is open and repairs protected-memory identity uniqueness under the Vault append lock with a two-process contention test. Reconcile whether its source changes are present in PR #143 and whether its exact-head test remains required.
- **PR #120** is open and stacked on #119. It adds scoring regressions and documents recovery/learning evaluation gates; its recovery material is explicitly a design gate, not an implementation claim.
- **PR #121** is open and stacked on #120. It retains paired learning-evaluation evidence and negative controls. Reconcile these stacked changes and their artifact-retention requirements against the active branch; do not merge the stack independently without base-chain review.

### Authority, Companion and production-permission lanes

- **PR #138** is the separate ArgCore 008 authority-continuity documentation/test lane. The screenshot runs belong to it. Its base is stale and requires reconciliation.
- **PR #142** is the separate Personal Operator candidate, still draft/unmerged. It is not the PR #143 implementation target. Its historical boundary concerning Preview automation remains frozen; do not reopen Vercel or production deployment work.
- **PR #125** is the TCS service-role permission gate. It records an unresolved runtime-role mapping and an outdated base. It is relevant to a later production-storage/least-privilege gate, but its production role proof is not established by disposable PostgreSQL CI in PR #143.

## 5A. Branch-lineage comparison against current ARG main

Compared each open branch head directly with current ARG main `9158fdec5f7cad33727b443dcb110ed958b8ab6f` on 2026-11-29:

| PR | Ahead | Behind | Git comparison | Reconciliation implication |
|---|---:|---:|---|---|
| #114 | 10 | 42 | DIVERGED | Stale recovery branch; overlaps #143 in `src/orchestration/orchestrator.js`. Do not merge as-is. |
| #115 | 4 | 42 | DIVERGED | Stale, isolated discovery module; not on current persistence critical path. |
| #119 | 6 | 39 | DIVERGED | Stale Vault collision-safety change; overlaps current lifecycle tests and must be compared before disposition. |
| #120 | 33 | 39 | DIVERGED | Stacked on #119; includes Vault recovery/scoring and memory workflow changes. Do not merge independently. |
| #121 | 37 | 39 | DIVERGED | Stacked on #120; includes the same inherited changed-file set plus evidence retention. Do not merge independently. |
| #125 | 12 | 7 | DIVERGED | Stale TCS service-role migration/workflow gate; relevant to later production-role verification, not established by disposable CI. |
| #138 | 15 | 3 | DIVERGED | Screenshot-run authority-continuity branch; update against current main and rerun before disposition. |
| #142 | 25 | 0 | AHEAD | Separate operator candidate; not the #143 implementation target or prerequisite. |
| #143 | 83 | 0 | AHEAD | Current Functional v1 implementation branch; preserve as active delivery lane. |

Important changed-file overlaps:
- #114 and #143 both change `src/orchestration/orchestrator.js`. PR #114 additionally changes `src/orchestration/execution-core.js`, `src/orchestration/execution-identity.js`, and `src/tcs/trace-chronicle.js`; these identity/recovery-admission pieces are not in #143's current changed-file list.
- #119 changes `src/memory/knowledge-vault.js` and `tests/arglearn-memory-lifecycle.mjs`; #143 changes `tests/arglearn-memory-lifecycle.mjs` and adds the PostgreSQL Vault implementation.
- #120/#121 are stacked and modify `.github/workflows/memory-lifecycle.yml`, `package.json`, `src/memory/knowledge-vault.js`, `tests/arglearn-memory-lifecycle.mjs`, and additional scoring/recovery/evaluation files. These require an explicit file-level inclusion/supersession decision against #143.
- PR #125 changes the orchestration workflow and adds `20261017020000_tcs_service_role_grants.sql`; the runtime-role mapping remains unverified.

Ahead/behind counts are commit-graph facts relative to current main, not proof of content completeness or mergeability. For stacked PRs #120/#121, the ahead count includes inherited chain commits. Preserve the dependency order and do not merge stale/diverged branches directly.

## 6. Exact-head diagnostic limitations

The corrected PR #143 orchestration diagnostics explicitly report:
- The pre-effect `EXECUTION_INTENT` does not bind the execution ID later present in `VERIFIED_RESULT`.
- The existing TCS surface does not prove atomic, durable, cross-process single-use recovery admission bound to the interrupted execution.
- ArgCore 008's recovery interface does not accept the actual interrupted action identity in the tested path.
- Dependency-aware workflow resume is not implemented; unsupported dependencies are safely rejected before provider invocation.
- A persisted human-approval wait/resume lifecycle is not implemented.
- A real child-process interruption proves duplicate replay is prevented, but no orchestrator workflow-resume or lifecycle snapshot-restore entry point exists.
- Real remote-provider exactly-once semantics remain unproven.

These are real capability gaps, not artifact-storage failures. Preserve the fail-closed behavior; do not weaken replay or authority checks to make a resume test pass.

## 7. Next ordered actions

1. Inspect account-level GitHub Actions + Packages storage usage and identify the actual quota consumer.
2. Inventory retained artifacts across relevant repositories/runs; preserve accepted evidence and remove only verified obsolete artifacts if needed.
3. Reduce future artifact size/retention without dropping required evidence; wait for GitHub's usage recalculation.
4. Re-run the exact-head PR #143 workflows and confirm successful artifact retention.
5. Reconcile PR #114's execution identity/recovery-admission implementation against the exact-head diagnostics; decide the minimum bounded repair without changing ArgCore 008 or architecture.
6. Compare PR #119/#120/#121 against PR #143 to establish what is inherited, included, superseded, or still outstanding.
7. Reconcile PR #138 and PR #125 against current main in their own lanes; do not merge stale branches or stack chains blindly.
8. Re-run required exact-head tests after any authorized repair. Keep PR #143 draft/unmerged until its acceptance criteria pass and the operator separately authorizes a merge.

## 8. Protected boundaries and status vocabulary

- ArgCore 008: FROZEN.
- ARG and ARG-X architectures: FROZEN and separate.
- Production, Vercel configuration, deployment, production database mutation, and real-money operation: FROZEN / NOT AUTHORIZED.
- PR #143: OPEN / DRAFT / UNMERGED.
- No merge, deployment, secret change, production migration, or destructive artifact deletion is authorized by this checkpoint.

Status:
- Persistence implementation: IMPLEMENTED.
- Corrected-head test steps: TESTED / PASS at the inspected boundaries.
- Exact-head workflows: NOT CI-VERIFIED as a complete set; two workflows pass and two fail at artifact upload.
- Exact-head retained evidence artifacts: NOT RETAINED.
- Dependency-aware resume and recovery authority: NOT PROVEN.
- Overall ARG Functional v1: IN PROGRESS.

This checkpoint supersedes the 2026-11-26 current-status claims only where they conflict with the corrected 2026-11-29 evidence. The 2026-11-26 checkpoint remains preserved as historical evidence.


---

## 9. Post-repair verification addendum — 2026-11-30 (America/Edmonton)

This addendum supersedes the earlier current-status statements in this checkpoint only for the repaired PR #143 head below. Earlier findings and failed-run evidence remain historical records of the prior commit and are not rewritten.

### 9.1 Exact source state

- Runtime repository: `Kelziejordan/Arg`
- PR: [#143 — ARG Functional v1 persistence integration](https://github.com/Kelziejordan/Arg/pull/143)
- Branch: `work/arg-functional-v1-persistence-001`
- Baseline verified before implementation: `0017b5cc139dc7d493b27ecb6345889ea3c5115b`
- Repaired and CI-verified head: `76f4f9f2e01b060567c5a3054fe85148650da2a3`
- PR state: OPEN / DRAFT / UNMERGED.
- ArgCore dependency: `@kelziejordan/argcore@1.0.0-argcore-008` — unchanged and FROZEN.

### 9.2 Repairs implemented

1. PostgreSQL TCS now derives its execution identity from the same canonical task/correlation function used by the orchestrator. It validates that the durable EXECUTION_INTENT state carries the same task and execution ID.
2. PostgreSQL now supports single-use recovery admission backed by an additive table with unique recovery and execution identities. The operation validates source evidence and the exact interrupted intent, rejects mismatched/repeated/competing attempts, and writes an immutable `RECOVERY_ADMISSION_CLAIMED` TCS event in the same transaction.
3. Integration tests assert identity agreement across the PostgreSQL claim, EXECUTION_INTENT and VERIFIED_RESULT records; mismatch/repeat/competition rejection; and fresh-process restart persistence.
4. The Orchestration CI workflow applies the new migration only to its disposable PostgreSQL service.

Changed files:
- `src/tcs/postgres-adapter.js`
- `tests/tcs-postgres-integration.mjs`
- `supabase/migrations/20261130010000_tcs_recovery_admission.sql`
- `.github/workflows/orchestration.yml`

The implementation is additive and did not change ArgCore 008, the accepted architecture, production settings, or production databases.

### 9.3 Exact-head CI evidence

All four workflows completed SUCCESS against `76f4f9f2e01b060567c5a3054fe85148650da2a3`:

| Workflow | Run | Conclusion |
|---|---:|---|
| Arg Orchestration CI | [46565559425](https://github.com/Kelziejordan/Arg/actions/runs/46565559425) | SUCCESS |
| ArgOS Proof Spine | [46565559525](https://github.com/Kelziejordan/Arg/actions/runs/46565559525) | SUCCESS |
| Arg B1 Denial Boundary | [46565559444](https://github.com/Kelziejordan/Arg/actions/runs/46565559444) | SUCCESS |
| ArgOS Memory Lifecycle | [46565561352](https://github.com/Kelziejordan/Arg/actions/runs/46565561352) | SUCCESS |

The real PostgreSQL integration log reports:

`PASS: PostgreSQL TCS canonical execution identity, recovery admission single-use/concurrency/restart/mismatch, claims, transitions, hash-chain validation, and fail-closed`.

The same workflow also passed PostgreSQL Knowledge Vault restart/replay, Companion bootstrap, and Companion real-browser PostgreSQL/fresh-process proof.

### 9.4 Retained evidence

Orchestration CI run `46565559425` retained:
- `companion-postgres-evidence-46565559425-1` — 213,763 bytes; artifact ID `15447975965`.
- `digital-hands-evidence-46565559425-1` — 49,574 bytes.

Both artifacts were present and unexpired at verification; recorded expiry is 2026-12-31. Evidence upload is therefore restored for these workflow outputs. This does not constitute an account-wide storage inventory.

### 9.5 Corrected proof boundary

- Canonical PostgreSQL execution identity: IMPLEMENTED / TESTED / CI-VERIFIED at the adapter and integration-test boundary.
- PostgreSQL single-use recovery admission: IMPLEMENTED / TESTED / CI-VERIFIED for target binding, mismatch/repeat rejection, competing-attempt exclusion, and fresh-process restart persistence.
- Recovery admission is durable admission evidence only. It does not authorize replay of an external action whose outcome is unknown.
- Full ArgCore 008 recovery-authorization binding to the actual interrupted external action remains NOT PROVEN.
- Orchestrator workflow resume, dependency-aware continuation, persisted human-approval wait/resume, and remote-provider exactly-once semantics remain NOT PROVEN.
- Production database role/grant compatibility, production migration, deployment, and production behavior remain NOT PROVEN / NOT AUTHORIZED.
- Independent second-AI cross-audit remains OUTSTANDING.

### 9.6 Current disposition

- PR #143: OPEN / DRAFT / UNMERGED.
- ArgCore 008: FROZEN.
- Accepted ARG architecture: FROZEN.
- Production, deployment, production database mutation, and spending: FROZEN.
- Implementation: IMPLEMENTED.
- Tests: TESTED.
- Exact-head workflows: CI-VERIFIED.
- Retained workflow artifacts: VERIFIED PRESENT.
- Merged: NO.
- Deployed: NO.
- Proven in production: NO.
- ARG Functional v1 overall: IN PROGRESS.

Next action: complete the independent second-AI cross-audit of exact head `76f4f9f2e01b060567c5a3054fe85148650da2a3`, disposition findings, and request a separate merge decision. Production validation remains a separate later gate.


---

## 10. Timeout replay-safety and production permission gate — 2026-12-01

This is an append-only update. It records work on the current PR #143 head and does not rewrite the 2026-11-29/30 evidence above.

### 10.1 Exact runtime state

- ARG PR: [#143](https://github.com/Kelziejordan/Arg/pull/143)
- Branch: `work/arg-functional-v1-persistence-001`
- Current head at this record: `2a6bd2fdddcd2d07d01f2fc6d62661124146949c`
- PR state verified: OPEN / DRAFT / UNMERGED.
- ArgCore 008, accepted architecture, production database, deployment and spending remain FROZEN.

### 10.2 Timeout retry repair

The independent review identified that the execution core could retry a timeout after the external provider may already have performed the effect.

The repair now:
- Preserves the explicit `effectStarted` signal from provider errors.
- Allows retry only when the provider explicitly establishes `effectStarted === false`, or the adapter declares a provider-enforced idempotency contract.
- Supplies the same deterministic request ID as `idempotencyKey` on every attempt.
- Leaves ambiguous timeout outcomes non-retryable by default because timeout does not establish whether the external effect occurred.
- Does not enable provider-enforced idempotency for any real provider adapter merely by assumption.

Regression coverage added:
- A provider records an external effect and then times out; configured retries are present, but the provider is invoked once and the external effect count remains one.
- A provider explicitly rejects before effect start; a retry is permitted and succeeds.
- An idempotent test adapter receives the same non-empty idempotency key on both attempts.

A first CI attempt exposed a test-fixture defect: the shared test provider did not propagate the explicit `effectStarted` field. That fixture was corrected in commit `2a6bd2fdddcd2d07d01f2fc6d62661124146949c`. The earlier failed run is retained as evidence; it is not relabeled as passing.

At the time of this addendum, exact-head workflows for `2a6bd2fdddcd2d07d01f2fc6d62661124146949c` were still running. Final conclusions must be updated only after all relevant workflow runs complete.

### 10.3 Production database permission requirements — NOT VERIFIED / NO PRODUCTION CHANGE

The inspected migrations revoke privileges from `public`, `anon`, and `authenticated`, enable RLS, and explicitly defer service-role grants to a separate deployment review. Therefore disposable PostgreSQL CI does not prove that the production runtime role can safely operate the TCS tables.

Before any separately authorized production activation, inspect the actual runtime role and effective inherited privileges. The permission review must establish:

| Object | Runtime operations required by inspected adapter | Restrictions to verify |
|---|---|---|
| `tcs_execution_claims` | SELECT, INSERT, UPDATE of claim status | No DELETE or TRUNCATE; no ownership/superuser/bypass path beyond the approved service role |
| `tcs_journal_events` | SELECT, INSERT | No UPDATE, DELETE, or TRUNCATE |
| `tcs_journal_head` | SELECT, UPDATE (journal insert triggers advance the singleton head) | No DELETE or TRUNCATE; update only through the approved runtime path |
| `tcs_recovery_admissions` | SELECT, INSERT | No UPDATE, DELETE, or TRUNCATE |

Additional checks:
- Confirm the intended runtime database role, its memberships, inherited grants, ownership, and effective privileges; do not infer these from a role name.
- Confirm RLS is enabled and that the chosen service-role access path behaves as intended.
- Confirm append-only trigger protections and unique constraints remain active.
- Explicitly inspect `TRUNCATE` privilege because row-level UPDATE/DELETE triggers do not protect against TRUNCATE.
- Ensure the application runtime role cannot disable triggers, alter tables, drop tables, or assume a more privileged role.
- Validate migration ordering and idempotence in a disposable environment before any production migration proposal.
- Record the exact role, grants, catalog query outputs, migration version, and test evidence before claiming production compatibility.

This is a requirements checklist derived from the current adapter SQL and migration definitions, not proof that the production grants are correct. No production connection, grant, migration, or database mutation was performed or authorized.

### 10.4 Current disposition

- Timeout retry safety: IMPLEMENTED; exact-head CI verification pending at the time of writing.
- PostgreSQL identity and recovery admission repairs: inherited from the prior CI-verified head; no changes to those repairs in this timeout patch.
- Production runtime grants and TRUNCATE protection: UNVERIFIED / NOT AUTHORIZED.
- PR #143: OPEN / DRAFT / UNMERGED.
- ARG Functional v1: IN PROGRESS.


### 10.5 Corrected exact-head CI result — 2026-12-01

The corrected final PR #143 head `2a6bd2fdddcd2d07d01f2fc6d62661124146949c` completed all four required workflows successfully:

| Workflow | Run | Conclusion |
|---|---:|---|
| Arg Orchestration CI | [46570125951](https://github.com/Kelziejordan/Arg/actions/runs/46570125951) | SUCCESS |
| ArgOS Proof Spine | [46570125983](https://github.com/Kelziejordan/Arg/actions/runs/46570125983) | SUCCESS |
| Arg B1 Denial Boundary | [46570126001](https://github.com/Kelziejordan/Arg/actions/runs/46570126001) | SUCCESS |
| ArgOS Memory Lifecycle | [46570125932](https://github.com/Kelziejordan/Arg/actions/runs/46570125932) | SUCCESS |

The Orchestration CI orchestration job and PostgreSQL integration job both completed SUCCESS. The job log explicitly reports `[GREEN] V2.1 provider execution core contract satisfied`. The PostgreSQL log reports successful canonical execution identity, recovery admission single-use/concurrency/restart/mismatch, TCS hash-chain and fail-closed tests; Knowledge Vault restart/replay; and Companion/PostgreSQL/browser/fresh-process proofs.

Exact-head retained artifacts:
- Companion PostgreSQL evidence: 214,186 bytes; artifact ID `15450016274`; expires 2026-12-31.
- Digital Hands evidence: 49,571 bytes; artifact ID `15449781888`; expires 2026-12-31.
- ArgOS Proof Spine: 1,243 bytes; artifact ID `15450056225`; expires 2027-03-01.

The earlier intermediate-head Memory Lifecycle failure is retained as historical evidence. It exposed the test fixture failing to propagate `effectStarted`; the fixture was corrected and all four workflows passed at the final head above.

### 10.6 Final disposition for this repair

- Timeout replay safeguard: IMPLEMENTED / TESTED / CI-VERIFIED at the bounded execution-core contract.
- Explicit pre-effect retry boundary: TESTED.
- Stable idempotency-key handoff for an adapter declaring provider-enforced idempotency: TESTED with a controlled adapter fixture. No real remote provider's idempotency semantics are claimed PROVEN.
- PostgreSQL identity and recovery admission: prior implementation remains CI-VERIFIED at the adapter/integration boundary.
- Production runtime grants, RLS behavior, role escalation and TRUNCATE protection: UNVERIFIED / NOT AUTHORIZED.
- Production migration, deployment and production behavior: NOT DONE / NOT PROVEN.
- PR #143: OPEN / DRAFT / UNMERGED.
- ArgCore 008 and accepted architecture: FROZEN.
- ARG Functional v1 overall: IN PROGRESS; full acceptance and independent follow-up review remain outstanding.
