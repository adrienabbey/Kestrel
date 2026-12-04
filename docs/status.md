# Kestrel — Development Status

## Purpose

This document provides concise working memory for the project owner and AI development assistants.

It describes the current development focus, rather than replacing the roadmap or architecture
documentation.

## Current Milestone

M0 — Project foundation and architecture validation

See milestones/m0.md.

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

## Current Work

M0.1 — Development governance.

Initial governance, workflow routing, research guidance, idea capture, milestone planning,
repository-backed working memory, and session initialization and handoff procedures have been
established.

Development workflows prioritize repository-owned project knowledge and portability across Git
hosting platforms.

The session initialization workflow has been successfully exercised in a new LLM conversation using
the development branch. Repository context, milestone progress, unresolved decisions, and the
recommended next action were successfully reconstructed.

Further methodology validation should occur through substantive development, session handoff, and
subsequent resumption.

## Recommended Next Action

Proceed toward M0.2 by formalizing the expanded project vision, confirmed requirements, preferences,
and non-goals.

Reconcile the existing roadmap with the expanded application direction while preserving completed
prototype work and previously captured ideas.

Update the README to reflect the expanded project direction and provide an entry point into the
repository's development methodology.

Continue evaluating the development methodology through practical use rather than speculative
workflow expansion.

## Open Decisions

- Final database and persistence strategy.
- Chat component library and streaming integration.
- Authentication implementation.
- Automation engine and planner migration approach.
- Production VM topology and recovery arrangements.

## Future Considerations

See [the project backlog](backlog.md) for captured ideas, deferred capabilities, infrastructure
opportunities, and development methodology improvements.

Review relevant entries during milestone planning and project reconciliation rather than loading the
entire backlog into every development session.

## Verification

The expanded application has not yet been implemented.

No new production services or migrations have been performed as part of M0.

Update this section as work is implemented and verified.
