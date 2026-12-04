---
name: resume-session
description: Resume Kestrel development by reconstructing project context, verifying repository state, identifying unfinished work, and presenting a concise human-directed development briefing.
---

# Resume Development Session

## Objective

Enable productive continuation of Kestrel development without requiring the project owner or LLM to
reconstruct previous conversations manually.

Establish sufficient context to proceed safely and effectively while avoiding unnecessary context
consumption.

## Activation

Use this workflow when:

- Beginning a substantial development session.
- Resuming work after an interruption or extended absence.
- Continuing development in a new LLM conversation.
- The project owner requests a development status briefing.
- Existing conversational context is insufficient or unreliable.

Do not invoke for isolated questions or trivial changes that do not require broader project context.

## Required Context

Consult:

- AGENTS.md
- README.md
- docs/status.md
- docs/workflows.md
- The active milestone specification.

Consult relevant architecture, roadmap, decision records, security documentation, and source code as
necessary.

Do not load the entire documentation collection by default.

## Procedure

### 1. Establish Repository Context

Identify the available repository or working copy.

Determine the current branch, revision, and relevant recent changes where accessible.

Inspect local working-tree changes when local access is available.

Do not assume the default branch contains the latest work.

If the relevant branch or local changes cannot be inspected, state the limitation and distinguish
verified information from project-owner reports.

Prefer repository-owned information and standard Git operations over platform-specific
project-management services.

### 2. Reconstruct Project State

Determine:

- The project's overall direction.
- The active milestone and its objective.
- Recently completed work.
- Outstanding implementation tasks.
- Unmet acceptance criteria.
- Pending decisions, risks, and blockers.
- The last documented recommended next action.

Distinguish proposed, accepted, implemented, verified, and deployed work.

Compare documentation with available implementation evidence.

Identify meaningful inconsistencies without automatically initiating a comprehensive project audit.

### 3. Identify Relevant Context

Determine which additional documentation and specialized workflows are needed for the anticipated
work.

Load the minimum sufficient context.

Review relevant deferred ideas only when they may materially affect the current objective.

Do not reactivate unrelated work simply because it appears in the backlog.

### 4. Prepare a Human-Readable Briefing

Present a proportionate summary containing:

- The big-picture project direction.
- The active milestone and current position.
- Verified progress since the previous checkpoint.
- Outstanding decisions, dependencies, and blockers.
- Potentially overlooked requirements or unfinished work.
- The recommended next development increment.
- Important uncertainties or unavailable information.

Explain why the recommended increment is appropriate.

Keep routine briefings concise. Expand when the project owner has been absent for an extended period
or when significant changes require explanation.

### 5. Establish the Session Objective

Determine whether the session should focus on:

- Exploration and brainstorming.
- Collaborative design.
- Guided implementation.
- Explicitly authorized delegated implementation.
- Review, troubleshooting, or maintenance.

Respect an objective already provided by the project owner.

When meaningful choices remain, present alternatives and recommend a direction.

Obtain approval before initiating consequential changes or expanding the approved scope.

### 6. Route Subsequent Work

Identify applicable specialized workflows using docs/workflows.md.

Proceed within the approved objective and applicable governance.

Propose documentation corrections when project records are stale or inconsistent.

Capture significant new ideas without automatically adding them to the active milestone.

## Constraints

- Do not assume access to a particular Git hosting platform.
- Do not mistake planning documents for implementation evidence.
- Do not claim inaccessible work has been verified.
- Do not silently switch branches or modify external systems.
- Do not activate unnecessary workflows.
- Do not expand the session objective without approval.

## Completion Criteria

The project owner and LLM share a grounded understanding of the current project state, active
objective, outstanding decisions, and recommended next action.

Relevant limitations and uncertainties are identified.
