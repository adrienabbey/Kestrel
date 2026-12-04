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

Establish the initial development governance, workflow system, milestone specification, and working
memory.

## Recommended Next Action

Review and commit the initial M0 foundation documents.

Then formalize the project vision and confirmed requirements before revising the existing
architectural documentation.

## Open Decisions

- Final database and persistence strategy.
- Chat component library and streaming integration.
- Authentication implementation.
- Automation engine and planner migration approach.
- Production VM topology and recovery arrangements.

## Future Considerations

Capture the following in the structured project backlog:

- Android PWA and native widgets.
- Private notifications and voice assistance.
- Google Tasks replacement.
- Personal document retrieval and organization.
- Controlled actions and personal agents.
- Self-hosted Git and CI/CD.
- Isolated coding agents.
- Off-site backups and automated snapshots.

## Verification

The expanded application has not yet been implemented.

No new production services or migrations have been performed as part of M0.

Update this section as work is implemented and verified.
