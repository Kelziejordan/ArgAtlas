# ARG Functional v1 — PostgreSQL repair and exact-head verification

Date: 2026-11-30 (America/Edmonton)
Status: IMPLEMENTED / TESTED / CI-VERIFIED / PR DRAFT / NOT MERGED / NOT DEPLOYED

## Objective and authority

Complete two narrow repairs on the existing ARG PR #143 branch:
1. Make PostgreSQL execution identity agree with the orchestrator's canonical task/correlation identity.
2. Add PostgreSQL-backed, durable, single-use recovery admission with mismatch/replay/competition/restart tests.

Authorized boundaries:
- Repository: `Kelziejordan/Arg`
- PR: #143, kept OPEN / DRAFT / UNMERGED
- Branch: `work/arg-functional-v1-persistence-001`
- Baseline head before work: `0017b5cc139dc7d493b27ecb6345889ea3c5115b`
- Verified resulting head: `76f4f9f2e01b060567c5a3054fe85148650da2a3`

No ArgCore 008, architecture, production configuration, production database, deployment, merge, spending, or evidence-deletion changes were authorized or performed.

## Implementation

Files changed on PR #143:
- `src/tcs/postgres-adapter.js`: PostgreSQL claims now derive execution ID from the shared canonical task/correlation function and reject mismatched intent state. Added atomic PostgreSQL recovery admission with target/source validation, unique recovery/execution identity, append-only TCS admission evidence, and fail-closed mismatch/replay handling.
- `tests/tcs-postgres-integration.mjs`: added identity agreement, duplicate/mismatch rejection, competing admission exclusion, fresh-process restart, and persisted TCS event assertions.
- `supabase/migrations/20261130010000_tcs_recovery_admission.sql`: additive admission table, unique constraints, RLS/revocation, and immutable-record trigger.
- `.github/workflows/orchestration.yml`: applies the new migration only to the disposable PostgreSQL service used by CI.

Commits created:
- `f5dce6f0e1f16c750e406ca5a8fd45e7714c6285`
- `bf21c94b63e80034699777fecfecab941511048a`
- `76f4f9f2e01b060567c5a3054fe85148650da2a3`

## Exact-head CI evidence

All four workflows completed successfully against `76f4f9f2e01b060567c5a3054fe85148650da2a3`:
- Orchestration CI: [46565559425](https://github.com/Kelziejordan/Arg/actions/runs/46565559425) — SUCCESS.
- Proof Spine: [46565559525](https://github.com/Kelziejordan/Arg/actions/runs/46565559525) — SUCCESS.
- B1 Denial Boundary: [46565559444](https://github.com/Kelziejordan/Arg/actions/runs/46565559444) — SUCCESS.
- Memory Lifecycle: [46565561352](https://github.com/Kelziejordan/Arg/actions/runs/46565561352) — SUCCESS.

The real PostgreSQL adversarial integration suite emitted:
`PASS: PostgreSQL TCS canonical execution identity, recovery admission single-use/concurrency/restart/mismatch, claims, transitions, hash-chain validation, and fail-closed`.

The same Orchestration CI job passed PostgreSQL Knowledge Vault restart/replay, Companion bootstrap, real-browser PostgreSQL end-to-end proof, and retained its Companion and Digital Hands evidence artifacts:
- `companion-postgres-evidence-46565559425-1` — 213,763 bytes; artifact ID 15447975965.
- `digital-hands-evidence-46565559425-1` — 49,574 bytes.
Both were unexpired at verification; recorded expiry 2026-12-31.

## Verified limits and remaining work

- PostgreSQL canonical execution identity: IMPLEMENTED / TESTED / CI-VERIFIED at the adapter and integration-test boundary.
- PostgreSQL single-use recovery admission: IMPLEMENTED / TESTED / CI-VERIFIED for target binding, mismatch/repeat rejection, competing-attempt exclusion, and fresh-process restart persistence.
- Recovery admission is evidence/consumption state only. It does not authorize replay of an external effect with an unknown outcome.
- Full ArgCore 008 recovery-authorization binding to the actual interrupted external action remains NOT PROVEN; no ArgCore change was made.
- Orchestrator-level workflow resume, dependency-aware continuation, and persisted human-approval wait/resume remain NOT PROVEN.
- Production database role/grant compatibility, production migration, deployment, and real remote-provider exactly-once semantics remain NOT PROVEN / NOT AUTHORIZED.
- Independent second-AI cross-audit remains outstanding.

## Disposition and next action

PR #143 remains draft, open, and unmerged. ArgCore 008, architecture, production, spending, and deployment remain frozen. Do not merge or deploy without a separate operator decision.

Next: complete an independent second-AI cross-audit of the exact resulting commit, reconcile any findings, then present a separate merge decision. Production validation remains a later independent gate.
