# ARG Functional v1 — Current Status — 2026-12-08

Date: 2026-12-08
Status: IN PROGRESS — EXACT-HEAD CI VERIFIED; FINAL ACCEPTANCE OPEN

## Candidate identity

- Runtime repository: Kelziejordan/Arg
- PR #143: https://github.com/Kelziejordan/Arg/pull/143
- State: OPEN / DRAFT / UNMERGED
- Branch: work/arg-functional-v1-persistence-001
- Base: main at d9e7525e43335d83c752eac614fe48d7a8863faf
- Exact head: f57f17742496cd03ca2bfd1100ef4a81cb96549b

## Exact-head CI

All four required workflows passed on 2026-12-08 against the exact head above:

- Arg Orchestration CI — 48116047453 — SUCCESS
- ArgOS Memory Lifecycle — 48116047623 — SUCCESS
- ArgOS Proof Spine — 48116047741 — SUCCESS
- Arg B1 Denial Boundary — 48116047683 — SUCCESS

Both full-suite job logs explicitly show the production-like Companion economic-denial handler test passing. It verifies denial before provider adapter initialization, HTTP 503, denial TCS event append through an injected test fixture, zero provider factory calls, and zero provider execution calls.

## Implemented / tested boundaries

- PostgreSQL TCS and Knowledge Vault integration with fresh-process/restart and replay tests.
- Canonical execution identity and durable single-use recovery admission with PostgreSQL concurrency/restart/mismatch coverage.
- Companion Governor, principal/approval boundaries, durable pre-provider checkpoint and governed browser workflow at tested scope.
- Fail-closed ambiguous external-effect handling.
- Companion planning-provider economic preflight before provider adapter initialization.

## Remaining acceptance gates

- Independent OpenAI Codex review: requested on PR #143 against exact head f57f17742496cd03ca2bfd1100ef4a81cb96549b; findings pending.
- Trusted interruption detection and operational automatic resume: NOT PROVEN. Recovery admission is not a recovery supervisor and does not authorize replay of ambiguous external effects.
- Physical-device acceptance: NOT PROVEN; 390x844 Playwright evidence is browser emulation.
- Production DB grants/RLS, production migration, deployment, live provider behavior and production operation: NOT VERIFIED / NOT AUTHORIZED.
- Final acceptance register and exact-commit certification: OPEN.

## Protected scope

ArgCore 008 and accepted architecture remain frozen. Production, deployments, production DB changes, spending and live economic operations remain frozen/not authorized. ARG-X remains a separate experimental ecosystem and deferred. PR #143 remains draft/unmerged. No merge or deployment is authorized.

## Disposition

SHIP verified bounded implementation and exact-head CI evidence. FREEZE accepted boundaries. PROVE remaining criteria. Overall status: IN PROGRESS — ARG Functional v1 closure.
