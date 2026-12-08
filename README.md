# ArgAtlas

ArgAtlas is the engineering continuity, provenance, canonical lifecycle, and architectural-memory authority for the Arg ecosystem.

It preserves what is known, what is evidenced, what remains uncertain, and what must be proven before an implementation or claim is promoted.

## Current project state

- [Master Project State](./MASTER_PROJECT_STATE.md) — current ecosystem authority and active engineering gate.
- [Project State](./PROJECT_STATE.md) — current ARG architecture, implementation status and proof boundaries.
- [ARG Functional v1 Status — 2026-12-08](./docs/ARG_FUNCTIONAL_V1_STATUS_2026-12-08.md) — current exact-head source and CI reconciliation.
- [ARG Functional v1 Certification — 2026-12-01](./docs/ARG_FUNCTIONAL_V1_CERTIFICATION_2026-12-01.md) — preserved historical exact-head evidence.
- [ARG Next Milestones](./docs/ARG_NEXT_MILESTONES_2026-12-02.md) — ordered execution register; the file's current contents are dated 2026-12-03.
- [ARG PR Portfolio Reconciliation — 2026-12-01](./docs/ARG_PR_PORTFOLIO_RECONCILIATION_2026-12-01.md) — historical PR inventory snapshot.

## Current execution position

ARG Functional v1 remains IN PROGRESS. The December 1 exact-head commit passed all four recorded workflows, but the current PR #143 branch has advanced to `8595c9460eee7a02466d1cc88c932b3a762fce70`, where two workflows pass and two fail. Do not describe the earlier all-green result as current-head certification.

M1's interface audit is complete per the operator's latest direction. The next M1 task is the narrow ARG-side adapter, followed by integration and retained proof. M1 and the paper-only M4 track may progress in parallel under the ordered milestone register.

ArgCore 008 and accepted architectures remain frozen. ARG-X remains separate. Production, external deployment, spending, and production database changes remain outside this work.

## Canonical lifecycle

[ACL-001](./docs/ACL-001-CANONICAL-INTELLIGENCE-LIFECYCLE.md) defines:

Intent -> Translation (ATL) -> Planning -> Execution -> Validation -> Observation -> Memory -> Next Intent

Recovery is a controlled exception path that rejoins through Observation. Learning is a governed feedback loop. Semantic ATL is the translation layer between Intent and Planning. The older `argos-atl` C-ABI/interface use remains a distinct forensic item.

## Continuity rule

ArgAtlas records evidence without promoting unsupported claims. Historical artifacts do not automatically override canonical architecture or current executable evidence. CONNECTED, IMPLEMENTED, and EXERCISED are not synonyms for PROVEN; each test proves only its exercised boundary.
