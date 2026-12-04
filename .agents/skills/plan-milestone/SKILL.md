---
name: plan-milestone
description: Develop, evaluate, or revise a Kestrel development milestone by defining meaningful objectives, bounded scope, prerequisites, work items, acceptance criteria, risks, and human approval checkpoints.
---

# Plan Development Milestone

## Objective

Establish an achievable, meaningful, and verifiable development milestone that advances Kestrel's
approved direction without introducing unmanaged scope creep.

Support both new milestone proposals and revisions to existing milestones.

## Activation

Use this workflow when:

- Planning a new development milestone.
- Preparing to transition between milestones.
- Revising the scope of an existing milestone.
- Dividing an excessively large milestone into smaller increments.
- Reconsidering milestone priorities or dependencies.
- Translating approved roadmap objectives into actionable work.

Do not invoke for ordinary implementation tasks already covered by an approved milestone.

## Required Context

Consult:

- AGENTS.md
- docs/workflows.md
- docs/status.md
- docs/roadmap.md
- The applicable milestone specification, if one exists.

Consult relevant vision, requirements, architecture, backlog, decision records, and implementation
evidence as necessary.

Inspect relevant issue-tracking information when available and useful. Missing access to a
project-management platform must not prevent otherwise appropriate milestone planning.

## Procedure

### 1. Establish Current State

Identify:

- The active milestone and its status.
- Verified implementation progress.
- Outstanding commitments, blockers, and dependencies.
- Relevant approved roadmap objectives.
- Relevant deferred ideas or unresolved decisions.

Distinguish documented intentions from verified implementation.

Do not assume that the preceding milestone is complete merely because its implementation tasks
appear finished.

### 2. Define the Objective

Identify the meaningful outcome the proposed milestone should achieve.

Explain:

- Why the objective is valuable.
- How it advances the project's approved direction.
- What becomes possible or more useful after completion.
- Why the milestone should be undertaken at this point.

Prefer outcomes over technology adoption as milestone objectives.

### 3. Establish Scope

Define:

- Required capabilities or deliverables.
- Prerequisites and dependencies.
- Explicit non-goals.
- Applicable architectural and security constraints.
- Decisions requiring project-owner involvement.

Review relevant backlog items without automatically incorporating them into the milestone.

Prefer the smallest independently valuable milestone that adequately achieves the objective.

Split excessively broad milestones when doing so would improve delivery, verification, or
project-owner understanding.

### 4. Investigate Uncertainties

Identify significant technical uncertainties, risks, and dependencies.

Conduct research proportionate to their consequences.

Invoke relevant specialized workflows when appropriate and available. Examples include technology
selection, security assessment, scope assessment, and decision review.

Do not require every specialized workflow to run for every milestone.

Distinguish decisions that must be resolved before implementation from decisions that can safely be
deferred.

### 5. Develop Acceptance Criteria

Define observable conditions that establish whether the milestone has achieved its objective.

Acceptance criteria should be:

- Specific enough to evaluate.
- Relevant to the milestone's objective.
- Appropriate to its risk and complexity.
- Independent of unnecessary implementation assumptions.

Include verification, documentation, security, deployment, or recovery requirements when relevant.

Distinguish acceptance criteria from implementation tasks.

### 6. Develop the Work Breakdown

Organize the proposed work into small, reviewable increments.

Identify:

- Dependencies between work items.
- Recommended implementation order.
- Significant human decision checkpoints.
- Opportunities for independent verification.
- Work that may be delegated or automated.

Avoid excessive task decomposition.

Prefer repository-backed milestone checklists and work-item documentation.

Introduce separate repository-owned work-item records when individual tasks require substantial
detail, independent tracking, or coordination across multiple sessions.

Forge issues and project boards may supplement these records when they provide meaningful benefits,
but should not become mandatory dependencies or duplicate authoritative information.

Do not create or modify remote issues, projects, or milestones without authorization.

### 7. Present the Milestone Proposal

Provide a human-review briefing containing:

- The proposed objective and expected outcome.
- Scope and significant non-goals.
- Important dependencies and risks.
- Proposed acceptance criteria.
- Alternatives or sequencing decisions.
- Remaining uncertainties.
- A recommendation for proceeding.

Explain consequential decisions before treating them as approved.

Identify any proposed changes to existing commitments.

### 8. Record the Approved Plan

Following project-owner approval, prepare or revise the relevant milestone specification.

Identify necessary updates to the roadmap, status, backlog, decision records, and issue-tracking
references.

Avoid duplicating authoritative information across project records.

Repository milestone documents define approved milestone scope and acceptance criteria. Forge issues
and boards may track individual work items and provide additional views.

Preserve the rationale for significant scope changes.

### 9. Prepare for Execution

Identify the first recommended implementation increment and any remaining prerequisites.

Suggest appropriate verification procedures and Git commit messages for the planning changes.

Ensure the project owner can understand the milestone's objective, current position, and immediate
next action.

## Revising Existing Milestones

When revising an existing milestone:

- Compare the proposal with its currently approved scope.
- Explain what is being added, removed, deferred, or changed.
- Identify effects on existing work and acceptance criteria.
- Preserve relevant historical decisions and rationale.
- Obtain approval for consequential scope changes.
- Do not mark removed or deferred requirements as completed.

## Constraints

- Do not silently expand project scope.
- Do not treat backlog entries as approved commitments.
- Do not introduce technologies merely to make a plan more comprehensive.
- Do not require arbitrary deadlines or estimates.
- Do not confuse completed implementation tasks with satisfied acceptance criteria.
- Do not declare a milestone complete through this workflow.
- Keep planning effort proportionate to the milestone.

## Completion Criteria

The milestone proposal has a clear objective, justified scope, appropriate prerequisites, verifiable
acceptance criteria, manageable work increments, and identified approval requirements.

Approved and proposed decisions are clearly distinguished.

The project owner understands the intended outcome and the recommended next action.
