# ARG PR Portfolio Reconciliation — 2026-12-01

Status: CURRENT RECONCILIATION SNAPSHOT
Scope: Original ARG ecosystem repositories only — Arg, ArgCore, ArgLearn, ArgAtlas
Runtime baseline: Arg main `9158fdec5f7cad33727b443dcb110ed958b8ab6f`
Active candidate: Arg PR #143 at `651932b429fc5b16e79ae2445e8d92cf1a4bf9c4`
Authority: ArgCore 008 FROZEN
Production, Vercel configuration, production database, and spending: FROZEN

## 1. PR disposition rule

A PR is not resolved merely because it is green, open, closed, or old. Each PR must have a declared role and one explicit disposition:

1. **INTEGRATED** — its required behavior is present in an accepted candidate or merged baseline, with exact-commit evidence.
2. **MERGED / VERIFIED** — merged to its intended base and verified after integration.
3. **SUPERSEDED** — a named replacement contains the required behavior; unique changes are accounted for; the old branch is preserved.
4. **DEFERRED UTILITY** — useful but not required for the active wheel; its limits, dependencies, and re-entry gate are recorded.
5. **BLOCKED** — a specific missing proof, review, access, or authorization prevents acceptance.

The wheel does not require every utility PR to receive production-level polish. It does require every PR to function at its declared boundary, preserve authority and evidence, and connect safely to its intended interface. No PR should remain open by accident or be merged simply to clear a list.

For every PR, reconcile: purpose, owning repository, head/base, dependency/stack, changed files, exact-head CI, review findings, retained evidence, deployment side effects, overlap, and final disposition.

## 2. Current open PR inventory

| Repository / PR | Head | Evidence and current finding | Disposition |
|---|---|---|---|
| Arg [#143](https://github.com/Kelziejordan/Arg/pull/143) | `651932b` | Four exact-head workflows PASS; bounded Companion, Governor/ArgCore 008, Playwright, PostgreSQL TCS and Knowledge Vault path retained. No submitted review. Recovery authorization binding, workflow resume, economic preflight on planning-provider calls, physical phone acceptance, and production behavior remain unproven. No package lockfile; CI uses npm install. | **ACTIVE V1 CANDIDATE.** Keep draft/unmerged until the full agreed acceptance and independent review pass. |
| Arg [#144](https://github.com/Kelziejordan/Arg/pull/144) | `244616a` | Two exact-head workflows PASS for injected-adapter coordinator contract. Missing implementer/reviewer identity can pass; missing findings can be treated as clean. No live GitHub, independent reviewer, or durable TCS adapters. | **DEFERRED.** Do not merge or claim live development-orchestrator capability. |
| Arg [#142](https://github.com/Kelziejordan/Arg/pull/142) | `1b4619a` | Four workflows PASS on its exact head. It is an older consolidated Companion candidate. #143 supersedes its active v1 path and additionally disables the generic execute route with HTTP 503. #142's Vercel config change (serverless Chromium includeFiles / conversation duration) is not in #143; deployment configuration remains frozen and unpromoted. | **SUPERSEDED CANDIDATE, WITH DEPLOYMENT CONFIG HELD AS UNPROMOTED.** Verify no unique runtime behavior remains before closing; do not merge independently. |
| Arg [#138](https://github.com/Kelziejordan/Arg/pull/138) | `7a378bd` | Authority-continuity documentation/test guard. Test execution reached the artifact-upload stage, but overall workflows failed because GitHub Actions artifact storage quota was exceeded. The guard is absent from #143's current package.json/test:all. Branch base is behind current main. | **REQUIRED UTILITY RECONCILIATION.** Reconcile/port the guard or retain it as a separate PR; obtain exact-head green CI before acceptance. No ARG branch push until Preview containment is verified. |
| Arg [#137](https://github.com/Kelziejordan/Arg/pull/137) | `69bfb0a` | Documentation-only repository role/boundary map. All four Arg workflows PASS on its exact head; no review recorded. | **LOW-RISK DOCUMENTATION UTILITY.** Cross-check consistency with ArgCore, ArgLearn, and ArgAtlas role declarations; then explicitly accept or supersede. |
| Arg [#128](https://github.com/Kelziejordan/Arg/pull/128) | `3afcaa7` | Four workflows PASS. Opportunity Branch / Communication Bus is a separate domain utility. Its branch is stale/non-mergeable against the current baseline; recorded scope does not establish completed Preview POST or durable live opportunity end-to-end proof. No review recorded. | **DEFERRED DOMAIN UTILITY.** Preserve; do not merge into the Functional v1 critical path. Reconcile its base and live proof only when this domain is selected. |
| Arg [#125](https://github.com/Kelziejordan/Arg/pull/125) | `b851578` | Dedicated disposable-PostgreSQL permissions job PASS: 16 assertion groups, including append-only journal, TRUNCATE denial, sequence limits, claim transitions, RLS, client-role denial, and affiliate-ledger non-interference. Other workflows failed at ArgLearn private dependency installation because the read token was unavailable. Actual production runtime-role mapping remains unverified. | **BLOCKED PRODUCTION-SECURITY UTILITY.** Keep draft. No production migration or role mutation. Verify the actual runtime DB role before any grant decision. |
| Arg [#121](https://github.com/Kelziejordan/Arg/pull/121) | `26196b6` | Two workflows PASS. Stacked on #120; retains paired five-case learning-evaluation artifacts and negative controls using a controlled local provider. Not general learning-effectiveness proof. | **DEFERRED STACKED UTILITY.** Reconcile only after #119/#120 disposition; do not merge independently. |
| Arg [#120](https://github.com/Kelziejordan/Arg/pull/120) | `36fe1af` | Two workflows PASS. Stacked on #119; adds scoring tests, read-only crash-recovery diagnostics, and a controlled evaluation harness. It does not prove calibrated scoring, automatic repair, or general learning effectiveness. | **DEFERRED STACKED UTILITY.** Preserve evidence; reconcile after #119. |
| Arg [#119](https://github.com/Kelziejordan/Arg/pull/119) | `18e404a` | Four workflows PASS, but an unresolved, non-outdated Codex P2 review thread identifies a race: identical concurrent protected-memory captures can incorrectly return IDENTITY_COLLISION instead of the existing record. The current #143 file-backed Knowledge Vault does not contain the #119 unique-key append change. | **OPEN REVIEW FINDING — NOT ACCEPTED.** Restore idempotent same-identity behavior or explicitly disposition this boundary against v1 acceptance. |
| Arg [#115](https://github.com/Kelziejordan/Arg/pull/115) | `db404b5` | Orchestration and B1 workflows PASS; Proof Spine FAILS an ACL lifecycle assertion (`error` instead of `success`). The discovery module uses caller-supplied callbacks, is not wired into the orchestrator, and has no durable branch state or restart/resume. | **DEFERRED EXPERIMENTAL UTILITY.** Do not merge. Revisit only when durable discovery integration is selected. |
| Arg [#114](https://github.com/Kelziejordan/Arg/pull/114) | `2d3e640` | Three workflows PASS on the older branch. Its canonical execution-ID helper is byte-identical to the helper in #143. #143 now has PostgreSQL execution identity and recovery-admission coverage, but the older PR's other source/tests differ and require file-level disposition. | **PARTIALLY ABSORBED BY #143.** Do not merge separately. Finish source/test equivalence review, then close as superseded or port only a demonstrated missing behavior. |
| ArgCore [#14](https://github.com/Kelziejordan/ArgCore/pull/14) | `0e2f5d6` | Documentation-only repository role declaration. ArgCore CI and Recovery Continuity workflows PASS on its exact head; no review recorded. | **DOCUMENTATION UTILITY.** ArgCore 008 package and constitutional code remain frozen; review wording only, no runtime or release changes. |
| ArgLearn [#3](https://github.com/Kelziejordan/ArgLearn/pull/3) | `557592b` | Documentation-only analytical role declaration. ArgLearn Lifecycle workflow PASS on its exact head; no review recorded. | **DOCUMENTATION UTILITY.** Verify alignment with Arg and ArgAtlas boundaries; no self-authorizing runtime behavior. |
| ArgAtlas [#4](https://github.com/Kelziejordan/ArgAtlas/pull/4) | `e448e61` | Continuity protocol branch has two unresolved, non-outdated P2 review threads: stale/conflicting active gate state, and the second-AI audit policy being marked active before its own audit. Its master state also references an older #143 head. No CI workflows are configured for this docs-only repository. | **BLOCKED DOCUMENTATION / GOVERNANCE REVIEW.** Do not merge until both findings and current-state conflicts are resolved. Do not claim the unaudited policy is accepted. |
| ArgAtlas [#5](https://github.com/Kelziejordan/ArgAtlas/pull/5) | Current certification branch; advanced by this reconciliation (read exact head from live PR metadata) | Current Functional v1 certification record. This portfolio register, README pointer, active-gate wording, and Preview status were updated on this branch. No CI workflows are configured for this docs-only repository. | **ACTIVE CERTIFICATION RECORD.** Keep draft/unmerged pending review and operator authorization. |

## 3. Closed, unmerged PR lineage and preserved utility work

- Arg #127 was explicitly superseded by #126; its useful combined proof was carried into the stronger Companion UI/browser/PostgreSQL test.
- Arg #126, #129, and #140 were explicitly closed as superseded by consolidated candidate #142. Their branches remain preserved. #143 is the later Functional v1 candidate.
- Arg #141 was an isolated verification-only candidate and was closed without merge; it was not a runtime delivery PR.
- Arg #139's November 4 PR register was superseded by the later ArgAtlas continuity addendum. That addendum itself still has unresolved review findings in #4.
- Arg #136 was not adopted because its single-active-objective rule conflicted with the operator's requirement that independent non-blocking lanes progress in parallel.
- Arg #130 is a preserved, closed, unmerged paper-trading foundation. Its feed, journal, paper-broker, risk/accounting, and strategy-evaluation tests passed at its recorded commit, but the CLI had not completed a live Kraken capture and no live paper session was claimed. Keep it as a future trading utility; it is not part of current Functional v1 certification.
- Merged foundations include Arg #118 (ArgLearn/Knowledge Vault lifecycle), #124 (PostgreSQL TCS persistence), and #116/#117 (DigitalHands evidence retention/restart proof). Their merged status does not imply the full canonical lifecycle is proven.

Closed PRs are not deleted or erased. Their commits and evidence remain historical provenance. Reopen only if a current acceptance requirement or a demonstrated missing dependency requires it.

## 4. Vercel and deployment containment

Read-only Vercel project inspection returned no `previewDeploymentsDisabled` field. The deployment-history query returned zero deployments for the checked branches:

- `verify/arg-personal-operator-v1-2026-11-11` (#142)
- `work/arg-functional-v1-persistence-001` (#143)
- `work/governed-multi-agent-verification-loop-001` (#144)

This proves only that no deployments were returned for those branch filters at inspection time. It does **not** prove automatic Preview deployments are disabled. PR #140's own record documents earlier automatic Preview deployments.

Disposition: Vercel Preview-disable state remains **UNVERIFIED**. No Vercel setting was changed. Do not push further ARG repository commits or trigger Preview/Production until the disable setting is independently verified. The #142 serverless Chromium Vercel config remains unpromoted and separate from the current #143 source candidate.

## 5. Wheel assembly order

1. Finish the active #143 Functional v1 acceptance and independent review.
2. Reconcile #114's identity/recovery contribution against #143; do not duplicate or discard useful behavior.
3. Disposition #119's unresolved protected-memory idempotency finding and the dependent #120/#121 stack.
4. Preserve #138's authority-continuity guard and complete its exact-head workflow/artifact gate.
5. Keep #125's least-privilege database migration blocked until the real runtime role is identified; production remains frozen.
6. Keep #115 and #128 as separate utilities until their own integration and restart/live-evidence requirements are selected.
7. Close or formally supersede #142 only after unique code/configuration differences are recorded.
8. Reconcile documentation PRs #137, ArgCore #14, ArgLearn #3, and ArgAtlas #4 without changing frozen runtime contracts.
9. Keep #144 and ARG-X deferred.

A utility PR can remain less polished than the central runtime, but it cannot be represented as integrated or proven when it is not. A deferred PR must have a reason and a re-entry condition.

## 6. Protected boundaries and result

- No ARG runtime source was changed by this portfolio reconciliation.
- No ArgCore 008 package, source, or release was changed.
- No PR was merged or closed.
- No ARG repository branch was pushed.
- No Vercel setting, Preview, or Production deployment was changed or initiated.
- No production database, migration, role, or secret was changed.
- No paid provider call or spending occurred.
- ARG-X remains separate and deferred.

Current result: **PR PORTFOLIO RECONCILED AT THE INVENTORY / EVIDENCE LEVEL; MULTIPLE PR DISPOSITIONS AND REPAIRS REMAIN OPEN.** This is not a claim that all PRs are complete.



## Live PR #143 addendum — 2026-12-13

This addendum supersedes only the #143 row's dated checkpoint above; all other PR rows remain a historical 2026-12-01 inventory and have not been revalidated in this update.

- PR: [Arg #143](https://github.com/Kelziejordan/Arg/pull/143), OPEN / DRAFT / UNMERGED.
- Base: `main`, recorded base SHA `d9e7525e43335d83c752eac614fe48d7a8863faf`.
- Runtime/code checkpoint independently reviewed: `9dff57e4b298d93584c6173c7722a865d831e77a`.
- Documentation-only ledger commit added on PR branch: `c9c123a3bf96eee828471016c54c42c14e9308a7`; this is the current PR head at this addendum. Exact-head CI for this new documentation commit is NOT YET VERIFIED.
- Four required workflows passed on runtime/code checkpoint: runs `49007155336`, `49007155347`, `49007155352`, `49007155379`. Vercel status on that checkpoint was success. Do not transfer this claim to the later documentation-only head without checking its own status.
- Independent Codex review completed against runtime/code checkpoint. One outstanding P2 at `src/orchestration/learning-enabled-orchestrator.js:127`: `result.summary.latencyMs` is not present in the normal orchestrator summary; derive measured latency from provider results or observation. Finding remains OPEN / UNRESOLVED.
- Physical-device acceptance remains NOT DONE.
- Operator local bootstrap event text is operator-supplied, not independently read from TCS. Its checkpoint executionId differs from the intent/result executionId; retain as UNVERIFIED until original TCS records and contract establish whether the difference is legitimate. MHTML is a page snapshot, not raw TCS evidence.
- PR metadata reports 70 changed files and mergeable=false at the time of inspection. PR remains draft and unmerged. No merge, deployment, production mutation, or spending was performed or authorized.

Disposition: ACTIVE V1 CANDIDATE / IN PROGRESS. Preserve; resolve the P2 and complete physical-device acceptance before final acceptance. No claim of complete Functional v1 certification.
