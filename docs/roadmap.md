# Kestrel — Development Roadmap

## Purpose

This document establishes Kestrel's prioritized development direction.

The [product vision](vision.md) describes the project's motivation, guiding principles, and
long-term aspirations.

The [product requirements](requirements.md) define applicable behavioral expectations, constraints,
and preferences.

The [ideas backlog](backlog.md) preserves additional opportunities, research questions, and
potential improvements.

Individual milestone specifications establish approved development scope and acceptance criteria.

The [development status](status.md) describes current progress and recommended next actions.

## Adaptive Planning

Kestrel should advance through meaningful, independently valuable, and verifiable improvements.

The roadmap establishes development priorities rather than a fixed implementation schedule.

Future development horizons are intentionally less detailed than active milestones.

Development priorities, sequencing, and technical approaches may change as new information,
experimentation, practical experience, and technological developments warrant.

Previously approved plans should not be followed solely because work has already been invested in
them.

The project owner and AI development assistants should actively identify opportunities to improve
existing plans, simplify implementation, reconsider assumptions, and pursue more effective
alternatives.

Consequential changes should preserve their rationale and receive appropriate human review.

Adaptation should remain deliberate rather than becoming unmanaged scope expansion.

## Current Implementation Baseline

Kestrel currently contains a deterministic daily task-planning prototype.

The canonical executable implementation is:

[flows/build-kestrel-today.json](../flows/build-kestrel-today.json)

The prototype establishes the following capabilities:

- Reproducible Docker Compose configuration.
- Repository hygiene, security documentation, and secret scanning.
- Activepieces orchestration with separate application and worker services.
- Sandboxed deterministic code execution.
- Read-only ingestion of approved Nextcloud Tasks collections through CalDAV.
- Normalization of relevant VTODO metadata.
- Deterministic task prioritization and deadline handling.
- Collection-specific planning behavior.
- Future-start suppression and mandatory deadline visibility.
- Early attention for high-priority academic work.
- Rotating review of stale undated tasks.
- Projection into the Google Tasks list named `Kestrel Today`.
- Idempotent projection reconciliation and ranking.
- Preservation of source task identity and selection reasoning.
- Exclusion of unmanaged Google tasks from reconciliation.
- Portable flow configuration and documented setup procedures.

Nextcloud Tasks remains authoritative.

The Google Tasks projection is rebuildable derived state.

Ollama is included in the existing deployment stack but is not required by the current planner.

See the following documents for additional implementation details:

- [Architecture](architecture.md)
- [Security model](security-model.md)
- [Planner policy](planner-policy.md)
- [Setup reference](setup-reference.md)
- [Guided setup](guided-setup-prompt.md)

The existing prototype should remain operational while the expanded application is developed unless
a separately reviewed operational pause is approved. The owner reported limited engagement with
the separate daily task projection; preserving the implementation and policy may be more valuable
than keeping it continuously running. See [the current checkpoint](status.md#m03-checkpoint) for
the pending decision.

Repository artifacts and previously documented implementation results do not establish that the
current production deployment has been independently verified.

### Outstanding Prototype Validation

A clean-install walkthrough using only the public repository and guided setup documentation remains
outstanding.

Record compatibility issues and documentation limitations if such validation is undertaken.

The priority of additional prototype onboarding work should depend on its usefulness during
coexistence, migration, and recovery.

Broad public adoption is not an immediate development objective.

## Development Priorities

### Core Capabilities

The minimum worthwhile product consists of:

1. Private conversational AI.
2. Persistent conversations and organized projects.
3. Intelligent task planning.
4. Email triage and obligation detection.

These outcomes should receive substantial development priority.

They do not need to be delivered simultaneously.

Each meaningful increment should provide useful functionality without unnecessarily depending on the
completion of the entire core product.

### Secondary Capabilities

Particularly desirable extensions include:

- AI-integrated note-taking.
- Cross-conversation memory.
- A daily productivity dashboard.

These capabilities may be introduced earlier where they provide significant value, support core
functionality, or require relatively little additional effort.

### Aspirational Capabilities

Longer-term opportunities include:

- Curated and living personal knowledge.
- Reflective background processing.
- Capacity-aware productivity assistance.
- Assistant-initiated conversations.
- Intelligent information organization.
- Controlled delegated operations.
- Self-initiated research and improvement proposals.
- Unified productivity workspaces.
- Advanced resource-aware inference orchestration.

These capabilities provide direction and motivation without becoming prerequisites for initial
product usefulness.

See the [ideas backlog](backlog.md) for additional opportunities and research considerations.

## Current Milestone

### M0 — Project Foundation and Architecture Validation

Establish the foundations needed for reliable application development while preserving the existing
task-planning prototype.

The approved scope is maintained in the [M0 milestone specification](milestones/m0.md).

M0 includes:

- Development governance.
- Product vision and requirements.
- Architecture and infrastructure planning.
- Significant technology decisions.
- Technical validation of important assumptions.
- Milestone review and initial implementation planning.

M0 should establish sufficient confidence to begin useful application implementation.

It should not attempt to resolve every long-term architectural question or implement the entire
product vision.

## Proposed Development Horizons

The following horizons describe a recommended development progression.

They are not approved milestone specifications, fixed release commitments, or mandatory
implementation sequences.

Define specific milestones, dependencies, scope, and acceptance criteria through the milestone
planning procedure when sufficient information is available.

### Private Conversational Assistant

Establish a useful, locally hosted conversational assistant.

Potential work includes:

- Application persistence and authentication foundations.
- Local inference integration.
- Conversational message exchange.
- Response streaming and cancellation.
- Persistent conversation history.
- Readable Markdown and code rendering.
- Conversation retrieval and continuation.
- Practical desktop-oriented interaction.
- Reproducible deployment and initial recovery procedures.
- Automated testing of applicable deterministic behavior.

Initial functionality should remain relatively narrow.

A successful outcome would allow the project owner to use Kestrel for ordinary private conversations
without depending on an external model provider.

The assistant should become useful before advanced memory, extensive integrations, or complex
inference orchestration are introduced.

### Organized Conversational Workspace

Extend the assistant with practical organization and context management.

Potential work includes:

- Projects and project-specific instructions.
- Conversation organization, search, and archiving.
- Contextual project resources.
- Conversation and project information boundaries.
- Deliberately isolated contexts.
- Document and image attachments.
- Appropriate attachment retention and processing controls.
- Initial long-conversation context management.
- Improved rendering and progressive disclosure where useful.
- Import and continuation of existing conversations from external AI assistants.

Introduce these capabilities incrementally.

Verify applicable context and information-access boundaries before connecting additional sensitive
personal information sources.

A successful outcome would support meaningful ongoing personal and project-based work while
preserving conversation continuity and information control.

### Intelligent Task Planning

Expand the existing planning capability into a more useful and integrated personal assistant.

Preserve the existing deterministic planner and policy until an alternative demonstrates sufficient
reliability and usefulness. Its operational disposition is a separate reviewed decision.

Reconsider the current planner policy in light of the expanded product vision.

Potential work includes:

- Regression tests for the existing planner.
- Read-only access to approved task and calendar collections.
- Review of task date, priority, effort, lead-time, and dependency semantics.
- Configurable planning policies where appropriate.
- Identification of malformed or inconsistent task metadata.
- Calendar-aware discretionary workload planning.
- Local model assistance with task prioritization and explanation.
- Identification of vague, oversized, blocked, or repeatedly deferred tasks.
- Task decomposition and stale-backlog review.
- Identification of neglected obligations.
- Native interfaces for reviewing plans and relevant task information.
- Controlled task proposals and appropriate authorization mechanisms.

Explore code-first automation and alternative orchestration approaches when their benefits justify
migration.

Preserve deterministic enforcement of hard constraints.

Changes to the documented planner policy should be deliberate, reviewable, and independently
testable.

A successful outcome would improve the user's ability to identify, prioritize, reconsider, and
accomplish meaningful work without requiring constant manual review of a large task backlog.

### Secure Email Intelligence

Introduce email as a core productivity information source.

Potential work includes:

- Evaluation of appropriate email integration protocols and provider interfaces.
- Narrowly scoped access to explicitly approved email accounts.
- Gmail integration and evaluation of Microsoft/Outlook integration where relevant.
- Sender admission and classification.
- Evaluation of available authentication and integrity information.
- Review of unknown senders without automated inference over message bodies.
- Restricted processing of eligible correspondence.
- Identification of important messages and unanswered correspondence.
- Extraction of explicit and candidate obligations.
- Duplicate detection and preservation of source provenance.
- Reviewable follow-up recommendations and task proposals.
- Appropriate safeguards against prompt injection and persistent information poisoning.

Email admission, content processing, task creation, mail organization, and correspondence sending
are distinct capabilities.

Approved sender status must not establish instruction authority or unrestricted trust.

Initial email intelligence should not require email-sending or arbitrary mailbox modification
authority.

A successful outcome would reduce the effort required to identify important correspondence,
forgotten follow-ups, and actionable obligations while maintaining appropriate information and
operational boundaries.

### Minimum Worthwhile Product Review

Once the core capability areas provide sufficient practical value, evaluate Kestrel through ordinary
daily use.

Consider:

- Whether conversational assistance is reliable and effective.
- Whether conversation and project organization is useful.
- Whether task planning reduces unnecessary administrative work.
- Whether email intelligence identifies meaningful obligations.
- Whether security and information boundaries remain appropriate.
- Whether retained information is recoverable.
- Whether the overall system is understandable and maintainable.
- Whether review and correction effort remains acceptable.

Identify missing functionality, significant reliability problems, and opportunities to simplify the
system.

Use practical experience to determine subsequent development priorities.

Completion of the core product does not imply that all associated requirements or potential
improvements have been implemented.

## High-Value Extensions

The following development areas should receive consideration as the core product matures.

Useful portions may be implemented earlier when justified.

### AI-Integrated Notes and Personal Knowledge

Explore deeper integration with existing note-taking and knowledge sources.

Potential work includes:

- Access to approved Joplin notebooks through appropriate Joplin-aware tooling.
- Preservation of note identity and provenance.
- Extraction of explicit action syntax where useful.
- Model-assisted interpretation and clarification of notes.
- Reviewable knowledge, decision, and task extraction.
- Retrieval over approved notes, documents, email, and conversations.
- Appropriate keyword, metadata, and semantic search.
- Source citations and permission-aware retrieval.
- A human-readable, personally browsable knowledge base.
- Native note-taking where its benefits justify the implementation effort.

Preserve original information and distinguish generated interpretations from established knowledge.

Evaluate native note-taking as a potential replacement for existing note applications rather than
assuming replacement is required.

### Cross-Conversation Memory

Introduce inspectable and controllable forms of persistent assistant memory.

Potential work includes:

- Explicitly retained user instructions and preferences.
- Context-aware memory retrieval.
- Provenance and correction mechanisms.
- Appropriate retention and deletion policies.
- Memory and knowledge access boundaries.
- Gradual evaluation of observational, operational, and reflective memory.

Avoid treating inferred information as established facts or user instructions.

More advanced memory formation should build upon demonstrated reliability and appropriate
information-integrity safeguards.

### Daily Productivity Dashboard

Provide a concise orientation experience for daily work.

Potential information includes:

- Prioritized tasks.
- Relevant calendar commitments.
- Email requiring attention.
- Outstanding decisions and action proposals.
- Important observations and recommendations.

Favor useful prioritization and convenient transition into other workspaces.

The dashboard should remain useful when inference is unavailable.

## Additional Productivity Integration Opportunities

The following opportunities originate partly from the original task-planning roadmap.

Their value and implementation order should be reconsidered as Kestrel develops its own interfaces
and integration capabilities.

Google Tasks was originally selected as a convenient Android-accessible task surface because
available Nextcloud task synchronization options did not adequately meet the project owner's needs.

Its use reflects a practical integration decision rather than a permanent architectural or product
requirement.

Future alternatives should be evaluated according to mobile accessibility, usability, reliability,
data ownership, and maintenance burden.

Preserve the existing projection until a suitable replacement demonstrates sufficient practical
value.

### Task Capture

Evaluate useful task-capture surfaces, including the previously proposed Google Tasks list named
`Kestrel Inbox`.

Potential work includes deterministic ingestion, metadata normalization, duplicate detection, source
provenance, and appropriately authorized creation of canonical tasks.

Define how successfully imported capture items are handled.

Preserve the distinction between inbound capture and outbound daily projection.

Do not introduce generic bidirectional synchronization without a demonstrated requirement.

### Google Tasks Completion Bridge

Reconsider whether completion of a Google projection should affect canonical Nextcloud task state.

Potential work includes:

- Defining completion semantics and the authority of completion events.
- Reliably mapping projections to canonical task identity.
- Preventing stale or duplicate projections from affecting unrelated records.
- Establishing narrowly scoped completion authority.
- Recording completion provenance.
- Preserving safe failure and recovery behavior.

This capability may become unnecessary if a native Kestrel task interface provides sufficient
functionality.

### Recurring Tasks and Reminders

Evaluate recurring CalDAV task support before expanding ingestion to recurring reminder collections.

Account for `RECURRENCE-ID`, recurring definitions, individual instances, completed instances, and
skipped occurrences.

Verify that one recurrence instance cannot incorrectly modify or replace another.

### Calendar-Aware Planning

Evaluate relevant calendar integration as part of improved workload planning.

Normalize approved calendar information and estimate scheduled load and discretionary capacity.

Calendar load should influence discretionary work without hiding mandatory deadline information.

Treat calendar descriptions as untrusted content.

### Controlled Authoritative Writes

Introduce authoritative write capabilities incrementally where practical value warrants them.

Initial task creation should favor:

- Deterministic policy enforcement outside the model.
- Narrowly scoped connectors.
- Explicit human approval.
- Allowed destination restrictions.
- Required-field validation.
- Duplicate detection.
- Per-request and rate limits.
- Source provenance and audit records.
- Safe retry and recovery behavior.

Arbitrary modification, completion, deletion, or bulk operations should not become available merely
because task creation has been implemented.

Broader permissions require separate consideration and authorization.

### Correspondence Automation

Explore deterministic email sorting and organization where these capabilities complement existing
mail applications.

Evaluate drafting assistance and narrowly scoped delegated correspondence under appropriate security
and disclosure policies.

Autonomous email sending remains a deferred opportunity rather than a core product requirement.

## Advanced Intelligence and Application Evolution

Explore advanced capabilities after sufficient foundational reliability and usefulness have been
established.

Relevant areas include:

- Living knowledge and reflective background processing.
- Assistant-initiated conversations and periodic feedback.
- Intelligent conversation and document organization.
- Human resource budgets and sustainable workload planning.
- Personal reflection and continuous process improvement.
- Self-initiated research and reviewable improvement proposals.
- Earned autonomy and bounded delegated work.
- Resource-aware model routing and inference orchestration.
- Unified productivity interfaces.
- Additional personal information integrations.
- Mobile accessibility, notifications, and voice interfaces.

Treat these as opportunities rather than mandatory development stages.

Where appropriate, develop small experiments or limited implementations before committing to more
substantial capabilities.

A fully integrated application suite is a possible long-term outcome, not a required destination.

## Cross-Cutting Engineering Priorities

The following considerations should accompany relevant development work rather than being deferred
until all product functionality exists.

### Automated Testing and Verification

Introduce automated tests from the beginning of application implementation.

Favor test-first development where behavior is deterministic, consequential, and sufficiently
understood.

Relevant areas include:

- Permission enforcement.
- Context isolation.
- Planner policy.
- Sender admission.
- Data synchronization and duplicate prevention.
- Persistence and recovery.
- Failure handling.
- Integration contracts.

Use representative negative and adversarial tests for security-sensitive functionality.

Distinguish deterministic software verification from empirical model evaluation.

Keep testing infrastructure proportionate to the complexity and consequences of the work.

### Task-Specific Model Evaluation

Begin representative model evaluation during relevant technology selection and technical validation
activities.

Compare candidate models using tasks relevant to their intended Kestrel responsibilities.

Consider correctness, structured-output reliability, factual grounding, security-relevant behavior,
latency, throughput, memory consumption, and practical human usefulness.

Record sufficient experimental context to support meaningful comparisons.

Start with small, reproducible evaluations and expand them as demonstrated needs warrant.

Do not require a comprehensive benchmarking platform before introducing useful inference
functionality.

### Security and Information Integrity

Establish appropriate trust and authority boundaries before introducing sensitive integrations or
consequential operations.

Evaluate:

- Least-privilege service and connector permissions.
- Context isolation and information-flow restrictions.
- Adversarial external content.
- Persistent memory and knowledge contamination.
- Unauthorized disclosure.
- Authorization, revocation, and recovery.
- Appropriate provenance and auditability.

Model robustness should supplement rather than substitute for software-enforced security.

Security testing should evolve alongside the capabilities being introduced.

### Reliability, Observability, and Recovery

Introduce operational safeguards as appropriate to the consequences of failure.

Potential work includes:

- Structured records of consequential proposals, approvals, and executed operations.
- Useful diagnostics and source provenance.
- Connector failure handling.
- Service health checks.
- Appropriate sensitive-log retention policies.
- Useful failure notifications without excessive noise.
- Reproducible deployment.
- Documented backup and recovery.
- Representative restoration tests.
- Graceful degradation when inference or external integrations are unavailable.

Avoid treating important irreplaceable information as disposable development state.

### Resource Management

Evaluate practical inference and application performance using intended deployment hardware.

Investigate resource-aware processing when actual limitations justify it.

Prioritize important operational and interactive workloads over discretionary background work.

Avoid unnecessary model orchestration complexity and premature performance commitments.

### Development Process Improvement

Continue evaluating AI-assisted development workflows through practical use.

Relevant considerations include:

- Human understanding and review quality.
- Context consumption.
- Verification effectiveness.
- Maintainability.
- Idea and decision preservation.
- Appropriate development autonomy.

Introduce additional development procedures only where demonstrated benefits justify their
complexity.

## Roadmap Principles

- Deliver useful functionality before pursuing elaborate future capabilities.
- Preserve existing useful behavior until alternatives demonstrate sufficient value.
- Keep authoritative systems and derived information distinguishable.
- Separate information access from operational authority.
- Use deterministic software for deterministic requirements.
- Use models for judgment, not as security boundaries.
- Preserve provenance, recoverability, and meaningful human control.
- Prefer mature infrastructure and reasonable implementation simplicity.
- Evaluate capabilities according to practical usefulness and verification evidence.
- Treat human time, attention, and review effort as limited resources.
- Reconsider plans when new information supports better alternatives.

Kestrel should grow through reliable, bounded capabilities rather than through progressively
granting unrestricted access to a single assistant.

Its development should remain ambitious in direction, pragmatic in execution, and adaptable as
experience improves our understanding of the problem.
