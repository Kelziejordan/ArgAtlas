# Session 2026-12-01 — ARG Functional v1 timeout replay-safety

## Objective
Close the independent review finding that an ambiguous provider timeout could trigger another call within the same execution, while preserving production and architecture freeze.

## Source state
- ARG PR #143
- Branch: `work/arg-functional-v1-persistence-001`
- Head recorded: `2a6bd2fdddcd2d07d01f2fc6d62661124146949c`
- PR remains OPEN / DRAFT / UNMERGED.

## Work recorded
- Execution-core retries require explicit pre-effect proof or provider-enforced idempotency.
- Stable deterministic request ID is passed as idempotency key on every attempt.
- Regression tests: effect then timeout -> one provider call/one external effect; explicit pre-effect rejection -> retry allowed; idempotency adapter -> same key on retries.
- First CI attempt failed because the test helper did not preserve effectStarted. The fixture was corrected in the next commit; the failed run remains historical evidence.
- Exact-head CI for the recorded head was pending when this session note was written.

## Production permission gate
Required operations and restrictions are recorded in section 10.3 of the recovery reconciliation checkpoint. Production grants, roles, migrations, and database state were not accessed or changed.

## Boundaries
ArgCore 008, architecture, production, deployment, and spending remain frozen. No merge or deployment. ARG Functional v1 remains IN PROGRESS.
