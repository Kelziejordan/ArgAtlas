# ARG Engineering Decision and Implementation Ledger

Status: ACTIVE OPERATING RECORD  
Owner: ARG project authority  
Applies to: ARG and ArgAtlas engineering work; ARG-X remains separate.

## Purpose

Prevent engineering decisions, useful discoveries, approved changes and deferred ideas from being lost across conversations. A conversation is a working surface, not the durable project record and not, by itself, implementation authorization.

## The lifecycle

1. **DISCOVERED** — An idea, defect, improvement, risk or decision appears in conversation, review, source inspection or test evidence.
2. **CAPTURED** — Record it in this ledger or a linked Opportunity Ticket. Include its source/context, problem, expected value, affected boundary and evidence status.
3. **CLASSIFIED** — Choose one disposition:
   - ACTIVE REPAIR — blocks agreed acceptance criteria; eligible for current authorized work.
   - ACCEPTED IMPLEMENTATION — explicitly approved and queued for implementation.
   - OPPORTUNITY / DEFERRED — valuable, but not part of the active objective; preserve a re-entry condition.
   - REJECTED / SUPERSEDED — retain a short reason so it is not repeatedly rediscovered.
   - UNVERIFIED — evidence is missing; investigate before proposing a repair.
4. **AUTHORIZED** — Confirm scope, target repository/branch, protected boundaries and any required spend/production/merge approval. Conversation agreement to explore is not automatically authorization to change protected systems.
5. **IMPLEMENTED** — Make the smallest evidence-backed change on the authorized branch. Record commit and changed paths.
6. **VERIFIED** — Run targeted tests, boundary tests and exact-head CI as required. Record exact commit, run IDs, results and retained evidence.
7. **REVIEWED** — Reconcile independent review findings against the exact candidate.
8. **DISPOSITIONED** — SHIP, FREEZE, DEFER, REJECT, or BLOCK with the reason and next condition.

## Conversation handling rule

At the end of a substantive engineering discussion, extract durable outcomes:
- decisions and constraints;
- accepted changes and their authorization;
- active defects and acceptance criteria;
- implementation candidates;
- deferred opportunities and their re-entry conditions;
- unresolved questions and missing evidence.

Do not dump entire conversations into project documentation. Preserve concise, traceable decisions and link the originating conversation/export only when a stable source reference exists. Never invent a conversation ID, evidence reference, test result or commit.

A useful idea is not discarded merely because it is not implemented immediately. It is captured and classified. A deferred item is revisited when its re-entry condition is met, when it blocks the active objective, or when the user explicitly reprioritizes it.

## Implementation commitment

The active milestone register identifies what is currently being implemented and its acceptance criteria. This ledger records the intake and disposition of discoveries. Each active item must point to:
- one objective or acceptance criterion;
- one repository and target branch;
- an authorization state;
- a test/evidence requirement;
- a current status and next action.

No implementation is complete merely because it was discussed or drafted. Report separately: CAPTURED, AUTHORIZED, IMPLEMENTED, TESTED, CI-VERIFIED, INTEGRATED, DEPLOYED, and PROVEN.

## Briefing contract

Every engineering briefing must answer, without boilerplate:
1. What changed since the last checkpoint (commit/path/evidence)?
2. What is working and retained?
3. What is being implemented now, and against which acceptance criterion?
4. What is queued but not yet implemented, and why?
5. What is blocked or deferred, and what condition releases it?
6. What is the next concrete action?

Do not repeatedly restate generic freeze boundaries unless a proposed action approaches them. State only the boundary relevant to the next action.

## Captured decision — ARG-owned execution gateway

- **Reference:** [ADR-0002 — ARG-Owned Execution Gateway via Reused Platform](./decisions/ADR-0002-ARG-OWNED-EXECUTION-GATEWAY-2026-12-23.md)
- **Captured:** 2026-12-23
- **Disposition:** DIRECTION ACCEPTED; IMPLEMENTATION DEFERRED.
- **Decision:** ARG will own its execution control plane and governance boundary, while preferring to adopt and adapt an established self-hostable execution platform instead of building the underlying gateway from scratch.
- **Candidate platforms:** OpenHands, Windmill, Dagu, and Hatchet are initial research candidates only; none is selected.
- **Re-entry condition:** Complete ARG Functional v1 certification, then perform a bounded platform comparison and proof of concept. Earlier reprioritization requires explicit owner direction.
- **Protected boundary:** No change to PR #143/F1–F10, ArgCore 008, production, credentials, or spending is authorized by this capture.

## Current operating anchors

- Primary objective: ARG Functional v1 certification.
- ArgCore 008 and accepted architecture: FROZEN.
- ARG-X: separate experimental system; no implicit integration.
- No protected merge, production change, external deployment, paid usage or irreversible action without explicit authorization.
- Preserve accepted work; repair only demonstrated gaps; no architecture expansion by implication.
- Current active work is defined by the latest ARG milestone register and the exact active PR checkpoint.
