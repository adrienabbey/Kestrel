---
name: close-session
description: Conclude or pause a Kestrel development session by reconciling completed work, preserving decisions and ideas, recording verification results, and preparing a reliable handoff for future sessions.
---

# Close Development Session

## Objective

Preserve sufficient project knowledge and working memory to enable reliable continuation in a future
session.

Ensure meaningful progress, unfinished work, decisions, and newly discovered ideas are not lost when
conversational context becomes unavailable.

## Activation

Use this workflow when:

- Concluding a substantial development session.
- Pausing development for an extended period.
- Preparing to move to a new LLM conversation.
- Reaching a meaningful development checkpoint.
- The project owner requests a handoff or progress update.

Do not require a full session handoff after every minor interaction.

## Required Context

Consult:

- AGENTS.md
- docs/workflows.md
- docs/status.md
- The active milestone specification.
- Relevant session objectives, decisions, and outcomes.

Inspect repository changes and verification evidence where accessible.

Consult other project documentation only when relevant.

## Procedure

### 1. Reconcile Session Outcomes

Identify:

- Work completed during the session.
- Work attempted but not completed.
- Changes prepared but not yet applied.
- Changes applied but not yet committed or pushed.
- Verification performed and its results.
- Outstanding failures, blockers, or uncertainties.

Distinguish observed repository state from reported local changes and proposed modifications.

Do not record unexecuted tests as successful.

### 2. Preserve Decisions

Identify significant decisions made during the session.

Determine whether they belong in:

- Architecture decision records.
- Project requirements or architecture documentation.
- Milestone specifications.
- Development governance or specialized workflows.

Distinguish accepted decisions from unresolved proposals.

Do not duplicate information unnecessarily.

### 3. Capture Ideas and Improvements

Identify meaningful ideas, deferred capabilities, research opportunities, and potential improvements
raised during the session.

Compare them with existing relevant backlog entries.

Prepare appropriate additions or revisions while preserving the motivation and context of each idea.

Identify recurring workflow problems or opportunities for process improvement.

Do not automatically expand the active milestone or initiate unrelated research.

### 4. Reconcile Milestone Progress

Review affected work items and acceptance criteria.

Recommend marking items complete only when the relevant requirements have been satisfied.

Distinguish implementation completion from verification and milestone completion.

Identify remaining dependencies and significant scope changes requiring approval.

### 5. Update Working Memory

Prepare appropriate updates to docs/status.md.

Preserve:

- The active milestone and current development focus.
- Recent meaningful progress.
- Outstanding work and blockers.
- Unresolved decisions.
- Relevant verification results.
- The recommended next development increment.

Keep the status document concise.

Reference durable project records rather than copying their contents into working memory.

Do not create unnecessary session logs when existing documentation and Git history provide adequate
continuity.

### 6. Provide a Handoff Briefing

Present a concise summary explaining:

- What was accomplished.
- What has been verified.
- What remains incomplete.
- Important decisions or assumptions.
- Newly captured ideas.
- Documentation or repository changes still awaiting action.
- The recommended next step and its rationale.

Identify any significant decisions the LLM made within the approved scope.

Identify relevant information the project owner should review before proceeding.

### 7. Prepare Repository Updates

Provide complete files or targeted replacements as appropriate.

Suggest descriptive Git commit messages.

Clearly distinguish proposed updates from applied changes.

If documentation updates cannot be applied or verified, identify the remaining action needed to
preserve continuity.

## Constraints

- Do not claim that proposed changes have been applied.
- Do not discard meaningful unfinished work or deferred ideas.
- Do not treat a session handoff as milestone approval.
- Do not automatically perform destructive cleanup.
- Do not modify remote repositories or external systems without authorization.
- Keep administrative effort proportionate to the session.

## Completion Criteria

Meaningful progress, decisions, verification results, unfinished work, and relevant new ideas are
preserved in appropriate project records or clearly identified pending updates.

A future development session can determine where to resume without relying exclusively on previous
conversations.
