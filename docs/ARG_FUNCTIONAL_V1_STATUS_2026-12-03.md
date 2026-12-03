# ARG Functional v1 — Current Source and CI Status

Date: 2026-12-03
Status: IN PROGRESS — CURRENT HEAD MIXED CI
Authority: Original ARG ecosystem only
Runtime repository: Kelziejordan/Arg
Continuity repository: Kelziejordan/ArgAtlas

## Purpose

This addendum records the live source state after the immutable 2026-12-01 certification checkpoint. It does not rewrite or invalidate the historical evidence at [ARG_FUNCTIONAL_V1_CERTIFICATION_2026-12-01.md](./ARG_FUNCTIONAL_V1_CERTIFICATION_2026-12-01.md).

## Exact source state

- Arg main: `d9e7525e43335d83c752eac614fe48d7a8863faf`.
- PR: [Arg #143](https://github.com/Kelziejordan/Arg/pull/143), OPEN / DRAFT / UNMERGED.
- Working branch: `work/arg-functional-v1-persistence-001`.
- Current branch head: `8595c9460eee7a02466d1cc88c932b3a762fce70`.
- Previous four-workflow passing head: `651932b429fc5b16e79ae2445e8d92cf1a4bf9c4`.
- Current PR mergeability: reported false.
- Current main-to-branch comparison: 110 commits ahead, 2 commits behind; merge base remains `9158fdec5f7cad33727b443dcb110ed958b8ab6f`.

The latest commit, `8595c9460eee7a02466d1cc88c932b3a762fce70`, changes the Companion provider-preflight authorization event to use the Companion task's canonical correlation ID rather than a prefixed correlation ID. This is a source fact, not a conclusion that the change is correct.

## Current exact-head workflow results

All four workflow runs below target current head `8595c9460eee7a02466d1cc88c932b3a762fce70`.

| Workflow | Run | Result | Observed failure boundary |
|---|---:|---|---|
| Arg B1 Denial Boundary | [47158688735](https://github.com/Kelziejordan/Arg/actions/runs/47158688735) | PASS | — |
| ArgOS Proof Spine | [47158688921](https://github.com/Kelziejordan/Arg/actions/runs/47158688921) | PASS | — |
| ArgOS Memory Lifecycle | [47158688704](https://github.com/Kelziejordan/Arg/actions/runs/47158688704) | FAIL | Complete ArgOS regression-suite step failed |
| Arg Orchestration CI | [47158688691](https://github.com/Kelziejordan/Arg/actions/runs/47158688691) | FAIL | Orchestration verification failed; PostgreSQL job's real Companion browser proof failed |

Within the failed Orchestration CI run, the PostgreSQL adversarial integration, Knowledge Vault restart/replay proof, and Companion-to-orchestrator fresh-process proof completed successfully before the real Companion browser proof failed. The orchestration job's Chromium launch compatibility step passed before its verification step failed.

The available job metadata identifies the failed steps but does not establish their root cause. Root cause is therefore UNVERIFIED. Do not infer a cause or make a repair until the failing logs and assertions are inspected.

## Historical exact-head evidence retained

Commit `651932b429fc5b16e79ae2445e8d92cf1a4bf9c4` passed all four workflows on 2026-12-01:

- Arg Orchestration CI — run [46575423616](https://github.com/Kelziejordan/Arg/actions/runs/46575423616).
- ArgOS Memory Lifecycle — run [46575423602](https://github.com/Kelziejordan/Arg/actions/runs/46575423602).
- ArgOS Proof Spine — run [46575423667](https://github.com/Kelziejordan/Arg/actions/runs/46575423667).
- Arg B1 Denial Boundary — run [46575423709](https://github.com/Kelziejordan/Arg/actions/runs/46575423709).

Those results remain valid for that exact commit. They do not establish that the later head `8595c9460eee7a02466d1cc88c932b3a762fce70` passes.

## Current disposition

- IMPLEMENTED: bounded Companion, persistence and governance source exists on PR #143.
- TESTED: historical and current test execution exists; current exact-head CI is mixed.
- CI-VERIFIED: the December 1 head only. The current December 3 head is NOT fully CI-VERIFIED.
- INTEGRATED: not merged into current Arg main.
- DEPLOYED: no.
- PROVEN IN PRODUCTION: no.

## Next gate

1. Inspect the exact failing logs and assertions for runs `47158688704` and `47158688691`.
2. Determine whether the latest correlation-ID change caused either regression; do not assume causation from timing alone.
3. Make only the smallest evidence-backed repair, with no more than two repair passes.
4. Re-run all four required workflows against one exact head and retain the resulting evidence.
5. Reconcile the two commits currently on Arg main that are absent from the PR branch before any merge decision.
6. Complete the independent second-AI review and disposition its findings.

## Protected boundaries

ArgCore 008 and accepted architectures remain frozen. ARG-X remains separate. No production migration, external deployment, production database mutation, credential change, paid provider call, real-money operation, or protected merge is authorized by this status record.

The generic execute route remains fail-closed as recorded in the exact-head certification evidence. Physical-device acceptance, live planning-provider execution and its economic preflight, general multi-node DAG scheduling, in-flight workflow resume, remote-provider exactly-once behavior, and production proof remain unverified unless separate exact evidence closes them.
