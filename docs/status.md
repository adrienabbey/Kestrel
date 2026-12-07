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

## Current Work

M0.2 — Product vision and requirements.

The expanded [product vision](vision.md) and [product requirements](requirements.md) have been
prepared through collaborative design, approved by the project owner, and committed to the
development branch.

The minimum worthwhile product consists of:

- Private conversational AI.
- Persistent conversations and organized projects.
- Intelligent task planning.
- Email triage and obligation detection.

Secondary priorities include AI-integrated note-taking, cross-conversation memory, and a daily
productivity dashboard.

The [ideas backlog](backlog.md) has been reconciled to preserve opportunities and research
considerations emerging from the product vision discussions.

Notable ideas include:

- Task-specific model evaluation.
- Resource-aware inference and context management.
- Selective test-driven development and automated security testing.
- Planner policy reconsideration.
- Human resource budgets and sustainable productivity assistance.
- Layered knowledge and memory.
- Reflective background processing.
- Assistant-initiated conversations.
- Earned autonomy and bounded development delegation.
- Source-aware security and persistent information poisoning defenses.

These ideas do not automatically constitute implementation commitments.

The existing deterministic planner should remain operational. Its documented policy remains the
baseline pending an explicitly reviewed successor policy.

Remaining M0.2 work includes roadmap prioritization, README reconciliation, and completion review.

## Recommended Next Action

Reconcile docs/roadmap.md with the accepted product vision and requirements.

Prioritize independently useful capabilities that move Kestrel toward meaningful daily use.

Preserve the distinction between core capabilities, secondary capabilities, aspirational ideas, and
approved milestone scope.

Allow development plans to adapt as new evidence and practical experience warrant.

Reconcile README.md after establishing the updated roadmap.

Complete the M0.2 review and prepare for M0.3 — Architecture and Infrastructure.

Avoid prematurely implementing backlog ideas or committing to unresolved technology decisions.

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

Complete independence from account-level conversational memory has not been conclusively verified.

The development methodology has not yet been extensively exercised on application implementation.

The expanded application has not yet been implemented.

No new production services or migrations have been performed as part of M0.

The local working tree and current production deployment have not been independently inspected
during the development governance review.

Update this section as work is implemented and verified.
