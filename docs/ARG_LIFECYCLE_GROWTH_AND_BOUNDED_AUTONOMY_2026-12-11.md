# ARG Lifecycle, Growth, and Bounded Autonomy

Date: 2026-12-11
Status: OPERATOR-ACCEPTED ARCHITECTURAL DIRECTION / DOCUMENTED PROPOSAL
Authority: Original ARG ecosystem only
Implementation status: NOT IMPLEMENTED AS A DISTINCT LIFECYCLE FRAMEWORK
Priority: DEFERRED UNTIL ARG FUNCTIONAL V1 ACCEPTANCE, except where existing v1 safety/acceptance requirements already apply

## 1. Purpose

ARG is intended to become a persistent, personal, capable AI organism: an independent system that can reason through interchangeable intelligence providers, preserve continuity, perceive its environment, use governed capabilities, act when authorized, learn from outcomes, and adapt as technology and operating conditions change.

The objective is not to reproduce ChatGPT's proprietary internal implementation or compete with it as a general AI service. The objective is to build an ongoing, customizable "mini-me" assistant experience whose continuity, memory, tools, identity, governance, and safety boundaries are owned by ARG.

ChatGPT or other external/local models may serve as intelligence providers. They are replaceable sources of reasoning capability; they are not the identity or constitutional authority of ARG.

This document records an architectural direction and maturity model. It does not authorize new subsystems, implementation expansion, production activity, or changes to ArgCore 008.

## 2. Core growth principle

ARG must be capable of changing throughout its lifetime without losing its identity, integrity, or ability to operate.

The objective is not a system that never changes. It is a system that can change its knowledge, behaviour, capabilities, and infrastructure in response to evidence and environmental change while preserving constitutional invariants and authority boundaries.

**ARG must be able to grow without becoming a different organism every time it grows.**

Protection must not become permanent confinement. ARG must receive meaningful opportunities to explore, operate, learn, and demonstrate capability in real environments. Those opportunities should expand progressively as reliability is demonstrated. Safety should enable responsible growth, not prevent all growth.

## 3. Conceptual organism analogy

The human-body analogy is a design aid, not a mandatory one-to-one subsystem map.

| Biological analogy | ARG concept | Intended responsibility |
|---|---|---|
| Skeleton / structural foundation | ArgCore | Constitutional and runtime invariants |
| Brain | Intelligence layer and providers | Reasoning, interpretation, planning |
| Nervous system | Communication Bus | Signals and coordination between components |
| Heart / central regulation | Governor | Governs permission and operational authority |
| Memory | Knowledge Vault and TCS | Retained knowledge and chronological evidence |
| Senses | Inputs and perception capabilities | Observe information and environmental state |
| Hands | DigitalHands | Perform authorized external digital actions |
| Learning and development | ArgLearn and governed feedback | Improve models, recommendations, and proposals |
| Specialist faculties | Domain capabilities such as ArgQuant | Specialized analysis and domain reasoning |
| Institutional memory | ArgAtlas | Preserve decisions, provenance, state, and engineering continuity |

The mapping must not be used to justify a new component merely because a biological analogy suggests one. Existing architecture and evidence take precedence.

## 4. Developmental maturity model

These are conceptual maturity stages, not scheduled releases, age claims, or new subsystems. Progression is earned by demonstrated capability, not by elapsed time or feature count.

### Stage 1 — Creation: foundation and identity
Establish constitutional invariants, governance, communication contracts, initial persistence, component identity, and evidence rules.

Question: What is ARG, and what must remain true as it changes?

### Stage 2 — Infancy: basic operation
Receive inputs, communicate, preserve state, perform bounded low-risk operations, and report outcomes accurately.

Question: Can ARG reliably perform its basic functions?

### Stage 3 — Childhood: learning
Retain relevant observations, recognize patterns, understand user preferences, and improve recommendations without automatically changing protected rules.

Question: What can ARG learn from experience, and how well can it distinguish evidence from assumption?

### Stage 4 — Adolescence: adaptation
Use different intelligence providers, add or replace specialist capabilities, respond to unfamiliar conditions, and adapt to failures and environmental changes.

Question: Can ARG adapt while preserving compatibility, continuity, and governance?

### Stage 5 — Adulthood: responsible independence
Coordinate complex tasks and operate within explicitly delegated authority, with durable evidence, bounded resource use, and reliable failure handling.

Question: Can ARG operate responsibly without requiring unnecessary human intervention for every low-risk step?

### Stage 6 — Maturity: teaching and contribution
Explain its knowledge, help other components, propose capability improvements, and contribute verified methods to the wider ecosystem.

Question: Can ARG help improve other parts of the ecosystem without claiming authority it does not possess?

### Stage 7 — Legacy: longevity
Preserve identity and institutional knowledge through provider replacement, component retirement, schema evolution, data migration, infrastructure replacement, and future technology changes.

Question: Can ARG replace almost everything around itself while preserving the knowledge, identity, and principles that make it ARG?

## 5. Learning and change lifecycle

The lifecycle separates learning from authorization and implementation:

1. **Observe** — collect information from permitted sources and environments.
2. **Remember** — retain relevant information with provenance, context, and appropriate lifecycle controls.
3. **Learn** — identify patterns, evaluate evidence, and improve recommendations.
4. **Propose** — suggest changes to knowledge, behaviour, capabilities, or infrastructure.
5. **Authorize** — obtain the level of approval required by the impact and risk.
6. **Change** — implement the authorized change through controlled, versioned processes.
7. **Verify** — test the result, compatibility, security, and constitutional invariants; retain evidence.
8. **Monitor** — observe real operation after release, detect regressions, and support rollback or containment where appropriate.

Learning does not itself grant permission to change. Authorization does not itself prove a change is safe. Verification and operational observation remain necessary.

## 6. Graduated opportunity and bounded autonomy

ARG must not be overprotected to the point that it cannot demonstrate what it can do. A system tested only in a sandbox may be safe in that sandbox yet unproven in the world it is intended to serve.

The answer is graduated opportunity, not unrestricted autonomy.

Possible operating levels:

- **Level 0 — Observe:** Read permitted information; no external side effects.
- **Level 1 — Recommend:** Analyze and propose actions; human decides.
- **Level 2 — Simulated / sandboxed:** Exercise capabilities against fixtures, mocks, or isolated environments.
- **Level 3 — Bounded real-world operation:** Perform explicitly allowlisted, low-impact actions within defined resource, target, time, and rate limits; preserve evidence and stop on uncertainty.
- **Level 4 — Delegated operation:** Perform a defined class of reversible operations under pre-authorized policy, with monitoring, budgets, revocation, and escalation conditions.
- **Level 5 — High-impact or irreversible operation:** Require explicit human authorization at the point of action unless a separately approved policy defines a narrowly bounded delegation.

These levels are a proposed policy vocabulary, not an implemented ARG permission system. They must map onto existing Governor, identity, approval, TCS, and execution contracts rather than create a parallel authority framework.

Promotion between levels requires evidence appropriate to the capability: repeatable tests, boundary and denial tests, operational history, failure handling, resource controls, provenance, and a clear rollback or containment strategy. A capability may be allowed to operate at a lower level while a higher level remains unproven.

Low-risk observation and exploration should not require needless approval if already within an explicit policy boundary. Consequential actions, external side effects, sensitive data access, material spending, and irreversible changes require stronger authorization.

If evidence is missing, authority is ambiguous, or the external outcome is uncertain, ARG must fail closed at the relevant boundary. Fail-closed behaviour must not be misrepresented as proof that the capability is mature; it is a safety control while maturity remains unproven.

## 7. Change classes and protection proportional to impact

| Change class | Example | Expected control |
|---|---|---|
| Knowledge | Retain a verified market observation | Provenance, validation, retention policy |
| Recommendation / behaviour | Improve recommendation ranking | Evaluation, comparison, bounded rollout |
| Capability | Add a new analytical or browser capability | Contract review, tests, explicit authorization |
| Infrastructure | Replace a database adapter or model provider | Compatibility, migration, rollback, verification |
| Constitutional | Change ArgCore invariants or authority foundations | Protected explicit decision and dedicated review |

The required safeguards increase with impact. The objective is not to make every change equally difficult; it is to make the control proportional to the consequences.

ArgCore 008 remains frozen. This document does not authorize changes to it. Learning systems and domain capabilities may generate evidence and proposals but cannot unilaterally rewrite constitutional rules, Governor policy, or grant themselves authority.

## 8. Longevity requirements

Long-term resilience requires more than accumulating memories. The organism must be able to maintain continuity while its environment and implementation change.

Relevant capabilities include:

- Backward-compatible data and event interpretation.
- Versioned schemas and controlled migrations.
- Replaceable intelligence providers and specialist components.
- Durable state, provenance, and restart verification.
- Recovery and containment that do not duplicate uncertain external effects.
- Reproducible evaluation and regression detection.
- Retirement and replacement of obsolete components.
- Institutional memory explaining why decisions and invariants exist.
- Export and preservation paths that avoid permanent dependence on one provider or hosting platform.

These are long-term requirements to be introduced only when a demonstrated need and acceptance boundary justify them.

## 9. ArgQuant's place in the organism

ArgQuant is intended as a specialist economic-intelligence domain. It can analyze opportunities, evaluate conditions, identify patterns, and produce evidence-backed recommendations.

ArgQuant findings may contribute to learning and capability proposals. ArgQuant does not become constitutional authority, cannot bypass the Governor, and cannot authorize its own consequential actions.

Current sequencing remains authoritative: complete and accept ARG Functional v1 first; then integrate ArgQuant into the original ARG ecosystem using existing governance, economic controls, TCS, and ArgLearn boundaries. ARG-X remains separate and deferred.

## 10. Relationship to ChatGPT and other intelligence providers

ARG may use ChatGPT, other hosted models, or local models as reasoning providers. ARG should own the surrounding continuity and operating framework:

- Personal context and preferences, subject to explicit privacy and retention controls.
- Durable task and evidence history.
- Tool selection and capability contracts.
- Identity, sessions, and authorization boundaries.
- Governance and approvals.
- Execution, observation, verification, and learning feedback.
- Offline/online operating modes where supported by the available local capabilities.

ARG should reproduce useful interaction and task capabilities through its own architecture; it should not claim to duplicate proprietary ChatGPT internals, training, or runtime.

## 11. Current constraints and sequencing

This direction does not change the active engineering priority.

- **SHIP:** preserve existing verified work and evidence.
- **FREEZE:** ArgCore 008 and accepted architecture.
- **PROVE:** complete ARG Functional v1 persistence, exact-head evidence, independent review, physical-device acceptance, and the final agreed certification gate.
- **EXPAND:** only after the existing organism demonstrates readiness.

Identity implementation remains separate from ARG Functional v1. ArgQuant remains queued until Functional v1 acceptance. ARG-X remains deferred. No production change, protected merge, paid provider use, cloud-spending expansion, or irreversible action is authorized by this document.

## 12. Decision filter for future ideas

Before adding a capability or changing architecture, ask:

1. Does it solve a real problem?
2. Can existing architecture handle it?
3. Does it introduce another failure mode?
4. Is there evidence that it is needed now?
5. Does it improve ARG's ability to operate, adapt, or remain resilient enough to justify its cost and complexity?

If it does not earn its place, it waits.

The objective is not maximum protection or maximum autonomy. It is a system that is capable of meaningful growth, given real opportunities to demonstrate competence, and governed in proportion to the risks of what it is allowed to do.

---

**Operating principle:** Build the smallest system that is secure today, scalable tomorrow, and simple to operate every day. Give ARG room to grow; preserve its identity and authority boundaries; promote autonomy through evidence.

**Current disposition: IN PROGRESS — ARG Functional v1.**
