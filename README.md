# ArgAtlas

ArgAtlas is the engineering continuity, provenance, canonical lifecycle, and architectural-memory authority for the Arg ecosystem.

It preserves what is known, what is evidenced, what remains uncertain, and what must be proven before an implementation or claim is promoted.

## Current project state

- [Master Project State](./MASTER_PROJECT_STATE.md) — current ecosystem authority and active engineering gate.
- [Project State](./PROJECT_STATE.md) — preserved historical architecture snapshot; see Master Project State and the dated status record for current execution status.
- [ARG Functional v1 Status — 2026-12-08](./docs/ARG_FUNCTIONAL_V1_STATUS_2026-12-08.md) — current exact-head source and CI reconciliation.
- [ARG Functional v1 Certification — 2026-12-01](./docs/ARG_FUNCTIONAL_V1_CERTIFICATION_2026-12-01.md) — preserved historical exact-head evidence.
- [ARG Next Milestones](./docs/ARG_NEXT_MILESTONES_2026-12-02.md) — ordered execution register; the file's current contents are dated 2026-12-03.
- [ARG PR Portfolio Reconciliation — 2026-12-01](./docs/ARG_PR_PORTFOLIO_RECONCILIATION_2026-12-01.md) — historical PR inventory snapshot.

## Current execution position

ARG Functional v1 remains IN PROGRESS. The active candidate is Arg PR #143 at exact head `10200da23b5fc2a67d85df0c018459e8f5efb226`; all four required exact-head workflows passed (Orchestration CI, Memory Lifecycle, Proof Spine, and B1 Denial Boundary). The fresh Codex review is pending.

Automatic recovery/resume is explicitly excluded from Functional v1. Ambiguous external effects remain fail-closed and are never automatically replayed. Remaining gates are fresh independent review, physical-device acceptance, final acceptance-register closure, and exact-commit certification.

ArgCore 008 and accepted architectures remain frozen. ARG-X remains separate and deferred. Production, external deployment, paid provider calls, live economic operations, spending, and production database changes remain outside current authorization.

## Canonical lifecycle

[ACL-001](./docs/ACL-001-CANONICAL-INTELLIGENCE-LIFECYCLE.md) defines:

Intent -> Translation (ATL) -> Planning -> Execution -> Validation -> Observation -> Memory -> Next Intent

Recovery is a controlled exception path that rejoins through Observation. Learning is a governed feedback loop. Semantic ATL is the translation layer between Intent and Planning. The older `argos-atl` C-ABI/interface use remains a distinct forensic item.

## Continuity rule

ArgAtlas records evidence without promoting unsupported claims. Historical artifacts do not automatically override canonical architecture or current executable evidence. CONNECTED, IMPLEMENTED, and EXERCISED are not synonyms for PROVEN; each test proves only its exercised boundary.
