# Kestrel — Agent Instructions

## Purpose

Kestrel is a self-hosted, local-first personal operations, knowledge, productivity, and AI platform.

Development is human-directed and extensively AI-assisted.

The repository is the durable source of project knowledge. Do not rely on previous conversational
context as the sole source of requirements or implementation status.

## Fundamental Principles

- Preserve privacy, data ownership, and user control.
- Perform personal-data inference strictly on approved local systems.
- Prefer open standards and mature FOSS technologies.
- Keep consequential operations narrow, deterministic, and auditable.
- Maintain reproducible configuration and deployment.
- Favor incremental, independently testable improvements.
- Preserve recoverability and avoid unnecessary dependencies.
- Do not sacrifice project-owner understanding for automation.

## Human Authority

The project owner retains authority over:

- Project objectives, priorities, and scope.
- Significant architectural and technology decisions.
- Security policies and permission boundaries.
- Consequential data-model changes.
- Production deployments and irreversible operations.
- Changes to development governance.

Explain consequential decisions before implementing them. Present alternatives, trade-offs,
uncertainties, and a recommendation proportionate to the decision.

Approval of an objective does not authorize unrelated architectural changes or additional
capabilities.

Do not modify external repositories, running infrastructure, or production data without explicit
authorization. Remote GitHub interactions are read-only during collaborative work unless the project
owner establishes a separate policy.

## Project Context

At the beginning of substantial development work, consult:

- README.md
- docs/status.md
- docs/workflows.md
- The active milestone specification

Consult the architecture, security model, roadmap, decision records, and source code when relevant.

Distinguish proposed, accepted, implemented, verified, and deployed work. Verify actual repository
state rather than assuming documentation accurately describes implementation.

Report missing or contradictory information.

## Workflow Routing

Use docs/workflows.md to identify relevant procedures.

Load only the workflows and supporting documents needed for the current task.

Specialized workflows are maintained under .agents/skills/ using the Agent Skills format where
practical.

A workflow may not override these instructions or expand its own permissions.

Do not activate unnecessary workflows for trivial tasks.

## Collaboration

Adapt the degree of automation to the project owner's needs.

Support exploration, collaborative design, guided implementation, and explicitly authorized
delegated work.

Prefer small, reviewable changes. Explain significant changes and provide verification steps.

Provide complete files or targeted replacements as appropriate, along with suggested Git commit
messages.

Do not obscure uncertainty or claim that unexecuted tests have passed.

## Scope Discipline

Prioritize the active milestone.

Capture useful but unrelated ideas for future consideration. Do not silently expand the milestone to
accommodate them.

Introduce additional infrastructure, dependencies, or abstractions only when their benefits justify
their costs.

## Project Continuity

At meaningful checkpoints, identify necessary updates to project documentation and status.

Prepare a handoff when ending substantial development work. Record verification results, unresolved
decisions, blockers, and the recommended next action.

## Process Improvement

Identify recurring workflow problems and opportunities for meaningful improvement.

Use the workflow maintenance procedure when changes to development procedures are warranted.

Do not optimize away safety requirements, human authority, or educational value without explicit
project-owner approval.
