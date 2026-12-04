# Development Workflows

## Purpose

Kestrel uses modular, reusable development workflows to support consistent AI-assisted engineering
without requiring every procedure to be loaded into every session.

The system follows progressive disclosure: discover relevant workflows, load their instructions, and
consult supporting resources only when needed.

## Governance

AGENTS.md defines the project's overarching development rules and authority boundaries.

Workflows provide specialized procedures. They do not grant additional permissions or override
project governance.

Project facts and accepted decisions belong in the relevant project documentation, rather than being
duplicated across workflow instructions.

## Routing Procedure

1. Identify the user's immediate objective.
2. Identify the active milestone when applicable.
3. Determine whether a specialized workflow is necessary.
4. Select the smallest appropriate set of workflows.
5. Load their SKILL.md files and required references.
6. Identify applicable human approval requirements.
7. Follow the selected procedures within the approved scope.

Do not load every workflow by default.

For substantial tasks, briefly identify the selected workflows and explain why they are relevant.

If an appropriate workflow does not yet exist, use ordinary engineering judgment and project
governance. Propose a new workflow only if its expected value justifies maintaining it.

## Workflow Composition

A workflow may invoke another workflow when specialized guidance is necessary to complete part of
its objective.

The initiating workflow remains responsible for the overall objective and scope.

Avoid duplicate activation, circular dependencies, and unbounded recursive invocation.

Stop and consult the project owner when a consequential decision exceeds the approved scope.

## Available Workflows

| Workflow | Activate when |
| --- | --- |
| maintain-workflows | Creating, changing, consolidating, or retiring development procedures |
| plan-milestone | Planning, evaluating, or revising development milestones |
| resume-session | Starting or resuming substantial development work |
| close-session | Concluding development sessions and preserving project continuity |

Workflow instructions are located at:

.agents/skills/\<workflow-name>/SKILL.md

## Planned Workflows

The following are proposed, not yet implemented:

- assess-scope
- select-technology
- review-decision
- evaluate-workflow
- implement-feature
- review-changes
- verify-changes
- troubleshoot
- assess-security
- prepare-release
- deploy-release
- recover-system
- delegate-agent-task
- review-project

Develop these incrementally in response to demonstrated needs.

## Workflow Design

Prefer the open Agent Skills specification:

<https://agentskills.io/specification>

Each workflow should identify:

- Its purpose and activation conditions.
- Required inputs and relevant project knowledge.
- Procedures and applicable constraints.
- Expected outputs and completion criteria.
- Relevant human approval checkpoints.
- Failure handling and limitations.

Additional references, templates, scripts, and evaluation cases may be introduced when useful.

Keep instructions focused and avoid duplicating information already maintained elsewhere.

## Workflow Improvement

Workflow changes should address an observable problem or a clearly justified improvement
opportunity.

Evaluate changes for correctness, context efficiency, maintenance burden, human understanding, and
scope control.

Prefer the simplest procedure that reliably accomplishes the objective.

Do not recursively optimize workflows or allow a workflow to modify its own governance without human
review.
