# Kestrel — Ideas and Development Backlog

## Purpose

Preserve ideas, opportunities, potential improvements, research questions, and future development
considerations without unnecessarily expanding the active milestone.

This document is not a commitment to implement every recorded item.

The [product vision](vision.md) describes the project's long-term direction and guiding principles.

The [product requirements](requirements.md) define applicable requirements, constraints, and
preferences.

Approved development priorities belong in the [roadmap](roadmap.md). Active work belongs in the
relevant milestone specification and [development status](status.md).

The backlog should preserve sufficient context to reconsider useful ideas without requiring
reconstruction of previous development conversations.

## Backlog Management

- Capture meaningful ideas with sufficient context to explain their purpose and potential value.
- Preserve relevant implementation considerations and unresolved questions.
- Distinguish proposed ideas from accepted decisions.
- Avoid unnecessarily duplicating authoritative information maintained elsewhere.
- Review relevant entries during milestone planning and project reviews.
- Consolidate duplicate or overlapping ideas when appropriate.
- Preserve the rationale for consequential decisions to defer or reject.
- Remove or reconcile entries whose objectives have been completed or superseded.
- Do not implement backlog items without appropriate prioritization and authorization.
- Do not include private credentials, personal information, or sensitive deployment details in this
  public repository.

Capture important ideas at meaningful checkpoints rather than relying exclusively on conversational
memory or session closure.

Idea preservation should not unnecessarily interrupt productive development.

## Status Conventions

- Captured: Recorded but not formally evaluated.
- Under consideration: Being investigated.
- Deferred: Worth retaining but not currently prioritized.
- Planned: Approved for a future milestone.

Active and completed work should be tracked in the appropriate milestone or implementation records.

Backlog status does not establish operational authority or weaken applicable requirements.

## Development Methodology

### Project cleanup and reconciliation

Status: Captured

Develop a review-project workflow to reconcile repository state, documentation, milestones,
technical debt, stale artifacts, backlog entries, and outstanding decisions.

Support different review depths and non-destructive operation.

Identify opportunities to simplify project structure and reduce unnecessary maintenance effort.

### Workflow evaluation and optimization

Status: Captured

Develop procedures for evaluating workflow effectiveness, context consumption, correctness,
unnecessary complexity, human effort, and verification quality.

Use representative scenarios to assess workflow behavior across different LLMs.

Evaluate whether workflows provide sufficient benefits to justify their complexity and context
consumption.

Consider consolidating or retiring procedures that no longer provide meaningful value.

### Development context efficiency

Status: Captured

Investigate methods for reducing unnecessary context consumption during AI-assisted development.

Potential approaches include:

- Progressive disclosure of repository documentation.
- Selective retrieval of relevant project knowledge.
- Structured working summaries and decision records.
- Concise routine responses with detailed artifacts when needed.
- Incremental preservation of decisions and ideas.
- More effective session handoffs.
- Targeted verification rather than repeatedly auditing unchanged material.

Long development conversations should not inherently require increasingly long responses.

Preserve sufficient context for correctness without repeatedly reconstructing or restating the
entire development history.

Evaluate improvements using representative development tasks rather than context reduction alone.

### Automated testing and test-driven development

Status: Captured

Establish automated testing as a foundational engineering practice.

Evaluate selective use of test-driven development, particularly for deterministic functionality,
security boundaries, permission enforcement, task-planning policies, and data synchronization.

Potential testing approaches include:

- Unit and integration testing.
- Regression testing.
- Property-based testing.
- Contract testing.
- Representative end-to-end workflows.
- Negative and adversarial testing.
- Persistence, migration, and recovery testing.
- Model-behavior evaluations.

Prefer tests that express meaningful approved behavior rather than merely reproducing assumptions
made by the implementation.

Consider writing important behavioral and security tests before implementation where practical.

Distinguish deterministic software verification from statistical and qualitative evaluation of
probabilistic model behavior.

Avoid requiring elaborate test infrastructure for disposable exploratory prototypes.

Evaluate a risk-adjusted, evidence-based development approach inspired by the
[dim software factory article](https://www.technologyreview.com/2026/12/11/1152208/why-dim-software-factories-are-the-way-forward/)
(published 2026-12-11 as Sonar-sponsored content). The aim is to concentrate human attention on
requirements, architecture, consequential risks, and acceptance decisions instead of exhaustive
line-by-line inspection of generated implementations.

Before substantial implementation, define behavior, scope, and acceptance criteria with the owner.
Translate important deterministic behaviors and security invariants into executable positive and
negative tests where practical. Establish explicit stop conditions: repair routine in-scope check
failures and rerun checks; stop dependent work and escalate unresolved failures, unexpected contract
changes, scope or permission violations, and changes to approved behavior or acceptable risk.

Scale the depth of verification and human review to the consequences of failure. Documentation
corrections and disposable experiments need lighter checks than authentication, permissions,
migration, external data transmission, or destructive operations. High-impact work may require
independent validation, isolation, and recovery exercises.

Passing checks are evidence of tested behavior, not proof of correctness. Review test adequacy and
unverified assumptions; use model-based review for judgment-oriented questions when useful, but do
not treat agreement between models as independent proof. Preserve the owner's understanding and
explicit authority over consequential decisions.

Experiment during M0.5 technical validation; evaluate the results at M0.6 before incorporating
proven practices into the planned implementation, verification, and review workflows. Do not
reopen M0.1, expand M0.3, or require a complete verification platform before useful implementation.

### Requirements and verification traceability

Status: Captured

Evaluate lightweight methods for associating requirements, milestone acceptance criteria,
implementation work, and verification evidence.

Use stable requirement identifiers where they provide practical value.

Avoid introducing dedicated requirements-management infrastructure unless demonstrated needs justify
its maintenance.

Extend the existing human-review briefing when appropriate to report the tested revision, checks
actually executed, outcomes and failure/repair history, scope and protected-check changes, evidence
locations or reproducible commands, and unverified behavior or residual risks. Distinguish skipped,
unavailable, failed, and passed checks. Keep evidence proportionate to the change and avoid
including personal data, credentials, or sensitive diagnostic output in public artifacts.

Evaluate success by verified useful changes, fewer regressions and repeated repairs, reliable
security boundaries, and reduced human review effort while retaining meaningful human understanding,
not by generated code volume.

### Reusable AI-assisted development methodology

Status: Deferred

Evaluate whether Kestrel's development methodology could eventually be adapted for other software
and research projects.

Avoid premature generalization before it has demonstrated practical value within Kestrel.

## Conversational Assistant and User Experience

### Conversation organization

Status: Captured

Support projects, conversation search, configurable archiving, conversation branching, and explicit
retention policies.

Keep archiving, deletion, retrieval, and persistent memory policies conceptually separate.

Evaluate project-level instructions, resources, knowledge, objectives, and related productivity
information.

Support conversations that do not belong to a specific project.

### Conversation import and migration

Status: Captured

Explore importing existing conversations from external AI assistants, initially prioritizing ChatGPT
data exports.

The objective is to preserve accumulated conversational knowledge and enable continuity when
transitioning to Kestrel.

Potential capabilities include:

- Local import of exported conversation archives.
- Preservation of message roles, timestamps, source identifiers, and conversation structure.
- Preservation of branches, attachments, and project associations where available.
- Browsing and continuing imported conversations.
- Assignment of imported conversations to Kestrel projects and context scopes.
- Duplicate detection and safe repeated imports.
- Retrieval over explicitly approved historical conversations.
- Selective extraction of candidate knowledge, decisions, preferences, and memories.

Investigate actual export formats and limitations before committing to an import implementation.

Prefer one-way migration over continuous synchronization with external AI services.

Treat imported content as potentially sensitive and process it locally.

Imported conversations must not automatically become globally accessible knowledge, authoritative
instructions, or persistent assistant memory.

Consider import compatibility when designing conversation persistence and organization, without
making comprehensive migration support a prerequisite for the initial conversational assistant.

### Intelligent conversation organization

Status: Captured

Explore using local inference to help organize accumulated conversations.

Potential capabilities include:

- Suggesting titles, tags, and project assignments.
- Identifying related conversations.
- Recognizing substantial changes in discussion topics.
- Suggesting conversation branching or consolidation.
- Identifying inactive projects and conversations for archiving.
- Suggesting new projects based on recurring subjects.

Organizational changes must not silently alter information-access permissions.

Introduce automatic organization conservatively, favoring reversible operations and meaningful user
feedback.

### Structured conversations and progressive disclosure

Status: Captured

Investigate interaction designs that make extensive conversations easier to navigate and understand.

Potential approaches include:

- Concise summaries with expandable supporting detail.
- Collapsible explanations, research findings, and implementation artifacts.
- Structured human-review briefings.
- Persistent lists of accepted decisions and open questions.
- Topic navigation and conversation outlines.
- Separate representations of discussion, artifacts, and supporting evidence.
- Explicit tracking of deferred ideas and proposed actions.

Evaluate how response detail can adapt to task complexity, user preferences, and available
attention.

Preserve access to original conversation content.

Distinguish presentation improvements from underlying context-management improvements.

### Long-conversation context management

Status: Captured

Investigate effective methods for maintaining conversational continuity within finite model context
windows.

Potential approaches include:

- Selective retrieval of relevant previous messages.
- Hierarchical summaries.
- Structured working memory.
- Explicit decision and requirement extraction.
- Topic-aware context selection.
- Context budgeting.
- Retrieval of original evidence when summaries are insufficient.
- Conversation branching and task decomposition.

Preserve important details, uncertainty, provenance, and context restrictions.

Evaluate the effectiveness of context-management strategies using representative long-running
conversations.

Do not assume that larger context windows are always preferable to more selective context
construction.

### Interactive response components

Status: Captured

Explore structured interactive components that improve conversational assistance.

Potential applications include:

- Approval requests.
- Interactive forms and configuration choices.
- Task prioritization and planning interfaces.
- Data visualization.
- Comparison and decision-support tools.
- Checklists and progress tracking.
- Document and code review interfaces.

Evaluate usability, accessibility, maintainability, and security.

Model-generated interface descriptions must not receive unrestricted execution authority.

### Multiple interaction modes

Status: Captured

Explore complementary interaction modes rather than requiring all activities to occur through chat.

Potential modes include conversational assistance, daily dashboards, dedicated workspaces,
contextual assistant panels, and review queues.

Favor a cohesive web-based experience with convenient movement between activities.

Avoid unnecessary duplication of mature external application functionality.

## Conversation and Knowledge Management

### Document and image attachments

Status: Captured

Support convenient uploads, drag-and-drop, clipboard images, document previews, and
conversation-scoped attachments.

Evaluate supported document formats, extraction methods, storage requirements, and processing
limitations.

Preserve original source identity and applicable context restrictions.

### Scanned document processing and collaborative editing

Status: Captured

Support conversational interaction with paper documents captured using mobile document scanning
applications, such as the Nextcloud Android app, and manually supplied to Kestrel.

Potential capabilities include:

- Processing scanned PDF documents and images.
- Extracting printed and handwritten text.
- Interpreting document layouts, tables, and other visual elements.
- Answering questions grounded in supplied documents.
- Reconstructing scanned documents into editable representations.
- Collaboratively modifying and transforming reconstructed documents.
- Comparing document versions.
- Exporting generated documents in editable formats.
- Convenient selection of source documents from Nextcloud.

Evaluate conventional document parsing, optical character recognition, multimodal language models,
and hybrid processing approaches using local inference infrastructure.

Distinguish faithful transcription from interpretation and intentional revision. Identify uncertain
or illegible source content rather than silently fabricating information.

Preserve original documents, source provenance, and applicable context and retention boundaries.

Initial implementations need not depend on automated ingestion, comprehensive document indexing, or
persistent knowledge extraction.

Reconsider this capability after foundational conversational and attachment functionality has
demonstrated sufficient maturity.

### Document lifecycle and retention

Status: Captured

Develop appropriate mechanisms for controlling the lifecycle of supplied documents.

Distinguish:

- Retention of original information.
- Permission to process or extract knowledge.
- Permission to create retrieval representations.
- Eligibility for ongoing reflective processing.
- Contextual access to original and derived information.

Potential retention scopes include temporary use, conversation retention, project resources, and
persistent personal document collections.

Use sensible defaults, project policies, and occasional clarification to minimize repetitive
classification effort.

Explore assistant-initiated conversations concerning documents that may have value beyond their
original use.

Determine how deletion, access changes, and retention expiration affect derived summaries,
embeddings, memories, knowledge artifacts, and backups.

### Personal knowledge retrieval

Status: Captured

Index approved personal information sources using local document processing, semantic retrieval,
keyword search, metadata, and source citations.

Potential sources include Nextcloud files, notes, conversations, email, tasks, calendar information,
and project materials.

Evaluate retrieval quality, source provenance, context isolation, indexing efficiency, and
appropriate freshness handling.

Preserve the distinction between authoritative source material and rebuildable retrieval
representations.

### Curated personal knowledge base

Status: Captured

Develop human-readable, personally browsable knowledge resources.

Potential approaches include structured documents, personal wiki-like organization, linked notes,
and other portable representations.

Support human-authored knowledge alongside AI-assisted synthesis and organization.

Distinguish established knowledge from candidate knowledge, external assertions, and inferred
information.

Preserve links to original evidence and provide appropriate correction mechanisms.

Avoid making important knowledge accessible exclusively through embeddings or model inference.

### Living knowledge

Status: Captured

Explore ongoing maintenance and development of accumulated personal knowledge.

Potential activities include:

- Identifying related information.
- Consolidating fragmented knowledge.
- Detecting contradictions.
- Recognizing outdated or superseded material.
- Suggesting corrections and additions.
- Identifying unresolved questions.
- Updating appropriate summaries.
- Connecting knowledge across authorized contexts.

Evaluate the appropriate balance between automated maintenance and human curation.

Prevent generated interpretations from gaining unwarranted authority through repeated retrieval or
summarization.

Maintain provenance sufficient to investigate and correct contaminated derived knowledge.

### Document organization

Status: Captured

Identify opportunities to improve document organization and propose filesystem changes for explicit
human approval.

Potential capabilities include classification, naming recommendations, related-document discovery,
duplicate identification, and suggested organizational structures.

Preserve source identity, references, and recoverability when considering authorized filesystem
operations.

Introduce automated changes only after suitable validation and authorization.

### AI-integrated note-taking

Status: Captured

Explore deeper integration between personal note-taking and AI-assisted knowledge management.

Initially evaluate existing note sources, including Joplin.

Potential capabilities include:

- Note interpretation and clarification.
- Extraction of decisions, obligations, and action items.
- Identification of relevant existing knowledge.
- Generation of proposed tasks and calendar entries.
- Knowledge consolidation.
- Collaborative note refinement.

Evaluate a native web-based note-taking interface as a potential future replacement for Joplin.

Preserve original notes and distinguish generated interpretations from human-authored content.

Native note-taking should remain useful when inference is unavailable.

### Information-to-action processing

Status: Captured

Explore reusable capabilities for transforming unstructured information into meaningful knowledge,
decisions, and operational proposals.

Potential inputs include notes, email, conversations, documents, and meeting records.

Relevant activities include capture, interpretation, clarification, organization, action proposal,
authorized execution, and outcome reconciliation.

Evaluate shared extraction and proposal mechanisms where common behavior justifies reuse.

Preserve source provenance and avoid silently treating inferred obligations as confirmed
commitments.

### Persistent assistant memory

Status: Captured

Develop explicit, inspectable, and controllable mechanisms for retaining useful information across
conversations.

Evaluate complementary memory mechanisms:

- Explicit user-directed memory.
- Observational memory.
- Reflective memory.
- Operational memory informed by feedback and outcomes.

Distinguish instructions, confirmed preferences, observations, hypotheses, and inferred information.

Explore interaction between personal memory and curated knowledge without assuming that they require
identical storage, authority, or retention mechanisms.

Provide meaningful correction and removal capabilities.

Avoid treating observed behavior as conclusive evidence of motivation or preference.

### Context organization and isolation

Status: Captured

Investigate appropriate information inheritance and retrieval behavior across global, project,
conversation, and isolated contexts.

Evaluate explicit sharing, context-specific instructions, project resources, and temporary context
restrictions.

Prevent unauthorized information transfer through retrieval, summaries, memories, organization,
background processing, or external information exchange.

Keep organization and access permissions conceptually separate.

## Productivity and Automation

### Planner policy review and evolution

Status: Captured

Reconsider the existing deterministic planner policy in light of the expanded product vision.

Early owner feedback: although the deterministic projection worked as a proof of concept, its
separate task list did not become part of the regular workflow and was largely ignored. Treat
continued engagement and reduced cognitive/administrative burden as usability outcomes, not merely
successful task ranking. Integrate planning into a workspace the user already has meaningful reason
to visit. Consider a reversible pause of the prototype before replacement if continued operation
provides little value; retain its implementation and policy as a regression-test baseline. This is
not approval to stop services or remove data.

Preserve the existing [planner policy](planner-policy.md) as the documented baseline until
intentional changes have been evaluated and approved.

Potential improvements include:

- Estimated effort and required lead time.
- Calendar-aware workload planning.
- Task dependencies and blocked work.
- Sustainable daily capacity.
- Qualitative task tolerance.
- Project-level priorities.
- Repeated deferral and neglected obligations.
- Task decomposition.
- User feedback on planning recommendations.
- Integration of obligations discovered from other information sources.

Distinguish policy improvements from migration-related changes.

Use representative regression tests to identify unintended changes to useful existing behavior.

Preserve deterministic enforcement of hard requirements such as deadlines, future start dates, and
authoritative task identity unless those policies are explicitly revised.

### Kestrel task management interface

Status: Captured

Provide a personalized interface for Nextcloud Tasks, daily planning, quick capture, deadlines, and
task organization.

Evaluate retirement of the Google Tasks projection after its replacement demonstrates sufficient
usability.

Explore contextual assistance, task decomposition, related information retrieval, and review of
outstanding work.

Preserve appropriate authoritative-source and permission boundaries.

### Human resource budgets

Status: Captured

Explore productivity assistance that accounts for human resources beyond available time.

Relevant considerations include:

- Attention and concentration.
- Cognitive effort.
- Emotional effort.
- Tolerance for particular activities.
- Recovery requirements.
- Competing obligations.
- Administrative overhead.

Evaluate qualitative approaches rather than assuming that human capacity can be reliably expressed
through precise numerical estimates.

Use collaborative feedback to refine planning assumptions.

Do not silently convert inferred limitations into restrictions on user activity.

### Task execution assistance and process improvement

Status: Captured

Explore capabilities that help the user accomplish work rather than merely select or schedule it.

Potential applications include collaborative writing, research, technical problem-solving,
administrative work, task decomposition, and structured learning.

Identify approaches that improve work quality, reduce unnecessary effort, and make demanding
activities more manageable.

Explore retaining reusable workflows and lessons learned from successful collaboration.

Evaluate effectiveness through human outcomes and feedback rather than task-completion counts alone.

### Outstanding-work reduction

Status: Captured

Explore methods for reducing neglected or unnecessarily accumulated obligations.

Potential capabilities include identifying repeatedly deferred tasks, forgotten commitments,
unanswered correspondence, inactive projects, and outdated priorities.

Help the user determine whether work should be completed, decomposed, delegated, deferred,
reprioritized, or removed.

Avoid replacing an overwhelming task backlog with an equally overwhelming recommendation backlog.

### Daily productivity dashboard

Status: Captured

Provide an initial daily orientation experience combining relevant tasks, calendar commitments,
email requiring attention, proposed actions, and significant observations.

Evaluate information prioritization, appropriate detail levels, and convenient transition into other
workspaces.

Keep important deadline information visible while minimizing unnecessary clutter.

The dashboard should remain useful when model inference is unavailable.

### Code-first automation

Status: Captured

Evaluate replacing or supplementing Activepieces with reproducible, version-controlled Python
services and scheduling mechanisms.

Preserve existing planner behavior during migration unless intentional changes are approved.

Evaluate scheduling, retries, observability, failure recovery, and maintainability.

### Controlled actions and personal agents

Status: Captured

Enable assistants to propose and perform narrowly scoped operations through deterministic policies,
explicit authorization, and audit records.

Explore bounded multi-step delegation and appropriate distinctions between recommendations,
proposals, approvals, and executed actions.

Evaluate recovery and revocation behavior before expanding operational privileges.

### Earned autonomy and periodic evaluation

Status: Captured

Explore progressive authorization based on demonstrated capability performance.

Potential stages include observation, recommendation, supervised execution, standing authorization,
periodic evaluation, and authorization adjustment.

Evaluate:

- Reliability and correctness.
- Practical usefulness.
- Review and correction effort.
- Security and information boundaries.
- Alignment with user preferences.
- Recoverability.

Standing permissions should be scoped, inspectable, and revocable.

Demonstrated competence may inform human authorization decisions but must not independently grant
additional authority.

## Email and Correspondence

### Sender admission and classification

Status: Captured

Evaluate explicit sender admission policies as an additional boundary for automated LLM processing
of email.

Distinguish approved, unknown, excluded, and blocked senders.

Exclude unknown and otherwise ineligible messages from automated inference until appropriately
authorized.

Explore periodic review of unknown senders using deterministically extracted metadata.

Investigate sender identity, available authentication results, headers, signatures, forwarding
behavior, and compromised-account risks.

Sender approval establishes eligibility for processing, not trustworthiness or instruction
authority.

Evaluate the risk of overlooking legitimate obligations from newly encountered senders.

### Intelligent email triage

Status: Captured

Identify important correspondence, messages requiring attention, forgotten follow-ups, and potential
obligations.

Evaluate structured extraction, prioritization, duplicate detection, and preservation of message
provenance.

Distinguish explicit requests from inferred obligations.

Support reviewable recommendations and task proposals without requiring email-sending authority.

### Email sorting and conventional automation

Status: Captured

Explore deterministic email sorting, tagging, classification, and related organizational
capabilities.

Evaluate whether Kestrel can complement existing mail clients and web-based email interfaces without
implementing a complete replacement mail client.

Distinguish explicitly configured sorting policies from model-inferred recommendations.

Preserve recoverability and avoid unnecessary access to unrelated correspondence.

### Delegated correspondence

Status: Deferred

Explore narrowly scoped delegated email responses for explicitly authorized recipients, subjects,
and low-risk activities.

Evaluate authorization boundaries, message disclosure, identity representation, accountability,
audit records, and opportunities for human review.

Distinguish human-authored, AI-assisted, delegated, and fully automated correspondence.

Consider when messages should disclose that an assistant is acting on the user's behalf.

Permission to process incoming correspondence does not establish permission to send messages or
disclose unrelated information.

Autonomous correspondence is not required for core email functionality.

## Proactive Assistance and Continuous Learning

### Proactive assistance

Status: Captured

Explore scheduled summaries, reminders, personal planning recommendations, background research, and
other bounded proactive capabilities.

Support appropriate immediate notifications, daily briefings, review queues, and passive discovery.

Evaluate relevance, urgency, confidence, novelty, interruption cost, and the user's circumstances.

Learn from feedback concerning the usefulness and timing of recommendations.

### Assistant-initiated conversations

Status: Captured

Explore allowing Kestrel to initiate useful conversations rather than relying exclusively on
notifications or explicit user requests.

Potential purposes include:

- Clarifying ambiguous information.
- Discussing identified patterns.
- Requesting feedback on recommendations.
- Reviewing document retention and knowledge-processing preferences.
- Proposing workflow improvements.
- Presenting reflective findings.
- Reconsidering outdated assumptions and priorities.

Account for human attention as a limited resource.

Support deferral, dismissal, batching, and appropriate prioritization of discussion opportunities.

### Reflective background processing

Status: Captured

Explore background reflective processing, informally referred to as dreaming.

Potential activities include knowledge consolidation, memory refinement, contradiction detection,
obligation discovery, relationship discovery, organization, personal reflection, and question
generation.

Evaluate appropriate processing schedules, resource budgets, context selection, and usefulness.

Preserve the distinction between evidence, hypotheses, and confirmed information.

Prevent recursive reinforcement of inaccurate or malicious derived information.

Background processing must respect applicable information and authority boundaries.

### Personal reflection and development

Status: Captured

Explore collaborative support for personal reflection, goal development, sustainable work practices,
and meaningful self-improvement.

Potential activities include identifying recurring obstacles, reconsidering goals, discussing
observed patterns, and developing more effective approaches to demanding activities.

Treat observations as opportunities for collaborative inquiry rather than authoritative judgments
about the user.

Preserve human agency and avoid paternalistic behavior.

### Collaborative feedback and adaptation

Status: Captured

Develop mechanisms through which the user and assistant can provide meaningful feedback to one
another.

Explore adapting assistant behavior, communication style, planning recommendations, and memory based
on explicit corrections and demonstrated usefulness.

Distinguish preferences from binding instructions and observations from confirmed conclusions.

Evaluate periodic review conversations concerning collaboration effectiveness.

The assistant should be capable of constructive disagreement without independently imposing its
judgment.

### Self-initiated research and improvement proposals

Status: Captured

Explore allowing Kestrel to independently identify and investigate useful improvement opportunities
within authorized scope and available resources.

Potential subjects include:

- New local inference models.
- Memory-efficient inference techniques.
- Improved retrieval and knowledge-processing methods.
- Relevant security research.
- Emerging or improved FOSS technologies.
- Opportunities to simplify existing architecture.
- Inefficient operational and development workflows.

Produce reviewable findings, supporting evidence, trade-offs, and implementation proposals.

Do not independently modify software, infrastructure, or security policies.

Prioritize useful research over merely occupying available computational resources.

Support interruption or postponement when higher-priority work requires resources.

## Inference and Model Evaluation

### Task-specific model evaluation

Status: Captured

Develop reproducible methods for comparing open-weight models on representative Kestrel tasks.

Potential evaluation categories include:

- Classification.
- Obligation and metadata extraction.
- Structured output generation.
- Task planning.
- Retrieval-grounded question answering.
- Knowledge synthesis.
- Coding and technical problem-solving.
- Collaborative writing.
- Reflective reasoning.
- Adversarial robustness.

Evaluate task-appropriate measures such as precision, recall, factual accuracy, schema compliance,
constraint adherence, completeness, human usefulness, latency, throughput, and memory consumption.

Preserve representative evaluation inputs, expected outcomes, scoring methods, and model results
under appropriate version control.

Use synthetic, public, or appropriately sanitized evaluation data where practical.

Record model identity, revision, quantization, inference runtime, prompt configuration, generation
settings, context size, hardware, and relevant evaluation conditions.

Account for nondeterministic model behavior using repeated trials where appropriate.

Consider human review and carefully validated model-based evaluation for subjective tasks.

Avoid relying exclusively on general published benchmarks or a single aggregate score.

Begin with small representative evaluations rather than prematurely developing a comprehensive
benchmarking platform.

### Resource-aware inference strategies

Status: Captured

Investigate methods for achieving useful model performance within available computational and memory
resources.

Potential approaches include:

- Quantization and memory-efficient inference.
- Task-specific model selection.
- Conventional software for deterministic operations.
- Specialized lightweight models.
- Retrieval-based context construction.
- Hierarchical summarization.
- Task decomposition.
- Sequential rather than concurrent model execution.
- Dynamic model loading and unloading.
- Appropriate context budgeting.
- Background workload scheduling.

Evaluate effectiveness experimentally.

Account for model weights, context caches, runtime overhead, concurrency, and competing system
workloads.

Avoid assuming that the largest available model or most complicated orchestration strategy always
provides the best practical outcome.

### Model routing and replaceable inference

Status: Captured

Explore selecting appropriate models and inference strategies according to task requirements,
evaluation results, available resources, and security boundaries.

Preserve meaningful independence between accumulated application knowledge and individual inference
models.

Evaluate the costs and benefits of routing between multiple models rather than relying on one
general-purpose model.

Avoid introducing orchestration complexity before representative evaluations demonstrate value.

### External inference

Status: Deferred

Reconsider external model inference if local resource or capability limitations create substantial
practical difficulties.

Potential uses may include unusually demanding tasks or workloads requiring capabilities not
available from practical local models.

Require a separately established disclosure and authorization policy before introducing external
inference.

Evaluate explicit authorization, minimum necessary information transfer, context isolation, and
inspection of actual disclosed content.

Do not treat automated redaction as a complete privacy guarantee.

Prevent implicit cloud fallback and implicit access to private local knowledge.

External inference is not required for initial development.

## Security, Privacy, and Information Integrity

### Source risk classification

Status: Captured

Develop appropriate representations of information origin, sensitivity, adversarial exposure,
integrity, and instruction authority.

Evaluate classification of email, webpages, documents, notes, generated knowledge, and explicit user
instructions.

Distinguish permission to process information from permission to trust or obey it.

Account for copied external content and compromised trusted sources.

Source classification should supplement rather than replace enforceable security boundaries.

### Restricted processing and capability partitioning

Status: Captured

Evaluate separating high-risk content processing from unrelated personal information and privileged
operations.

Potential approaches include restricted processing environments, narrowly scoped credentials,
limited tool exposure, structured proposals, and deterministic information-flow policies.

Investigate practical isolation boundaries appropriate to the deployment architecture.

Limit both authoritative writes and unauthorized disclosure.

Avoid granting every model-processing activity access to the same information, tools, credentials,
or execution capabilities.

### Persistent information poisoning

Status: Captured

Investigate attacks and failures that contaminate persistent knowledge, memory, recommendations, or
reflective processing.

Consider indirect prompt injection, malicious source material, misleading claims, and recursive
reinforcement of incorrect AI-generated information.

Evaluate:

- Information lineage and source provenance.
- Candidate versus confirmed knowledge.
- Restricted promotion into authoritative representations.
- Correction and removal of contaminated information.
- Isolation of untrusted processing.
- Appropriate human validation.

Do not rely exclusively on prompt instructions or additional model-based filtering for protection.

### Security and adversarial testing

Status: Captured

Develop representative automated tests for security-sensitive behavior.

Potential scenarios include:

- Unauthorized cross-context retrieval.
- Malicious instructions in approved email and documents.
- Sender admission bypass attempts.
- Unauthorized disclosure through external research or connectors.
- Persistent memory and knowledge contamination.
- Permission escalation.
- Revoked or expired authorization.
- Duplicate or replayed consequential operations.
- Ambiguous identities and destinations.
- Failure and recovery behavior.

Use synthetic test data and controlled environments.

Test both permitted behavior and behavior that must remain prohibited.

Distinguish empirical model robustness from software-enforced security guarantees.

### Privacy-aware external research

Status: Captured

Explore configurable external information retrieval policies.

Potential policies may distinguish ordinary research, restricted disclosure, approval-required
queries, and offline operation.

Evaluate project-level and conversation-level controls.

Prevent unauthorized inclusion of private personal information in external search queries, requests,
or retrieved-content processing.

Project instructions should supplement enforceable information boundaries.

### Explainability and historical reconstruction

Status: Captured

Explore inspection of information sources, retrieval decisions, tool use, permissions, approvals,
executed actions, and relevant operational outcomes.

Support concise explanations during ordinary interaction with additional diagnostic detail available
when useful.

Evaluate reconstruction of consequential historical decisions after models, knowledge, policies, or
configurations have changed.

Balance diagnostic value against sensitive-data retention and disclosure risks.

### Information portability and deletion

Status: Captured

Evaluate export, migration, correction, and selective removal of retained application information.

Consider conversations, projects, attachments, notes, memories, curated knowledge, and relevant
configuration.

Investigate how access restrictions and deletion propagate to derived representations and backups.

Preserve human readability and interoperability where practical.

Avoid replacing external vendor lock-in with unnecessary dependence on Kestrel itself.

## Integration and Application Evolution

### Progressive application integration

Status: Captured

Initially emphasize integration with useful existing services.

Evaluate progressive evolution toward a unified workspace where native interfaces provide
substantial practical benefits.

Consider selectively replacing external applications where deeper integration, usability, or
ownership justifies the implementation and maintenance effort.

A fully integrated application suite is an exploratory possibility rather than a required
development destination.

### Web-first productivity workspace

Status: Captured

Explore a cohesive web-based interface for personal productivity and knowledge activities.

Evaluate integration with existing Nextcloud capabilities, including files, tasks, calendars, email,
and documents.

Consider complementary functionality where existing web-based applications lack useful features.

Avoid unnecessarily replacing mature infrastructure or reproducing complete application
functionality.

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

Preserve conventional functionality when the inference host is unavailable.

Evaluate trust boundaries, service dependencies, network permissions, and recovery requirements.

### Background workload management

Status: Captured

Explore scheduling and prioritizing discretionary processing according to available resources and
higher-priority work.

Potential considerations include interactive inference, scheduled automation, document indexing,
reflective processing, research, and model evaluations.

Support appropriate cancellation, interruption, postponement, and resource limits.

Avoid allowing discretionary background activities to interfere unnecessarily with interactive work
or important operational responsibilities.

### Reproducible deployment

Status: Captured

Develop version-controlled deployment and infrastructure configuration with appropriate automation
and verification.

Separate reusable public product documentation and templates from authorized private installation
records. Consider optional deployment-context routing in session initialization and handoff after
practical use demonstrates a need. Avoid maintaining duplicate application repositories or
publishing private deployment details. Keep credentials outside both public and private Git
repositories. Future opportunities include cloud-init/Ansible provisioning, configuration
consistency checks, operational runbooks, and disaster-recovery exercises; none are prerequisites
for initial application development.

### Staging and controlled release promotion

Status: Captured

Establish isolated release validation, automated checks, versioned build artifacts, and
human-approved production deployment.

### Automated snapshots

Status: Captured

Evaluate safely automating pre-deployment and scheduled snapshots with appropriate retention and
restricted permissions.

Distinguish snapshots from independent backups and validate actual recovery behavior.

### Off-site backups

Status: Captured

Evaluate an independently hosted Proxmox Backup Server or equivalent solution for encrypted off-site
backups and disaster recovery.

### Infrastructure monitoring

Status: Captured

Explore appropriate service monitoring, backup verification, resource usage metrics, and private
operational notifications.

Evaluate whether operational information can support useful assistant recommendations without
granting unnecessary infrastructure authority.

## Development Infrastructure and Agents

### Self-hosted Git forge

Status: Captured

Evaluate GitLab, Forgejo, and other suitable self-hosted development platforms while preserving
public project distribution.

### Continuous integration and delivery

Status: Captured

Develop reproducible automated testing, dependency auditing, security scanning, and controlled
release pipelines.

Favor useful checks that provide meaningful verification without excessive infrastructure or
maintenance requirements.

Evaluate complementary verification layers:

- Local implementation: fast formatting, linting, type checks, and focused tests.
- Pre-commit: rapid checks, including the existing Gitleaks hook.
- CI: reproducible builds, regression, integration, security, dependency, and scope checks in a
  clean environment; the existing Gitleaks workflow is a starting point.
- Release validation: isolated migration, recovery, and smoke tests followed by separately
  human-authorized deployment and appropriate post-deployment health checks.

Prefer repository-owned, locally executable verification commands, with CI orchestrating those same
commands. Keep the interface portable to alternative Git hosting or CI platforms. Evaluate tooling
after the application stack is selected: for example Ruff, Pyright, pytest and Hypothesis for
Python; TypeScript checks, ESLint, Prettier and Vitest for the frontend; Playwright for end-to-end
tests; and appropriate dependency and container vulnerability scanners. These are candidates, not
accepted tool selections. Introduce checks incrementally as meaningful code and risks emerge.

Continuous integration checks should not imply authority to merge or deploy.

### Local AI pair programming

Status: Captured

Evaluate local coding assistants and their effectiveness with available inference hardware.

Use representative development tasks and appropriate model-evaluation methods.

Compare correctness, maintainability, verification quality, resource consumption, and human effort.

### Bounded development-agent autonomy

Status: Captured

Explore progressively expanding AI development permissions as capabilities demonstrate reliability
and usefulness.

Potential progression includes read-only collaboration, isolated artifact preparation, bounded
documentation changes, restricted branch contributions, and explicitly delegated implementation.

Evaluate:

- Dedicated and narrowly scoped credentials.
- Branch protections.
- Restricted repository permissions.
- Independent backups.
- Reviewable commits and change records.
- Automated verification.
- Explicit scope and approval boundaries.
- Separation of implementation, merging, and deployment authority.

Git history improves recoverability but does not guarantee protection against disclosure,
destructive repository operations, or unauthorized history modification.

Do not expand existing development authority without explicit project-owner approval.

Use the project's own development collaboration as a potential environment for evaluating earned
autonomy.

Separate implementation authority from the authority to change approved acceptance tests, security
invariants, CI gates, and development governance. Permit scoped additions and legitimate test
maintenance while requiring explicit review of weakened checks or changed expected behavior.
Initially inspect diffs for unintended changes to verification artifacts. As delegated autonomy
expands, evaluate independent validation environments and technically enforced restrictions on
changing protected checks; a model must not be able to make unacceptable behavior appear correct
by modifying its own gate.

Increase autonomy only for task classes with demonstrated reliability and appropriate isolation,
verification, auditability, and recoverability. Risk-adjusted human authorization remains necessary
even when automated verification succeeds.

### Isolated autonomous coding agents

Status: Captured

Explore delegated development tasks in disposable or restricted execution environments without
production credentials or access to personal data.

Evaluate task-specific authorization, execution limits, verification, artifact review, and
recoverability.

Prevent development agents from independently expanding their authority or modifying project
governance.

### Kestrel-assisted development

Status: Deferred

Explore using Kestrel's own knowledge retrieval and assistant capabilities to help maintain project
context, track development progress, and coordinate explicitly authorized development work.

Potential applications include repository-backed working memory, requirements retrieval, decision
tracking, idea preservation, verification assistance, and research proposals.

Avoid making Kestrel's development dependent on capabilities that have not yet demonstrated
sufficient reliability.
