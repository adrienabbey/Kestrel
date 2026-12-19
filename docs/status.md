# Kestrel — Development Status

## Purpose

This document provides concise working memory for the project owner and AI development assistants.

It describes the current development focus, rather than replacing the roadmap or architecture
documentation.

## Current Milestone

M0 — Project foundation and architecture validation

See [the M0 milestone specification](milestones/m0.md).

## Existing Implementation

The existing repository contains a deterministic daily task-planning prototype using Nextcloud
Tasks, Activepieces, and Google Tasks.

Ollama is present in the deployment stack for future local inference capabilities.

The existing prototype remains the reference implementation. The previously accepted continuity
policy is to keep it operational during expansion; the owner is open to suspending it because the
separate daily task projection has not become a useful part of the regular workflow. A reversible
pause is proposed, not performed or finally approved. Preserve its implementation, policy, source
data, and reconstruction information regardless of the operational decision.

The current production deployment has not been independently verified during M0.

## Development Direction

Kestrel is expanding toward a self-hosted personal productivity, knowledge, and AI workspace.

Confirmed requirements include:

- Strictly local personal-data inference.
- Single-user operation initially, with future extensibility.
- Private-network and VPN access.
- Local conversation retention until explicit deletion.
- Organized conversations and projects.
- Conversation-scoped attachments by default.
- Desktop-first interface with eventual mobile support.
- Personal use and public FOSS distribution.
- Reproducible configuration and reliable recovery.
- Human-directed, extensively AI-assisted development.

Persistent application services should preferentially run on Proxmox. Heavy inference and
computation should preferentially run on the Framework Desktop.

## Provisional Technical Direction

- React, TypeScript, and Vite frontend.
- Python and FastAPI backend.
- Modular application architecture.
- Nextcloud integration through open protocols.
- Replaceable local inference services.
- Code-first scheduling and automation.

These directions require appropriate validation and decision records.

Existing technologies are not exempt from reconsideration.

## Completed Work

M0.1 — Development governance.

Initial development governance and methodology have been established, including:

- Repository-level agent instructions and human authority boundaries.
- Modular workflow routing and conventions.
- Repository-backed project working memory.
- Research guidance and structured idea capture.
- Milestone planning procedures.
- Session initialization and handoff procedures.
- Human-review briefing requirements preceding significant implementation artifacts.

The session initialization workflow has been successfully exercised in a new LLM conversation using
the development branch.

The workflow maintenance procedure has been exercised by evaluating human-review briefing
requirements and their placement in repository-wide governance.

An initial session handoff has been prepared using the session closure procedure.

The initial methodology is considered sufficient to support substantive development. Further
workflow improvements should be driven by practical experience and demonstrated needs.

## Completed Product Definition

M0.2 — Product vision and requirements.

The following documentation establishes the accepted product direction:

- [Product vision](vision.md).
- [Product requirements](requirements.md).
- [Development roadmap](roadmap.md).
- [Ideas backlog](backlog.md).
- [Public-facing README](../README.md).

The minimum worthwhile product consists of:

- Private conversational AI.
- Persistent conversations and organized projects.
- Intelligent task planning.
- Email triage and obligation detection.

Secondary priorities include AI-integrated note-taking, cross-conversation memory, and a daily
productivity dashboard.

The roadmap establishes adaptable development horizons rather than fixed future implementation
milestones.

The backlog preserves additional development ideas without establishing implementation commitments.

The documented deterministic planner policy remains the baseline pending an explicitly reviewed
successor policy. See the existing implementation above for the pending operational-disposition
decision.

Google Tasks currently provides a convenient Android-accessible projection. It is not a permanent
product requirement.

## Current Work

M0.3 — Architecture and infrastructure.

Establish the architectural and infrastructure foundations needed to support the accepted product
direction.

This increment should reconcile the prototype-era architecture and security documentation with the
expanded vision and requirements.

Relevant considerations include:

- Existing infrastructure inventory.
- Application and inference service placement.
- Authoritative and derived data responsibilities.
- Information-access and trust boundaries.
- Restricted processing of externally controlled content.
- Persistence, recovery, and migration considerations.
- Coexistence with the existing deterministic planner.

Do not attempt to resolve every long-term architectural question before beginning useful application
development.

## M0.3 Checkpoint

The initial infrastructure inventory and service-placement discussion are complete. The project
owner prefers a dedicated virtual machine for persistent application services, a separate local
compute host for inference, and independently managed Compose stacks. Ubuntu cloud images,
cloud-init, and thin-provisioned storage are suitable deployment preferences, not product
requirements. Existing private-network, DNS, certificate, and backup infrastructure can be reused.
See [the proposed reference deployment architecture](architecture.md#proposed-reference-deployment).

The concrete host sizing, storage allocation, network topology, and recovery arrangements are
installation-specific. Keep them in authorized private infrastructure records rather than public
product documentation. A separate private deployment companion repository was proposed; decide
whether existing private infrastructure records suffice before creating another repository. Access
private context only when expressly authorized and relevant; never copy secrets into repositories
or private deployment details into public artifacts.

The owner reported that the daily projection became another task list to ignore. This is product
feedback, not a demonstrated technical failure: prioritize a useful integrated conversational
workspace before modernizing the planner. Preserve the baseline as a reference and regression-test
source. See [planner evolution](backlog.md#planner-policy-review-and-evolution).

## Recommended Next Action

Resume M0.3 at architecture and security reconciliation, not infrastructure discovery from scratch.
Review the proposed reference deployment and confirm current deployment-specific information from
authorized private infrastructure documentation. Then:

1. Confirm the service-placement and prototype operating decisions; if a pause is selected, plan a
   separately authorized reversible shutdown preserving the planner and its recovery information.
2. Establish authoritative versus derived data ownership, context and connector permissions,
   restricted processing of external content, and the cross-host inference trust boundary.
3. Define backup, independent restore and export, failure behavior, and migration considerations;
   distinguish application recovery from replaceable inference artifacts.
4. Reconcile the architecture, security model, and milestone criteria before proceeding to M0.4.

Do not deploy, stop services, change network configuration, or select unvalidated technology simply
because the architecture is documented.

## Open Decisions

- Final database and persistence strategy.
- Chat component library and streaming integration.
- Authentication implementation.
- Automation engine and planner migration approach.
- Final deployment topology, VM sizing, and recovery arrangements; initial reference placement is
  documented.
- Authentication and access enforcement between application and inference hosts, including actual
  network exposure and restricted processing of external content.
- Prototype disposition: continue operation or approve a reversible pause.
- Private deployment documentation ownership and optional workflow integration.

These decisions remain provisional or unresolved. Resolve them during the appropriate subsequent
development increments rather than prematurely committing to implementation choices.

## Future Considerations

See [the project backlog](backlog.md) for captured ideas, deferred capabilities, infrastructure
opportunities, and development methodology improvements.

Review relevant entries during milestone planning and project reconciliation rather than loading the
entire backlog into every development session.

Continue evaluating the development methodology through practical use. The M0 milestone review
provides an explicit checkpoint for broader workflow evaluation.

A December 2026 discussion explored evidence-based human review and a risk-adjusted approach to
AI-assisted development. Proposed verification layers, acceptance tests, explicit stop conditions,
protected checks, and evidence-bearing briefings are captured in the backlog under
[automated testing](backlog.md#automated-testing-and-test-driven-development),
[verification traceability](backlog.md#requirements-and-verification-traceability),
[CI and delivery](backlog.md#continuous-integration-and-delivery), and
[bounded autonomy](backlog.md#bounded-development-agent-autonomy). These are proposals, not changes
to current governance or development permissions.

Resume the existing M0.3 architecture and security checkpoint when Kestrel returns to active focus.
During M0.5, evaluate lightweight reproducible verification on technical prototypes; at M0.6,
use the workflow maintenance procedure to review the evidence and decide which practices to adopt
for subsequent implementation. No new milestone, deadline, or implementation blocker is
established by this discussion.

## Verification

Repository documentation and committed development workflows have been reviewed.

Initial session reconstruction, workflow maintenance, session handoff, and subsequent resumption
from repository-backed project context have been successfully exercised.

The approved product vision and requirements have been retrieved and verified on the development
branch.

Collaborative vision development has generated substantial new project knowledge and development
ideas. Backlog reconciliation has been prioritized to reduce the risk of losing useful information
through conversation context limitations.

The adaptive development roadmap has been retrieved and reviewed on the development branch.

M0.2 documentation has been reconciled through collaborative review. The product vision,
requirements, roadmap, backlog, and public-facing README establish the baseline for subsequent
architecture and infrastructure work.

The expanded product capabilities remain unimplemented and have not undergone technical validation.

Complete independence from account-level conversational memory has not been conclusively verified.

The development methodology has not yet been extensively exercised on application implementation.

The expanded application has not yet been implemented.

The M0.3 infrastructure discussion used owner-reported host, storage, network, and backup details
and storage-health/utilization screenshots. It established feasible provisional placement, not a
live infrastructure audit. Earlier repository inspection confirmed the prototype Compose and flow
artifacts, including scheduled ingestion and projection reconciliation; no runtime execution,
backup restore, cross-host connectivity, or security validation was performed.

No new production services, migrations, or prototype suspension have been performed as part of M0.

The local working tree and current production deployment have not been independently inspected
during the development governance review.

The verification methodology discussion reviewed the current governance, backlog, milestone,
existing Gitleaks pre-commit hook and GitHub Actions secret-scan workflow. No new verification
mechanisms, application tests, or CI gates were implemented or run; their effectiveness and
tool selection remain to be evaluated.

Update this section as work is implemented and verified.
