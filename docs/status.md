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

M0.2 is the next development focus. Product vision and requirements documentation have not yet been
prepared.

The recommended documentation structure consists of:

- docs/vision.md — Expanded product vision and guiding principles.
- docs/requirements.md — Functional and nonfunctional requirements, preferences, constraints, and
  non-goals.
- docs/roadmap.md — Prioritized development direction.
- README.md — Public-facing project introduction and documentation entry point.

Preserve existing prototype capabilities, security boundaries, and relevant deferred ideas while
formalizing the expanded product direction.

## Recommended Next Action

Resume development using the session initialization workflow.

Confirm that the repository-backed handoff provides sufficient context to begin M0.2 without
requiring reconstruction of previous development conversations.

Begin collaborative development of the expanded product vision, followed by the requirements
documentation.

Reconcile the roadmap and README after the project owner has reviewed the vision and requirements.

Avoid introducing additional development workflows, infrastructure, or significant technology
commitments unless justified by the current milestone.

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

Initial session reconstruction and workflow maintenance have been successfully exercised. A session
handoff has been prepared, but subsequent resumption from that handoff remains to be evaluated.

Complete independence from account-level conversational memory has not been conclusively verified.

The development methodology has not yet been extensively exercised on application implementation.

The expanded application has not yet been implemented.

No new production services or migrations have been performed as part of M0.

The local working tree and current production deployment have not been independently inspected
during the development governance review.

Update this section as work is implemented and verified.
