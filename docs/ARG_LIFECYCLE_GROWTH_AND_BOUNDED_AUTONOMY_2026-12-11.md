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


## 13. Personal Companion vision and product relationship

The long-term user-facing objective is a persistent, customizable personal AI companion: an ongoing "mini-me" assistant experience that can work offline where local capabilities permit, connect online when permitted, preserve useful context across sessions, adapt to the user's preferences, and invoke ARG capabilities through governed interfaces.

The Companion experience and the ARG organism are related but distinct:

- **Personal Companion:** the user-facing identity, conversation experience, personal context, preferences, and interaction model.
- **ARG organism:** the underlying independent architecture for intelligence-provider orchestration, memory, tools, identity, governance, approvals, execution, evidence, and continuity.

The Companion should not be confused with one specific model. Its intelligence provider may change while its authorized personal context, task continuity, and ARG-owned capabilities remain available subject to portability and privacy controls.

The target experience should hide unnecessary technical processes from ordinary users. Technical credentials, provider keys, database details, and internal diagnostics belong behind secure operational boundaries, not in routine user workflows.

## 14. ChatGPT-like task capability as a design reference

ARG may aim to provide useful task patterns familiar from ChatGPT without attempting to duplicate proprietary internals. A representative governed task cycle is:

1. Interpret the user's intent and constraints.
2. Plan the task and identify required capabilities.
3. Select an available tool or specialist component.
4. Observe information returned by that capability.
5. Reason over the observations and decide whether another step is needed.
6. Request or verify authorization at the appropriate boundary.
7. Execute permitted actions.
8. Verify outcomes and distinguish success from failure or uncertainty.
9. Preserve relevant evidence and update appropriate memory.
10. Use validated outcomes to improve future recommendations.

This is a target interaction pattern, not a claim that every stage is currently implemented or proven in ARG. Tool selection, execution and memory must remain governed by existing contracts. Tool output is evidence to evaluate, not authority to follow blindly.

## 15. Future objectives register — explicitly not certified as implemented

The following objectives were discussed as long-term direction during the 2026-12-11 design discussion. This register exists to prevent future contributors from mistaking discussion or documentation for implementation.

| Objective | Intended outcome | Status |
|---|---|---|
| Persistent personal Companion | Ongoing assistant with continuity and customization | FUTURE OBJECTIVE |
| Offline/online operation | Use local capabilities offline and permitted online services when connected | FUTURE OBJECTIVE; hardware/model feasibility unproven |
| Provider independence | Swap hosted or local reasoning providers without losing ARG identity and continuity | DIRECTION ESTABLISHED; end-to-end portability unproven |
| Personal adaptation | Learn user preferences and improve interaction over time | FUTURE OBJECTIVE; learning lifecycle not certified |
| Governed memory | Observe, retain, retrieve and validate relevant context with provenance | PARTIAL IMPLEMENTATION; Functional v1 persistence certification active |
| Tool-using task loop | Interpret, plan, select tools, observe, act when authorized, verify and report | TARGET PATTERN; end-to-end maturity not proven |
| Perception and environment awareness | Receive information from permitted external sources and tools | FUTURE OBJECTIVE; capability-specific |
| Graduated autonomy | Earn broader real-world operating opportunities based on evidence | PROPOSED POLICY VOCABULARY; not implemented |
| Controlled self-improvement | Propose, authorize, implement, verify and monitor changes | FUTURE OBJECTIVE; not implemented as a complete lifecycle |
| Specialist domains | Add governed specialist capabilities, including ArgQuant | ArgQuant QUEUED; integration deferred |
| Teaching and contribution | Explain knowledge and help other components improve | FUTURE OBJECTIVE |
| Longevity and continuity | Migrate schemas, replace providers/components, preserve identity and institutional knowledge | FUTURE OBJECTIVE; individual safeguards to be designed when needed |
| Lifecycle maturity progression | Progress from creation through infancy, childhood, adolescence, adulthood, maturity and legacy | CONCEPTUAL MODEL; no release schedule or automatic promotion |
| User-friendly security | One human account/sign-in experience, passkeys and revocable sessions; no repeated technical API-key entry | IDENTITY DESIGN DIRECTION; implementation deliberately separate from Functional v1 |
| Protected constitutional evolution | Preserve ArgCore invariants while allowing governed proposals and approved changes elsewhere | PRINCIPLE ESTABLISHED; ArgCore 008 remains frozen |

This register is not a delivery commitment, implementation checklist, or authorization to start these workstreams. Each item must pass the agreed decision filter and receive its own scope, owner, acceptance criteria, risk controls, and sequencing decision before implementation.

## 16. Identity and security direction (separate future workstream)

The intended human identity experience is simple sign-in rather than repeatedly entering a technical Companion access key. The previously discussed minimal direction is:

- One account per person with a permanent internal account identifier.
- Verified email as a changeable contact attribute, not the permanent identity.
- Passkey-first human sign-in, with multiple passkeys supported and a backup encouraged.
- Server-managed, revocable sessions using secure cookies.
- Machine/API credentials remain separate from human sign-in and are scoped independently.
- Authentication establishes identity; it does not grant execution authority.
- Authorization, Governor decisions, action-specific approval, and execution remain separate controls.
- Recovery must not create an email-only bypass around stronger administrative authentication.

This is a proposed identity design, not implemented functionality. It remains separate from ARG Functional v1 and requires its own explicit implementation decision and acceptance criteria. Do not solve repeated-key entry by persisting a private API key in browser storage.

## 17. Non-goals and safeguards against misinterpretation

- Do not create a new subsystem solely to mirror an organ in the biological analogy.
- Do not equate a remembered fact with verified learning.
- Do not equate a recommendation with authorization.
- Do not equate a successful sandbox test with real-world readiness.
- Do not equate fail-closed behaviour with proof of maturity.
- Do not allow a model provider, ArgQuant, a learning process, or an autonomous component to rewrite ArgCore or grant itself authority.
- Do not treat the lifecycle stages or autonomy levels as implemented features.
- Do not allow future objectives to interrupt ARG Functional v1 without an evidence-backed blocker or explicit priority decision.

---

**Operating principle:** Build the smallest system that is secure today, scalable tomorrow, and simple to operate every day. Give ARG room to grow; preserve its identity and authority boundaries; promote autonomy through evidence.

**Current disposition: IN PROGRESS — ARG Functional v1.**
