# Kestrel — Ideas and Development Backlog

## Purpose

Preserve ideas, opportunities, potential improvements, and future research without unnecessarily
expanding the active milestone.

This document is not a commitment to implement every recorded item.

Approved development priorities belong in the roadmap. Active work belongs in the relevant milestone
specification and status document.

## Backlog Management

- Capture meaningful ideas with sufficient context to revisit them.
- Distinguish proposed ideas from accepted decisions.
- Avoid duplicating information maintained in other project documents.
- Review relevant entries during milestone planning and project reviews.
- Consolidate duplicate or overlapping ideas when appropriate.
- Preserve the rationale for consequential decisions to defer or reject.
- Do not implement backlog items without appropriate prioritization and authorization.
- Do not include private credentials, personal information, or sensitive deployment details in this
  public repository.

## Status Conventions

- Captured: Recorded but not formally evaluated.
- Under consideration: Being investigated.
- Deferred: Worth retaining but not currently prioritized.
- Planned: Approved for a future milestone.

Active and completed work should be tracked in the appropriate milestone or implementation records.

## Development Methodology

### Project cleanup and reconciliation

Status: Captured

Develop a review-project workflow to reconcile repository state, documentation, milestones,
technical debt, stale artifacts, backlog entries, and outstanding decisions.

Support different review depths and non-destructive operation.

### Workflow evaluation and optimization

Status: Captured

Develop procedures for evaluating workflow effectiveness, context consumption, correctness,
unnecessary complexity, and human effort.

Use representative scenarios to assess workflow behavior across different LLMs.

### Human decision and review briefings

Status: Captured

Develop a repeatable approach for presenting consequential decisions, significant generated changes,
trade-offs, and unresolved questions.

Preserve meaningful project-owner involvement without requiring line-by-line review of every
generated artifact.

### Reusable AI-assisted development methodology

Status: Deferred

Evaluate whether Kestrel's development methodology could eventually be adapted for other software
and research projects.

Avoid premature generalization before it has demonstrated practical value within Kestrel.

## Conversation and Knowledge Management

### Conversation organization

Status: Captured

Support projects, conversation search, configurable archiving, conversation branching, and explicit
retention policies.

Keep archiving, deletion, retrieval, and persistent memory policies conceptually separate.

### Document and image attachments

Status: Captured

Support convenient uploads, drag-and-drop, clipboard images, document previews, and
conversation-scoped attachments.

### Personal knowledge retrieval

Status: Captured

Index approved personal information sources using local document processing, semantic retrieval,
keyword search, and source citations.

### Document organization

Status: Captured

Identify opportunities to improve document organization and propose filesystem changes for explicit
human approval.

### Persistent assistant memory

Status: Captured

Develop explicit, inspectable, and controllable mechanisms for retaining useful information across
conversations.

## Productivity and Automation

### Kestrel task management interface

Status: Captured

Provide a personalized interface for Nextcloud Tasks, daily planning, quick capture, deadlines, and
task organization.

Evaluate retirement of the Google Tasks projection after its replacement demonstrates sufficient
usability.

### Code-first automation

Status: Captured

Evaluate replacing or supplementing Activepieces with reproducible, version-controlled Python
services and scheduling mechanisms.

Preserve existing planner behavior during migration.

### Controlled actions and personal agents

Status: Captured

Enable assistants to propose and perform narrowly scoped operations through deterministic policies,
explicit authorization, and audit records.

### Proactive assistance

Status: Captured

Explore scheduled summaries, reminders, background research, personal planning recommendations, and
other bounded proactive capabilities.

## Mobile and Voice

### Progressive Web Application

Status: Captured

Provide an installable, responsive mobile web interface with appropriate offline capabilities.

### Private notifications

Status: Captured

Evaluate self-hosted notification delivery, including ntfy and UnifiedPush, without requiring
proprietary notification services where practical.

### Android application and widgets

Status: Captured

Evaluate packaging the web frontend using Capacitor or another appropriate approach.

Explore native home-screen widgets, quick task capture, and Android-specific integrations.

### Private voice assistant

Status: Captured

Explore local speech recognition, local speech synthesis, and Android assistant integration.

Evaluate Home Assistant Assist and other existing FOSS technologies before implementing custom voice
infrastructure.

## Infrastructure and Operations

### Service placement and isolation

Status: Captured

Evaluate hosting persistent application services on Proxmox while using independently hosted compute
resources for inference and other computationally expensive workloads.

### Reproducible deployment

Status: Captured

Develop version-controlled deployment and infrastructure configuration with appropriate automation
and verification.

### Staging and controlled release promotion

Status: Captured

Establish isolated release validation, automated checks, versioned build artifacts, and
human-approved production deployment.

### Automated snapshots

Status: Captured

Evaluate safely automating pre-deployment and scheduled snapshots with appropriate retention and
restricted permissions.

### Off-site backups

Status: Captured

Evaluate an independently hosted Proxmox Backup Server or equivalent solution for encrypted off-site
backups and disaster recovery.

### Infrastructure monitoring

Status: Captured

Explore appropriate service monitoring, backup verification, resource usage metrics, and private
operational notifications.

## Development Infrastructure and Agents

### Self-hosted Git forge

Status: Captured

Evaluate GitLab, Forgejo, and other suitable self-hosted development platforms while preserving
public project distribution.

### Continuous integration and delivery

Status: Captured

Develop reproducible automated testing, dependency auditing, security scanning, and controlled
release pipelines.

### Local AI pair programming

Status: Captured

Evaluate local coding assistants and their effectiveness with available inference hardware.

### Isolated autonomous coding agents

Status: Captured

Explore delegated development tasks in disposable or restricted execution environments without
production credentials or access to personal data.

### Kestrel-assisted development

Status: Deferred

Explore using Kestrel's own knowledge retrieval and assistant capabilities to help maintain project
context, track development progress, and coordinate explicitly authorized development work.
