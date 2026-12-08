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

The existing prototype should remain operational while the expanded application architecture is
evaluated.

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

The existing deterministic planner should remain operational. Its documented policy remains the
baseline pending an explicitly reviewed successor policy.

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

## Recommended Next Action

Begin M0.3 with a collaborative infrastructure inventory.

Establish the current capabilities, roles, dependencies, and practical limitations of the available
deployment environment.

Evaluate service placement and trust boundaries before making significant technology commitments.

Reconcile architecture and security documentation as appropriate.

Record unresolved decisions for subsequent technology selection and technical validation.

Preserve existing working services and avoid unauthorized infrastructure changes.

## Open Decisions

- Final database and persistence strategy.
- Chat component library and streaming integration.
- Authentication implementation.
- Automation engine and planner migration approach.
- Production VM topology and recovery arrangements.

These decisions remain provisional or unresolved. Resolve them during the appropriate subsequent
development increments rather than prematurely committing to implementation choices.

## Future Considerations

See [the project backlog](backlog.md) for captured ideas, deferred capabilities, infrastructure
opportunities, and development methodology improvements.

Review relevant entries during milestone planning and project reconciliation rather than loading the
entire backlog into every development session.

Continue evaluating the development methodology through practical use. The M0 milestone review
provides an explicit checkpoint for broader workflow evaluation.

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

No new production services or migrations have been performed as part of M0.

The local working tree and current production deployment have not been independently inspected
during the development governance review.

Update this section as work is implemented and verified.
