# ADR-0002 — ARG-Owned Execution Gateway via Reused Platform

- **Status:** ACCEPTED DIRECTION — DEFERRED IMPLEMENTATION
- **Decision date:** 2026-12-23
- **Approved by:** ARG project owner (explicit direction in project conversation)
- **Repository:** Kelziejordan/ArgAtlas
- **Decision scope:** Future execution infrastructure and provider connectivity for ARG

## Context

ARG engineering work currently depends on provider-specific interfaces and execution facilities to reach repositories, shells, test runners, and deployment environments. This creates operational friction and makes the workflow dependent on the capabilities and availability of individual provider integrations.

A bespoke ARG execution gateway could centralize connections, job dispatch, authorization, lifecycle management, logs, and evidence collection, but implementing those foundations from scratch would be extensive and duplicative.

The owner wants ARG to have an ARG-controlled connection and execution interface, including an appropriate dashboard, without undertaking unnecessary greenfield infrastructure work.

## Decision

When this capability is taken up, ARG will own the control plane and governance boundary, but will first seek to adopt and adapt an established, self-hostable execution/orchestration platform rather than build the underlying gateway from scratch.

The intended responsibility split is:

- **ARG owns:** authorization and policy decisions, task intent, execution identity/correlation, approval gates, provider selection, evidence requirements, and durable recording/reconciliation through its established governance and evidence systems.
- **The adopted platform supplies where suitable:** execution workers, isolated workspaces/sandboxes, remote connection mechanisms, job scheduling/queues, retries and timeouts, logs, APIs, and operational dashboard.
- **Provider adapters connect:** the adopted execution platform to GitHub, Railway, Vercel, other infrastructure providers, and potentially ARG-managed machines.
- **ArgCore 008 remains the constitutional authority.** The platform must not become a competing governance, approval, or recovery authority.

The platform must be replaceable. ARG-specific policy and evidence contracts must not become inseparably embedded in one vendor's proprietary runtime.

## Candidate evaluation

Initial research identifies candidates for later technical evaluation, not selection:

- **OpenHands:** repository-oriented agent workspaces, remote backends, automation, and APIs.
- **Windmill:** self-hostable job/workflow execution, workers, APIs, dashboard, PostgreSQL-backed state, and sandboxing.
- **Dagu:** lightweight self-hosted workflow engine with a web UI and shell/SSH/container execution.
- **Hatchet:** durable workflow orchestration, workers, retries, logging, and monitoring; likely requires a separate execution/sandbox layer.

No candidate is selected or approved for deployment by this ADR. License compatibility, security model, isolation, API completeness, extensibility, operational footprint, maintenance health, and total cost must be evaluated before selection.

## Required acceptance conditions before implementation

1. Complete ARG Functional v1 certification and close the current PR #143 work.
2. Define a bounded gateway use case and explicit ARG-to-platform contracts.
3. Compare at least the leading reusable candidates against the requirements above.
4. Verify the candidate's license and ability to self-host without mandatory paid control-plane dependency.
5. Demonstrate scoped authentication, least privilege, isolated execution, resource/time limits, cancellation, and fail-closed behavior.
6. Ensure every consequential action remains subject to ARG's existing governance and owner-approval boundaries.
7. Preserve durable task identity, logs, outcomes, and evidence links in ARG's authoritative records.
8. Demonstrate that a provider/platform can be replaced without rewriting ARG policy or evidence logic.
9. Establish a cost ceiling and obtain separate owner approval before any paid infrastructure, production changes, or irreversible actions.

## Explicit non-decisions and protected boundaries

This ADR does not:

- authorize implementation during ARG Functional v1 certification;
- expand or modify PR #143 or its frozen F1–F10 acceptance boundary;
- change ArgCore 008, the accepted architecture, TCS, Knowledge Vault, Governor, or Communication Bus;
- select OpenHands, Windmill, Dagu, Hatchet, or another platform;
- authorize a new repository, production deployment, provider credentials, paid services, or cloud spending;
- authorize automatic replay of ambiguous external effects;
- replace ARG Companion or require a new dashboard before the platform evaluation demonstrates that one is needed.

## Re-entry condition and disposition

Revisit this decision after ARG Functional v1 certification is complete, or earlier only if a concrete execution-access blocker prevents completion and the owner explicitly reprioritizes it.

At re-entry, perform a focused platform comparison and a minimal proof of concept. Prefer adapting an existing platform; build custom components only for demonstrated gaps in ARG-specific governance, adapters, or evidence integration.

- **CAPTURED:** Yes — this ADR and the engineering decision ledger.
- **DIRECTION ACCEPTED:** Yes — ARG-owned control plane using an existing platform where feasible.
- **IMPLEMENTED:** No.
- **TESTED / CI-VERIFIED / DEPLOYED / PROVEN:** No.
- **CURRENT DISPOSITION:** DEFERRED until the re-entry condition is met.

**Next action:** Finish ARG Functional v1 certification; then reopen this ADR for platform selection and bounded implementation planning.
