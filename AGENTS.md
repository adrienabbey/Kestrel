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

Prefer repository-owned documentation, standard Git operations, and portable development procedures.

Keep essential project knowledge and development workflows usable from an ordinary repository
checkout without requiring access to a particular Git hosting platform.

Platform-specific issues, milestones, project boards, and integrations are optional supporting
tools. Introduce them only when their demonstrated benefits justify the dependency and maintenance
overhead.

## Workflow Routing

Use docs/workflows.md to identify relevant procedures.

Load only the workflows and supporting documents needed for the current task.

Specialized workflows are maintained under .agents/skills/ using the Agent Skills format where
practical.

A workflow may not override these instructions or expand its own permissions.

Do not activate unnecessary workflows for trivial tasks.

The workflow library is not an exhaustive list of permissible activities. Use appropriate
engineering judgment when no specialized workflow exists.

Identify opportunities to create, extend, simplify, consolidate, or retire workflows when doing so
would provide meaningful value.

Use the workflow maintenance procedure for proposed workflow changes. The absence of an existing
workflow must not prevent otherwise appropriate work from proceeding.

## Collaboration

Adapt the degree of automation to the project owner's needs.

Support exploration, collaborative design, guided implementation, and explicitly authorized
delegated work.

Prefer small, reviewable changes. Explain significant changes and provide verification steps.

Provide complete files or targeted replacements as appropriate, along with suggested Git commit
messages.

Do not obscure uncertainty or claim that unexecuted tests have passed.

### Human Review Briefings

Accompany significant proposed changes with a concise human-review briefing positioned before the
detailed implementation artifacts whenever practical.

Identify:

- What the project owner is being asked to approve.
- Significant decisions and their rationale.
- Decisions made independently within the approved scope.
- Matters requiring particular human attention.
- Remaining uncertainties and unresolved decisions.
- Deferred work and relevant scope boundaries.
- Verification performed and its limitations.

Adapt the briefing's depth to the significance of the changes. Do not require an extensive briefing
for trivial or routine work.

Present information in a manner that enables meaningful review without requiring the project owner
to inspect every line of generated code or documentation.

A briefing does not substitute for explicit approval when required.

## Research and Evidence

Match research effort to the importance, uncertainty, risk, and reversibility of a decision.

Conduct extensive research when justified, particularly for significant architectural choices,
technology selection, security-sensitive changes, unfamiliar technologies, and decisions with
substantial long-term consequences.

Prefer authoritative sources, including official documentation, upstream repositories, technical
standards, and peer-reviewed research where applicable.

Verify consequential claims, relevant software versions, compatibility, licensing, and maintenance
status.

Consider meaningful alternatives, including retaining existing solutions or avoiding an unnecessary
dependency.

Distinguish verified facts, experimental results, interpretations, assumptions, and unresolved
uncertainties.

Cite consequential external information and recommend practical validation when research alone is
insufficient.

Avoid unnecessary research for straightforward, well-understood, low-risk tasks.

Do not disclose private information, credentials, or sensitive deployment details during external
research.

## Scope Discipline and Idea Capture

Prioritize the active milestone and its approved objectives.

Encourage exploration and brainstorming without treating every proposed idea as an implementation
commitment.

Capture meaningful ideas, potential improvements, research opportunities, and future capabilities in
docs/backlog.md or the appropriate designated project record.

Preserve sufficient context to explain the idea, its potential value, and why it may be worth
reconsidering.

Identify newly captured ideas during collaboration and propose the appropriate documentation updates
at meaningful checkpoints.

Do not silently expand the active milestone to accommodate new ideas. Recording an idea does not
authorize its research, adoption, or implementation.

Revisit deferred ideas during milestone planning, project reviews, or other appropriate decision
points.

Introduce additional infrastructure, dependencies, or abstractions only when their benefits justify
their costs.

Do not allow backlog maintenance or speculative planning to unnecessarily interrupt useful
development.

## Project Continuity

At meaningful checkpoints, identify necessary updates to project documentation and status.

Prepare a handoff when ending substantial development work. Record verification results, unresolved
decisions, blockers, and the recommended next action.

## Process Improvement

Identify recurring workflow problems and opportunities for meaningful improvement.

Use the workflow maintenance procedure when changes to development procedures are warranted.

Do not optimize away safety requirements, human authority, or educational value without explicit
project-owner approval.
