---
name: maintain-workflows
description: Create, revise, simplify, consolidate, or retire Kestrel development workflows when recurring problems, missing guidance, excessive complexity, or opportunities for meaningful process improvement are identified.
---

# Maintain Development Workflows

## Objective

Improve Kestrel's AI-assisted development procedures while preserving human authority, context
efficiency, portability, and engineering effectiveness.

## Activation

Use this workflow when:

- A recurring activity lacks appropriate guidance.
- Existing instructions repeatedly cause poor results.
- Workflows duplicate or contradict one another.
- A procedure has become unnecessarily complex.
- The project owner requests a workflow improvement.
- Changes to project requirements invalidate existing procedures.

Do not activate solely because further optimization is theoretically possible.

## Required Context

Consult:

- AGENTS.md
- docs/workflows.md
- The workflow being created or modified
- Relevant examples of the problem or desired improvement

Consult additional project documentation only as necessary.

## Procedure

### 1. Identify the Need

Describe:

- The observed problem or improvement opportunity.
- Its frequency, impact, and supporting evidence.
- The desired behavior.
- Whether the issue belongs in governance, routing, project documentation, or a specialized
  workflow.

### 2. Consider Alternatives

Evaluate whether to:

- Leave the current process unchanged.
- Clarify existing instructions.
- Create a specialized workflow.
- Split or combine existing workflows.
- Remove obsolete or unnecessary instructions.
- Introduce supporting examples, templates, or scripts.

Prefer the smallest change that addresses the need.

### 3. Prepare the Proposal

Explain the proposed change, its rationale, trade-offs, affected files, and expected improvement.

Distinguish evidence from assumptions.

Identify any change affecting project governance, security, permissions, or human involvement.

Do not treat the proposed change as approved.

### 4. Obtain Human Review

Present consequential changes before adoption.

The project owner must retain control over changes affecting governance, security, approval
boundaries, and collaboration preferences.

### 5. Prepare the Revision

Produce a focused, reviewable revision.

For new specialized skills, follow the Agent Skills specification where practical.

Include clear activation conditions, expected outputs, constraints, and completion criteria.

Update workflow discovery information when necessary.

Avoid duplicated project facts and unnecessary references.

### 6. Evaluate

Use representative scenarios when appropriate.

Consider:

- Correctness and completeness.
- Appropriate workflow activation.
- Context efficiency.
- Human understanding and control.
- Maintenance effort.
- Safety and scope discipline.

Distinguish tested results from expected improvements.

### 7. Record and Conclude

Identify documentation updates and suggest a Git commit message.

Record unresolved issues or future evaluation needs.

Stop once the original improvement objective has been adequately addressed.

## Constraints

- Do not recursively invoke this workflow.
- Do not modify project governance without explicit approval.
- Do not remove safety or human-review requirements merely to improve speed or reduce context usage.
- Do not create workflows for every isolated activity.
- Do not claim an improvement has been validated without appropriate evidence.
- Do not allow process improvement to indefinitely delay useful product development.

## Completion Criteria

The proposed workflow change is understandable, scoped, reviewable, proportionate to the identified
need, and consistent with Kestrel's governing principles.
