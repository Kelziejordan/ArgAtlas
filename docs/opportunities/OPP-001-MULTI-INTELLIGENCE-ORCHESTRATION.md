# OPP-001 — Topic-Independent Multi-Intelligence Orchestration

Status: CAPTURED / DEFERRED IMPLEMENTATION
Record type: Opportunity and architectural-intent record
Owner: Arg ecosystem
Canonical continuity repository: Kelziejordan/ArgAtlas
Created: 2026-12-03
Implementation authorization: NOT GRANTED
Revisit trigger: ARG Functional v1 certification completed and the next integration milestone is explicitly authorized.

## 1. Strategic intent

ARG is intended to become an independent, governed intelligence and economic operating entity. It is not intended to build another foundational AI model or compete with model providers at model training. ARG coordinates available intelligence, maintains its own continuity and knowledge, governs consequential actions, and applies these capabilities toward measurable economic outcomes.

Multi-provider orchestration is infrastructure within the ARG ecosystem, not the destination by itself.

The capability must be topic-independent. It must support software review, architecture, research, probability and quantitative analysis, business opportunities, operational decisions, and other user-authorized domains. It must not be restricted to code review.

## 2. Intended user experience

A user should be able to:
- Submit a task or question to ARG.
- Allow ARG to determine the appropriate intelligence strategy, or manually select/override providers.
- Receive independent perspectives from one or more selected providers.
- Receive a comprehensive ARGUS synthesis.
- Inspect every original provider report and the evidence behind the synthesis.

The user should not need to manually visit multiple provider platforms, distribute the same material, copy responses between conversations, or understand provider APIs.

The target experience is one interaction with ARG, multiple intelligence sources coordinated behind it, and one consolidated result with transparent access to every original report.

## 3. Adaptive provider selection and cold-start foundation

ARG must not require a large history of ARG-generated observations before ArgLearn can make its first useful recommendation. That would create a cold-start deadlock.

ArgLearn must begin with an explicit, provenance-aware baseline knowledge foundation and improve it as ARG gathers real outcomes.

### 3.1 Initial baseline knowledge

The initial provider knowledge base may include:
- Provider- and model-version-specific capability profiles.
- Publicly documented model capabilities, context limits, modalities, tool support, availability and known limitations.
- Independently published benchmark results, with benchmark name, date, version, methodology, task category, sample size and limitations.
- Independently conducted evaluations and curated domain assessments.
- Known operational characteristics such as latency, cost, rate limits and availability, where sourced.
- Explicit confidence, recency and provenance for every profile assertion.

Every item must be labelled by evidence class: provider-published claim, independent benchmark, third-party evaluation, ARG observation, or validated ARG learning. Provider marketing claims must not be represented as independently established performance.

Baseline profiles are prior information for initial routing, not proof that a provider will perform well on a particular ARG task.

### 3.2 Cold-start recommendations

Before ARG has sufficient first-party observations, ArgLearn may recommend providers using the baseline knowledge foundation. It must:
- Identify the recommendation as baseline-informed / not yet validated by ARG.
- Express uncertainty and evidence provenance.
- Prefer a small, task-appropriate selection rather than automatically dispatching every provider.
- Recommend multiple providers when task complexity, consequence, uncertainty or evidence needs justify independent perspectives.
- Return “insufficient basis to rank” when available baseline information does not support a meaningful distinction.
- Respect provider availability, context limits, cost controls, user preferences and Governor policy.

Lack of ARG-specific history must not disable ArgLearn or prevent it from contributing. It must change the confidence and disclosure attached to its recommendations.

### 3.3 Learning from actual outcomes

As real provider calls and task outcomes accumulate, ArgLearn may update provider/task suitability estimates using evaluated evidence, including:
- Factual accuracy against independently verifiable outcomes.
- Evidence quality, source relevance and citation correctness.
- Completeness against task acceptance criteria.
- Defect detection and false-positive/false-negative rates where measurable.
- Calibration and appropriate uncertainty.
- Reproducibility and consistency across comparable tasks.
- Latency, availability, token usage and actual cost.
- Human/operator assessments when recorded with rationale and provenance.
- Downstream task outcomes, where attribution is defensible.

Agreement with ARGUS or another provider is not, by itself, a correctness signal. Popularity, confidence of wording, or majority vote must not substitute for outcome evidence.

Baseline knowledge and ARG-generated observations must remain distinguishable. New observations should not silently overwrite prior benchmark evidence or provider profiles. Model version changes must be tracked because performance evidence may not transfer between versions.

### 3.4 Epistemic integrity and self-directed learning

Epistemic integrity is a core ArgLearn requirement. ArgLearn must never fabricate knowledge, invent supporting evidence, or express confidence merely to produce a recommendation. An honest statement of uncertainty is a successful and useful outcome when the available evidence does not justify a stronger conclusion.

ArgLearn must be able to state, where supported:
- “Recommend Claude based on documented capabilities.”
- “Consider Gemini for this particular evidence-heavy task.”
- “Use multiple providers because uncertainty, consequence or task complexity is high.”
- “There is not enough information to distinguish the providers yet.”
- “I do not have sufficient evidence to make a recommendation.”

Recommendations must identify their basis and distinguish documented capabilities, provider-published claims, independent evaluations, and ARG-validated observations. ArgLearn must not present inference as fact, marketing claims as independent proof, or absence of evidence as evidence of equivalence.

When ArgLearn identifies a material knowledge gap, it should create a structured learning requirement for itself rather than fill the gap with speculation. A learning requirement should record:
- The unresolved question or capability gap.
- Why the gap matters to future task selection or answer quality.
- What evidence would be sufficient to reduce the uncertainty.
- Suitable sources, evaluations or real-world observations to investigate.
- Relevant task/provider/model-version scope.
- Priority, provenance, confidence and a revisit condition.

Learning requirements are not acquired knowledge and do not authorize spending, provider activation, external research, or execution. They are durable records of what ArgLearn should improve when an authorized opportunity and suitable evidence become available.

ArgLearn's knowledge lifecycle must keep at least three concepts distinct:
1. **Knowledge:** what current evidence supports, with provenance and confidence.
2. **Uncertainty:** what is unknown, disputed, stale, incomplete or not sufficiently established.
3. **Learning requirements:** what should be investigated or evaluated to improve future recommendations.

When new evidence becomes available, ArgLearn must evaluate its quality and relevance before updating knowledge. It must preserve the prior basis and the provenance of the change; a learning requirement must not silently become a knowledge assertion simply because it was investigated. If evidence remains insufficient, ArgLearn must retain the uncertainty and say so.

This capability makes recognition of knowledge limits part of ArgLearn's intelligence, not a failure state. The system must be rewarded for calibrated abstention and transparent gap identification rather than pressured to manufacture an answer.

### 3.5 Selection authority

ARG determines the recommended number and combination of providers according to the task, baseline knowledge, accumulated validated observations, risk, uncertainty, availability and authorized budget.

The user may:
- Accept automatic selection.
- Select providers manually.
- Override ARG's recommendation.
- Set constraints on cost, provider count or provider availability.

The Governor enforces authorization, provider permissions and spending limits. ArgLearn recommends; it does not grant authority or bypass governance.

## 4. Independent response preservation and synthesis

The system must preserve two distinct layers.

### 4.1 Original provider reports

For each provider call, retain the complete response returned by the provider integration, without ARG silently rewriting, shortening, filtering, suppressing or replacing it.

Preserve, where available:
- Provider and exact model/version identity.
- Request/task ID and correlation.
- Timestamp and provider/API metadata.
- Exact request/package identity or content digest.
- Complete returned response payload/content.
- Refusal, N/A, uncertainty, errors and truncation indicators.
- Usage, token and cost metadata returned by the provider.
- Source references and attachments returned by the provider.
- Platform intermediary identity and any known transformations or limitations.

The record must distinguish the provider's returned response from any platform-generated wrapper, search result, post-processing or synthesis. Do not claim a native-provider verbatim response when the integration cannot establish that. Preserve the complete response available from the actual provider integration, subject to disclosed API/platform limits. Hidden chain-of-thought or private internal reasoning is not required and must not be represented as available.

Original reports are immutable evidence records. Corrections or later responses create new records; they do not overwrite originals.

### 4.2 ARGUS synthesis

ARGUS produces a separate consolidated response using the original reports and the associated evidence. It should:
- Integrate complementary findings into a coherent answer.
- Identify agreement and disagreement without treating consensus as proof.
- Evaluate evidence support, assumptions, contradictions, relevance and uncertainty.
- Identify unsupported claims and missing evidence.
- Preserve material dissent and provider-specific qualifications.
- Return “insufficient evidence to conclude” when warranted.
- Provide traceable links from synthesis claims to original reports and source evidence.

ARG must not simply discard an answer because it conflicts with another answer or with a preferred conclusion. Evaluation is not erasure. Original reports remain inspectable by the operator.

The operator may use the consolidated answer while retaining the ability to inspect each original report.

## 5. Optional collaborative phase

After all independent responses have been collected and immutably preserved, ARG may optionally initiate a separate collaboration phase in which selected providers can inspect other reports and challenge, refine or discuss findings.

This phase must:
- Be explicitly distinguishable from the initial independent round.
- Preserve the original independent responses unchanged.
- Record which reports each participant was shown.
- Preserve each subsequent response as a new, attributed record.
- Avoid representing later convergence as independent agreement.

## 6. Ecosystem integration responsibilities

The orchestration capability is part of the larger ARG intelligence lifecycle. Components participate according to their distinct responsibilities; they are not interchangeable.

- **Governor / ArgCore:** authority, policy enforcement and authorization boundaries. Providers and ArgLearn recommendations do not grant execution authority.
- **Arg Discovery:** discovers, retrieves, evaluates and routes relevant sources, evidence, context and knowledge gaps for the task and participants. Discovery provenance must be retained.
- **ArgAtlas:** supplies and preserves engineering/project continuity, canonical state, historical decisions, provenance and unresolved questions.
- **ArgLearn:** supplies baseline-informed and subsequently evidence-updated provider/task recommendations; captures observations and validated learning through the governed lifecycle.
- **TCS:** chronological, durable records of task, dispatch, provider response, evaluation, decision and lifecycle events.
- **Knowledge Vault:** governed, validated and retrievable knowledge; unvalidated observations must not be silently promoted to authoritative knowledge.
- **ARGUS:** evaluates and reconciles original reports and evidence into the separate consolidated assessment.
- **Provider registry / credential manager:** provider configuration, capability metadata, secure credential retrieval, enable/disable/rotate/revoke lifecycle, and availability.
- **Orchestrator / dispatcher:** packages equivalent task material, dispatches to the selected providers, collects complete responses, handles bounded failures and preserves provenance.

Arg Discovery, ArgAtlas, ArgLearn, TCS and Knowledge Vault must participate in their appropriate stages of the lifecycle. The exact runtime integration must be established by evidence; this record does not claim that the complete integrated lifecycle is currently implemented.

## 7. Provider credential management

ARG should provide centralized, secure provider credential management so operators do not repeatedly paste keys into source code, individual deployments or ordinary environment files.

Intended capabilities:
- Register provider credentials in an approved secrets manager.
- Retrieve secrets at runtime through least-privilege service identities.
- Enable or disable provider use without deleting stored credentials.
- Rotate and revoke credentials.
- Keep secrets out of source control, prompts, review packages and ordinary logs.
- Enforce provider-specific spending, request and rate limits, with an emergency disable path.
- Record provider connection and usage status without exposing secret values.

The secrets manager is a credential substrate, not an authorization bypass. Provider use remains subject to Governor policy and operator spending controls. Existing cloud configuration must be inspected before selecting or reusing a particular service. Historical use of Google Secret Manager is precedent, not proof of current configuration.

## 8. Evidence equality and provider/platform boundaries

For an independent comparison, every selected provider must receive the same substantive task, acceptance criteria, constraints and canonical evidence package. Provider-specific transport wrappers may differ, but the substantive content must not.

The package should have a version, manifest and content hashes. If a provider cannot accept the full package because of context or platform limits, ARG must disclose the limitation and either stop or use an explicitly authorized equivalent strategy. It must not silently truncate or provide unequal evidence while claiming an equal comparison.

A provider accessed through an intermediary platform may be subject to platform instructions, retrieval, context limits, wrappers or post-processing. ARG must distinguish:
- The model/provider identity actually reported by the integration.
- The platform through which it was accessed.
- The material supplied to the model.
- The complete response returned to ARG.
- Any known transformation or limitation.

Platform access is not automatically equivalent to native-provider access.

## 9. Failure and uncertainty policy

- Missing provider credentials: provider unavailable; do not fall back to an unapproved credential or mock while claiming live operation.
- Provider timeout or ambiguous outcome: preserve ambiguity; do not retry consequential requests unless safe retry conditions are established.
- Partial provider failure: preserve successful original reports and clearly identify missing responses.
- Response truncation or context overflow: mark incomplete; do not present as a complete report.
- Missing source evidence: state the gap.
- Conflicting providers: preserve disagreement and investigate evidence.
- Insufficient evidence: valid final outcome.
- Credential or budget limit: fail closed and disclose the reason.
- Provider/model version change: do not silently inherit old performance assumptions.

## 10. Non-goals and boundaries

This opportunity does not mean ARG will:
- Train or own foundational AI models.
- Automatically trust provider output.
- Treat majority agreement as truth.
- Hide original reports behind a synthesized answer.
- Give providers execution authority.
- Spend money or activate live providers without authorization.
- Silently truncate evidence to satisfy context limits.
- Automatically implement recommendations.
- Expand or modify frozen ArgCore 008 or accepted architecture.

## 11. Relationship to current engineering work

ARG Functional v1 certification remains the immediate engineering priority. ArgCore 008, accepted architecture, production, deployment and spending remain frozen under the current operating directives.

This opportunity is captured to preserve intended direction. It does not authorize implementation, new provider spending, credential changes, production changes, architecture expansion or changes to PR #143.

Implementation may be considered only after the Functional v1 certification gate is resolved and a specific next milestone is authorized. Before implementation, reconcile this record against the current repository, existing Multi-LLM Orchestrator v2.3 capability, ArgLearn, Arg Discovery, ArgAtlas, TCS, Knowledge Vault, provider adapters and credential infrastructure. Reuse proven capabilities; do not create a parallel orchestrator.

## 12. Acceptance criteria for a future authorized implementation

1. User can submit a topic/task and choose automatic or manual provider selection.
2. Automatic selection works from baseline knowledge before ARG has accumulated its own history.
3. Baseline recommendations disclose provenance, confidence and lack of ARG-specific validation.
4. ArgLearn can explicitly abstain or state that available evidence is insufficient to distinguish providers; it never fabricates evidence or confidence to force a recommendation.
5. Material knowledge gaps produce structured, provenance-aware learning requirements with evidence needs and revisit conditions; these requirements are not represented as acquired knowledge or authorization.
6. ArgLearn keeps supported knowledge, uncertainty and learning requirements distinct, and only updates knowledge after evaluating new evidence.
7. ArgLearn can update recommendations from independently evaluated, attributable outcomes.
5. Selection accounts for task needs, uncertainty, provider capability/version, availability, context limits and authorized cost.
6. Each selected provider receives an equivalent canonical evidence package.
7. Complete returned provider reports are individually preserved and inspectable.
8. ARGUS produces a separate traceable synthesis preserving material disagreement and uncertainty.
9. “Insufficient evidence to conclude” is supported as a valid outcome.
10. Optional collaborative rounds preserve the original independent reports and record the materials shown.
11. Arg Discovery, ArgAtlas, ArgLearn, Governor, TCS and Knowledge Vault participate at their authorized responsibility boundaries.
12. Provider credentials are centrally managed, least-privilege, rotatable and revocable; spending limits and emergency disable controls are enforced.
13. Failures, partial results, truncation, platform transformations and provider identity are disclosed.
14. No provider response or recommendation can independently authorize consequential execution.

## 13. Status and revisit trigger

Status: CAPTURED — NOT IMPLEMENTED AS A NEW MILESTONE.
Revisit trigger: Functional v1 certification completed; next milestone explicitly authorized.
Current priority remains: complete evidence-backed ARG Functional v1 certification.

Operating principle: Preserve original intelligence. Evaluate without erasing. Learn from a transparent baseline and real outcomes. Govern every consequential action.
