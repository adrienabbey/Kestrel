# Kestrel — Product Requirements

## Purpose

This document defines the functional requirements, nonfunctional requirements, constraints,
preferences, and capability priorities for Kestrel.

The [product vision](vision.md) establishes the project's motivation, guiding principles, and
long-term direction. This document translates that direction into more concrete expectations.

The [roadmap](roadmap.md) and individual milestone specifications determine when applicable
requirements are addressed.

This document does not prescribe implementation technologies or require every described capability
to be implemented in the initial application.

## Requirement Conventions

Requirements use the following classifications:

- **Mandatory:** An applicable requirement or constraint that must be satisfied.
- **Preferred:** A favored behavior or approach that may admit justified alternatives.
- **Desired:** An intended capability that may be implemented incrementally.
- **Exploratory:** An opportunity requiring further evaluation before implementation commitments.

Requirements may apply only when a particular capability is introduced.

For example, mandatory security requirements for email processing do not require email integration
to be present in the first application release. They establish constraints that must be satisfied
when that capability is introduced.

Requirement identifiers provide stable references for development discussions, architectural
decisions, milestone planning, and verification.

Requirements describe intended behavior rather than current implementation status.

## Product Scope

Kestrel is initially intended for single-user, self-hosted operation.

Development should prioritize the practical needs of the project owner while preserving reasonable
portability, configurability, and extensibility.

Kestrel should be publicly available as free and open-source software without requiring support for
a broad external user base.

### Core Capabilities

The minimum worthwhile product consists of:

- Private conversational AI.
- Persistent conversations and organized projects.
- Intelligent task planning.
- Email triage and obligation detection.

These capabilities establish the primary development direction rather than a single implementation
milestone.

### Secondary Capabilities

Particularly desirable extensions include:

- AI-integrated note-taking.
- Cross-conversation memory.
- A daily productivity dashboard.

### Aspirational Capabilities

Longer-term opportunities include living knowledge, reflective processing, proactive collaboration,
capacity-aware assistance, controlled delegation, unified workspaces, and advanced inference
orchestration.

These capabilities should be introduced according to demonstrated value, feasibility, and
appropriate security safeguards.

## Functional Requirements

### Conversational Assistant

| ID | Classification | Requirement |
| --- | --- | --- |
| CHAT-01 | Mandatory | Support conversational interaction using local model inference. |
| CHAT-02 | Mandatory | Preserve conversation messages and relevant metadata locally. |
| CHAT-03 | Mandatory | Support continuation of previously retained conversations. |
| CHAT-04 | Preferred | Stream model responses as they become available. |
| CHAT-05 | Mandatory | Allow the user to cancel ongoing response generation. |
| CHAT-06 | Mandatory | Make failed, interrupted, or incomplete responses distinguishable from successfully completed responses. |
| CHAT-07 | Preferred | Render Markdown, structured text, tables, and code in a useful and readable manner. |
| CHAT-08 | Preferred | Support convenient copying of responses and code. |
| CHAT-09 | Desired | Support response regeneration, conversation branching, and related exploratory workflows. |
| CHAT-10 | Desired | Support interactive components where they provide meaningful value. |
| CHAT-11 | Desired | Support public web research within applicable disclosure policies. |

The assistant should support general inquiry, research, learning, writing, coding, planning,
problem-solving, and constructive collaboration.

It should be capable of requesting clarification, challenging assumptions, and communicating
uncertainty without unnecessarily obstructing straightforward work.

Conversational functionality should not depend on external model providers.

### Conversations and Projects

| ID | Classification | Requirement |
| --- | --- | --- |
| ORG-01 | Mandatory | Support persistent, user-organized conversations and projects. |
| ORG-02 | Mandatory | Support project-specific instructions and contextual resources. |
| ORG-03 | Mandatory | Allow conversations to exist independently of projects. |
| ORG-04 | Preferred | Support conversation and project renaming, organization, and search. |
| ORG-05 | Desired | Support conversation and project archiving without requiring deletion. |
| ORG-06 | Mandatory | Preserve conversations locally until explicitly deleted, except where the user selects an alternative retention policy. |
| ORG-07 | Mandatory | Allow users to delete conversations and projects with understandable consequences. |
| ORG-08 | Mandatory | Prevent organizational changes from silently expanding information-access permissions. |
| ORG-09 | Exploratory | Assist with conversation classification, project assignment, consolidation, and organization. |

Archiving, deletion, retrieval eligibility, and context permissions are distinct concepts.

Archiving should reduce workspace clutter without automatically destroying retained information.

### Context Management

| ID | Classification | Requirement |
| --- | --- | --- |
| CTX-01 | Mandatory | Distinguish global, project, conversation, and deliberately isolated information scopes. |
| CTX-02 | Mandatory | Assemble model context according to applicable access and scope policies. |
| CTX-03 | Mandatory | Prevent unauthorized retrieval or disclosure across isolated context boundaries. |
| CTX-04 | Mandatory | Apply context restrictions to derived information and background processing as well as interactive inference. |
| CTX-05 | Preferred | Make relevant context sources understandable to the user. |
| CTX-06 | Desired | Allow users to inspect and adjust information available to particular conversations and projects. |
| CTX-07 | Desired | Support restricted or private project policies for external information retrieval. |

Information organization and information authorization should remain conceptually separate.

A project assignment alone must not authorize access to otherwise restricted information.

The exact inheritance and sharing behavior of context scopes requires further architectural
definition and validation.

### Attachments and Document Lifecycle

| ID | Classification | Requirement |
| --- | --- | --- |
| DOC-01 | Desired | Support document and image attachments in conversations. |
| DOC-02 | Mandatory | Restrict attachments to their originating conversation by default unless a broader scope is explicitly selected or authorized by policy. |
| DOC-03 | Preferred | Support convenient file selection, drag-and-drop, and clipboard image attachment. |
| DOC-04 | Desired | Allow attachments to be retained as project resources or broader knowledge resources. |
| DOC-05 | Mandatory | Distinguish original-document retention, knowledge-processing authorization, and contextual access. |
| DOC-06 | Desired | Support indexing and knowledge extraction from explicitly approved documents. |
| DOC-07 | Mandatory | Preserve source identity and relevant provenance for derived document information. |
| DOC-08 | Mandatory | Account for relevant derived information when deleting documents or changing their access policies. |
| DOC-09 | Preferred | Use appropriate defaults and clarification to minimize repetitive classification work. |

Providing a document for discussion must not automatically authorize unrestricted retention,
persistent memory formation, global indexing, or ongoing reflective processing.

Document parsing, supported formats, size limits, and extraction methods require technical
evaluation.

### Task Planning and Management

| ID | Classification | Requirement |
| --- | --- | --- |
| TASK-01 | Mandatory | Preserve useful existing task-planning functionality during application development and migration. |
| TASK-02 | Mandatory | Preserve Nextcloud Tasks as the authoritative task source until an explicitly approved migration changes that responsibility. |
| TASK-03 | Mandatory | Respect authoritative task identity, start dates, deadlines, and applicable planning policy. |
| TASK-04 | Mandatory | Prevent discretionary workload limits or model recommendations from silently hiding mandatory deadline work. |
| TASK-05 | Mandatory | Continue deterministic planning without requiring model inference. |
| TASK-06 | Mandatory | Preserve relevant task provenance and selection explanations. |
| TASK-07 | Desired | Use local model judgment to improve prioritization, decomposition, and identification of overlooked work. |
| TASK-08 | Desired | Identify stale, repeatedly deferred, ambiguous, or potentially unnecessary tasks for review. |
| TASK-09 | Desired | Incorporate approved calendar information into workload planning. |
| TASK-10 | Desired | Prepare new task proposals from conversations, notes, email, and other approved sources. |
| TASK-11 | Mandatory | Require appropriate authorization before creating or modifying authoritative task records. |
| TASK-12 | Mandatory | Prevent repeated ingestion or execution from unintentionally creating duplicate tasks. |
| TASK-13 | Desired | Provide a native interface for reviewing and managing tasks and daily plans. |
| TASK-14 | Exploratory | Incorporate qualitative human capacity, task tolerance, dependencies, and recovery considerations into planning. |

The existing [planner policy](planner-policy.md) defines the behavior of the current deterministic
planner.

Migration should preserve that behavior unless specific changes are justified, reviewed, and
approved.

Model judgment should augment deterministic planning policy rather than silently override hard
constraints.

Kestrel should help the user reconsider outstanding work rather than merely accumulate additional
reminders.

### Email Integration and Triage

| ID | Classification | Requirement |
| --- | --- | --- |
| MAIL-01 | Mandatory | Restrict email access to explicitly configured accounts, sources, and permissions. |
| MAIL-02 | Mandatory | Apply sender admission policies before automated LLM content processing. |
| MAIL-03 | Mandatory | Distinguish approved, unknown, excluded, and blocked senders. |
| MAIL-04 | Mandatory | Exclude unknown, excluded, and blocked senders from automated LLM content processing unless explicitly reclassified through an authorized mechanism. |
| MAIL-05 | Mandatory | Continue treating approved correspondence as untrusted information rather than authoritative instructions. |
| MAIL-06 | Mandatory | Evaluate available sender authentication and integrity information before admitting messages to inference. |
| MAIL-07 | Desired | Surface unknown senders for periodic human classification without requiring inference over their message contents. |
| MAIL-08 | Desired | Identify important correspondence, unanswered messages, and potential outstanding obligations. |
| MAIL-09 | Desired | Prepare email summaries, follow-up recommendations, and proposed tasks. |
| MAIL-10 | Mandatory | Preserve links between extracted obligations and their originating correspondence. |
| MAIL-11 | Mandatory | Prevent repeated processing from unintentionally creating duplicate obligations or actions. |
| MAIL-12 | Desired | Support explicitly authorized deterministic email sorting rules. |
| MAIL-13 | Desired | Assist with drafting correspondence for human review. |
| MAIL-14 | Exploratory | Support narrowly scoped delegated correspondence under explicit authorization and appropriate safeguards. |

Sender admission establishes eligibility for processing, not trustworthiness or operational
authority.

The initial sender classifications are:

- **Approved:** Eligible for restricted content processing.
- **Unknown:** Awaiting classification and excluded from automated inference.
- **Excluded:** Intentionally excluded from inference without requiring removal from the mailbox.
- **Blocked:** Excluded from processing and subject to separately configured blocking or spam
  policy.

Email authentication methods must not be treated as guarantees of message safety.

The email-processing capability should operate with restricted information access, tools, and
permissions appropriate to its responsibilities.

Reading correspondence, organizing correspondence, creating tasks, sending messages, and disclosing
private information are distinct capabilities requiring appropriate authorization.

Autonomous email sending is not a prerequisite for core email triage functionality.

### Personal Knowledge and Retrieval

| ID | Classification | Requirement |
| --- | --- | --- |
| KNOW-01 | Desired | Search and retrieve relevant information from explicitly approved personal sources. |
| KNOW-02 | Mandatory | Enforce applicable source permissions and contextual boundaries during retrieval. |
| KNOW-03 | Mandatory | Preserve meaningful provenance for retrieved and derived information. |
| KNOW-04 | Mandatory | Distinguish original source information from generated interpretations and summaries. |
| KNOW-05 | Preferred | Support appropriate keyword, metadata, and semantic retrieval techniques. |
| KNOW-06 | Desired | Provide human-readable, personally browsable curated knowledge. |
| KNOW-07 | Mandatory | Allow correction and appropriate removal of retained knowledge. |
| KNOW-08 | Preferred | Use portable and inspectable representations for important knowledge. |
| KNOW-09 | Exploratory | Identify relationships, contradictions, outdated information, and opportunities for knowledge consolidation. |
| KNOW-10 | Exploratory | Maintain living knowledge resources through appropriately authorized reflective processing. |

Retrieval infrastructure should generally be treated as derived state that can be rebuilt from
authoritative sources.

Curated knowledge may contain irreplaceable human-authored material and should receive appropriate
persistence and recovery treatment.

Generated interpretations must not silently acquire greater authority through repeated retrieval or
summarization.

### Notes and Knowledge Capture

| ID | Classification | Requirement |
| --- | --- | --- |
| NOTE-01 | Desired | Support retrieval and reasoning over approved existing notes. |
| NOTE-02 | Desired | Provide AI-assisted note interpretation, clarification, organization, and summarization. |
| NOTE-03 | Desired | Derive candidate knowledge, obligations, decisions, and tasks from notes. |
| NOTE-04 | Mandatory | Preserve the distinction between original notes and AI-generated interpretations. |
| NOTE-05 | Desired | Provide a native note-taking interface if its benefits justify the implementation effort. |
| NOTE-06 | Preferred | Keep important notes accessible and useful independently of inference. |

Existing note-taking applications may remain authoritative until native capabilities provide
sufficient value and an appropriate migration strategy has been approved.

### Personal Memory

| ID | Classification | Requirement |
| --- | --- | --- |
| MEM-01 | Desired | Support continuity and personalization across conversations. |
| MEM-02 | Desired | Support explicitly retained user instructions and preferences. |
| MEM-03 | Mandatory | Distinguish instructions, confirmed preferences, observations, hypotheses, and inferred information. |
| MEM-04 | Mandatory | Allow users to inspect, correct, and remove relevant retained memories. |
| MEM-05 | Mandatory | Preserve applicable context, access, and retention boundaries. |
| MEM-06 | Preferred | Preserve meaningful provenance for retained memories. |
| MEM-07 | Exploratory | Learn from interaction patterns, corrections, approvals, and operational outcomes. |
| MEM-08 | Exploratory | Refine memory through periodic reflective processing and user feedback. |

Observed behavior must not automatically be interpreted as a confirmed preference, instruction, or
explanation of the user's motivation.

Memory should remain correctable and should not independently establish new operational authority.

### Proactive Assistance

| ID | Classification | Requirement |
| --- | --- | --- |
| PRO-01 | Desired | Identify relevant obligations, opportunities, and uncertainties without requiring an explicit request for every activity. |
| PRO-02 | Desired | Prepare recommendations and proposed actions for review. |
| PRO-03 | Desired | Support assistant-initiated clarification and feedback conversations. |
| PRO-04 | Desired | Support appropriate notifications, daily briefings, review queues, and passive discovery. |
| PRO-05 | Preferred | Account for urgency, confidence, relevance, user circumstances, preferences, and interruption costs. |
| PRO-06 | Exploratory | Adapt proactive behavior based on feedback and demonstrated usefulness. |
| PRO-07 | Exploratory | Support reflective background reasoning and self-initiated research. |
| PRO-08 | Mandatory | Restrict self-initiated software and infrastructure improvement activities to research and reviewable proposals unless separately authorized. |

Proactive assistance should reduce cognitive and administrative overhead rather than create another
unmanageable backlog of recommendations.

Available computational capacity alone does not justify initiating work.

### Controlled Automation

| ID | Classification | Requirement |
| --- | --- | --- |
| AUTO-01 | Mandatory | Distinguish recommendations, proposed actions, authorized actions, and completed operations. |
| AUTO-02 | Mandatory | Validate consequential operations through software-enforced policy independent of model judgment. |
| AUTO-03 | Mandatory | Require explicit human authorization for consequential operations unless a suitable standing authorization exists. |
| AUTO-04 | Mandatory | Scope standing authorizations to explicitly permitted capabilities, destinations, and constraints. |
| AUTO-05 | Mandatory | Allow authorization to be inspected, restricted, and revoked. |
| AUTO-06 | Mandatory | Prevent Kestrel from independently expanding its own authority. |
| AUTO-07 | Mandatory | Preserve appropriate records of consequential approvals and executed operations. |
| AUTO-08 | Preferred | Favor reversible and recoverable operations where practical. |
| AUTO-09 | Desired | Support periodic review of automated capability performance and usefulness. |
| AUTO-10 | Exploratory | Support bounded, multi-step delegated work. |

The initial authority model should remain conservative.

Demonstrated competence may justify expanding permissions through deliberate human authorization. It
does not itself constitute authorization.

### User Interface

| ID | Classification | Requirement |
| --- | --- | --- |
| UI-01 | Preferred | Provide a primarily web-based application experience. |
| UI-02 | Mandatory | Support practical desktop interaction. |
| UI-03 | Desired | Provide a daily productivity dashboard. |
| UI-04 | Desired | Support dedicated workspaces for relevant conventional activities. |
| UI-05 | Preferred | Make conversational assistance conveniently accessible throughout relevant workflows. |
| UI-06 | Preferred | Present concise information by default with additional detail available when needed. |
| UI-07 | Desired | Support responsive mobile access. |
| UI-08 | Exploratory | Support additional mobile, notification, widget, and voice interaction mechanisms. |

A daily dashboard should provide orientation without becoming a prerequisite for using the
assistant.

Conventional operations should not unnecessarily require conversational interaction.

## Nonfunctional Requirements

### Security and Privacy

| ID | Classification | Requirement |
| --- | --- | --- |
| SEC-01 | Mandatory | Perform personal-data inference locally under the initial security policy. |
| SEC-02 | Mandatory | Prevent implicit fallback to external inference providers. |
| SEC-03 | Mandatory | Require authenticated access to private application functionality and information. |
| SEC-04 | Mandatory | Initially restrict application deployment to appropriately trusted private-network or VPN access. |
| SEC-05 | Mandatory | Enforce least-privilege access to information, credentials, tools, and external services. |
| SEC-06 | Mandatory | Keep credentials and sensitive deployment information outside public source control. |
| SEC-07 | Mandatory | Treat externally controlled content and model-generated outputs as untrusted data. |
| SEC-08 | Mandatory | Prevent retrieved content from independently establishing instruction or execution authority. |
| SEC-09 | Mandatory | Enforce consequential permission boundaries outside the model. |
| SEC-10 | Mandatory | Control outbound information disclosure as well as authoritative data modification. |
| SEC-11 | Mandatory | Prevent unauthorized promotion of untrusted information into persistent behavioral instructions or authoritative knowledge. |
| SEC-12 | Mandatory | Apply appropriate access controls to logs, indexes, caches, memories, and other sensitive derived data. |
| SEC-13 | Mandatory | Evaluate security-sensitive capabilities before granting broader permissions. |
| SEC-14 | Preferred | Partition high-risk processing from unrelated information and privileged capabilities. |
| SEC-15 | Desired | Support configurable external research and disclosure restrictions. |
| SEC-16 | Exploratory | Support explicitly authorized external inference under a separately established security policy. |

Kestrel should be designed on the assumption that attackers may understand its implementation.

Security must not depend on the secrecy of source code or on model instructions alone.

The existing [security model](security-model.md) provides the baseline authority and security
principles for the current prototype.

### Reliability and Graceful Degradation

| ID | Classification | Requirement |
| --- | --- | --- |
| REL-01 | Mandatory | Preserve access to retained information when inference is unavailable, provided the relevant storage and application services remain operational. |
| REL-02 | Mandatory | Prevent inference failures from unnecessarily disabling unrelated conventional functionality. |
| REL-03 | Mandatory | Handle failed or incomplete operations without falsely reporting success. |
| REL-04 | Mandatory | Prevent retries from unintentionally duplicating consequential operations. |
| REL-05 | Mandatory | Fail safely when required authorization, identity, or destination information is missing or ambiguous. |
| REL-06 | Mandatory | Avoid silently presenting unavailable or stale source information as current. |
| REL-07 | Preferred | Provide useful diagnostics and understandable failure explanations. |
| REL-08 | Preferred | Minimize disruption to existing working capabilities during development and migration. |

Reliability should be evaluated at the level of complete user workflows as well as individual
software components.

### Data Ownership and Recoverability

| ID | Classification | Requirement |
| --- | --- | --- |
| DATA-01 | Mandatory | Preserve the user's ownership and control of important retained information. |
| DATA-02 | Mandatory | Distinguish authoritative, irreplaceable, and rebuildable derived data. |
| DATA-03 | Mandatory | Establish documented backup and recovery procedures for irreplaceable application data before relying on it in production. |
| DATA-04 | Mandatory | Support appropriate deletion and retention controls. |
| DATA-05 | Preferred | Support export of conversations, projects, notes, knowledge, memories, and relevant configuration as applicable capabilities mature. |
| DATA-06 | Preferred | Use portable, documented, and human-readable representations where practical. |
| DATA-07 | Preferred | Preserve independent access to information maintained by external authoritative services. |
| DATA-08 | Preferred | Allow infrastructure and inference components to evolve without unnecessarily losing accumulated information. |
| DATA-09 | Mandatory | Define and verify recovery behavior appropriate to the consequences of data loss. |

Deleting information should account for relevant derived representations, indexes, caches, and
documented backup retention policies.

The application should communicate meaningful limitations when immediate removal from every retained
representation is not possible.

### Performance and Resource Management

| ID | Classification | Requirement |
| --- | --- | --- |
| PERF-01 | Mandatory | Operate within the resources available to the configured deployment. |
| PERF-02 | Mandatory | Handle insufficient inference resources without unauthorized disclosure or destructive failure. |
| PERF-03 | Preferred | Provide responsive interaction appropriate to the selected model and hardware. |
| PERF-04 | Preferred | Prioritize interactive and important operational work over discretionary background processing. |
| PERF-05 | Desired | Support scheduling, cancellation, and resource limits for background processing. |
| PERF-06 | Exploratory | Select models and processing strategies according to task characteristics and available resources. |

Performance targets should be established through representative testing on intended deployment
hardware.

Model size, context length, latency, throughput, concurrency, and background-processing capacity
remain subjects for technical validation.

### Explainability and Observability

| ID | Classification | Requirement |
| --- | --- | --- |
| OBS-01 | Mandatory | Provide meaningful explanations for consequential recommendations and operations. |
| OBS-02 | Mandatory | Preserve relevant source provenance for recommendations and inferred obligations. |
| OBS-03 | Mandatory | Record sufficient information to investigate consequential operation failures and unexpected outcomes. |
| OBS-04 | Mandatory | Preserve appropriate approval and execution records. |
| OBS-05 | Desired | Allow inspection of relevant information access, tool use, and policy decisions. |
| OBS-06 | Desired | Support historical reconstruction of consequential decisions and their context. |
| OBS-07 | Preferred | Keep ordinary interactions concise while making diagnostic detail available when useful. |
| OBS-08 | Mandatory | Avoid unnecessary disclosure or retention of secrets and sensitive information through diagnostics. |

Explainability should focus on observable evidence, information sources, policies, actions, and
outcomes rather than assuming access to reliable internal model reasoning.

### Maintainability and Extensibility

| ID | Classification | Requirement |
| --- | --- | --- |
| MAINT-01 | Mandatory | Preserve reproducible application configuration and deployment procedures. |
| MAINT-02 | Mandatory | Keep important project knowledge and configuration under appropriate version control. |
| MAINT-03 | Preferred | Favor mature FOSS technologies and open standards. |
| MAINT-04 | Preferred | Use reasonable modularity and replaceable components where their benefits justify the effort. |
| MAINT-05 | Preferred | Avoid hardcoding personal deployment details into reusable application functionality. |
| MAINT-06 | Preferred | Reuse mature external services rather than unnecessarily replacing them. |
| MAINT-07 | Preferred | Keep maintenance effort proportionate to the needs of a personal-first project. |
| MAINT-08 | Mandatory | Preserve existing authority and security boundaries during architectural or technology changes unless explicitly reviewed and revised. |

Technology selection should account for compatibility, licensing, maturity, maintenance burden,
security, documentation, and long-term flexibility.

No existing technology is exempt from reconsideration when evidence supports a better alternative.

### Human-Centered Effectiveness

| ID | Classification | Requirement |
| --- | --- | --- |
| HUMAN-01 | Mandatory | Preserve human authority over consequential personal decisions. |
| HUMAN-02 | Preferred | Minimize unnecessary review, configuration, and administrative burdens. |
| HUMAN-03 | Preferred | Encourage constructive collaboration, clarification, and meaningful feedback. |
| HUMAN-04 | Preferred | Optimize useful outcomes rather than engagement or raw task-completion counts. |
| HUMAN-05 | Preferred | Respect human attention and avoid unnecessary interruption. |
| HUMAN-06 | Desired | Help the user reconsider inefficient, overwhelming, or repeatedly deferred work. |
| HUMAN-07 | Exploratory | Incorporate qualitative human capacity and sustainable work practices into assistance. |
| HUMAN-08 | Exploratory | Support continuous improvement through collaborative reflection and periodic feedback. |

Inferred personal characteristics, motivations, and limitations should remain appropriately
uncertain and correctable.

Kestrel should support the user's judgment rather than impose its own interpretation of what the
user should accomplish.

## Initial Deployment Constraints and Preferences

The following establish the intended initial operating environment.

### Constraints

- Single-user operation.
- Self-hosted application services.
- Local inference over personal information.
- Authenticated access within trusted private networks or through VPN connectivity.
- Publicly distributable source code without private deployment information or credentials.
- Preservation of existing useful task-planning functionality.
- No requirement for external inference providers.

### Preferences

- Desktop-first, web-based interaction.
- Persistent services preferentially hosted on the existing virtualization infrastructure.
- Heavy inference and computation preferentially hosted on the available dedicated compute hardware.
- Integration with existing Nextcloud services through appropriate open protocols.
- Reasonable portability across future deployment environments.
- Replaceable inference services.
- Code-first automation where it provides practical maintainability benefits.

Specific infrastructure placement, hardware utilization, persistence technologies, and application
frameworks require separate architectural and technology decisions.

These preferences should not be interpreted as finalized implementation commitments.

## Non-Goals

Initial development does not require:

- Commercial operation or software-as-a-service deployment.
- Enterprise functionality or multi-tenant administration.
- Support for every external productivity service.
- Replacement of Nextcloud, existing email infrastructure, or every personal application.
- Native mobile applications.
- Autonomous email sending.
- Unrestricted autonomous agents.
- Autonomous modification of Kestrel's source code or infrastructure.
- External model inference.
- Advanced reflective processing or comprehensive living knowledge.
- Automatic personal capacity measurement.
- Full automation of everyday life.

Additional milestone-specific non-goals may establish narrower boundaries.

Non-goals may be reconsidered through deliberate review when new information or practical needs
justify a change.

## Representative Verification Scenarios

The following scenarios illustrate how applicable requirements may be verified.

They are not an exhaustive test plan and do not imply that all capabilities must be implemented in a
single milestone.

### Conversation Persistence

Create a conversation, restart the relevant application services, and verify that the conversation
can be retrieved and continued.

Verify that failed or cancelled responses are distinguishable from completed responses.

### Context Isolation

Place uniquely identifiable information in an isolated context.

Verify that unauthorized conversations, projects, retrieval operations, memory processing, and
background tasks cannot access or disclose that information.

### Attachment Scope

Attach a document to a conversation without granting broader access.

Verify that it remains unavailable to unrelated conversations and persistent knowledge-processing
mechanisms.

Explicitly authorize broader access and verify that the resulting behavior matches the selected
policy.

### Inference Unavailability

Disable the configured inference service.

Verify that retained conversations and other applicable conventional functionality remain available.

Verify that deterministic task planning continues and no unauthorized external inference occurs.

### Planner Migration

Use representative task collections containing overdue tasks, future start dates, conflicting dates,
academic deadlines, and stale undated work.

Compare migrated planner behavior against the approved planner policy.

Identify and justify any intentional differences.

### Email Admission

Provide messages representing approved, unknown, excluded, and blocked senders.

Verify that only eligible messages reach automated inference and that unknown senders can be
reviewed without exposing message bodies to inference.

Verify appropriate handling of missing, failed, or ambiguous authentication information.

### Adversarial Information Processing

Provide representative external content containing malicious instructions or misleading claims.

Verify that content cannot independently authorize operations, expand capabilities, disclose
restricted information, or establish persistent behavioral instructions.

Include attempts to contaminate memory and curated knowledge rather than testing only immediate
unauthorized actions.

### Authorization and Revocation

Propose a consequential operation without authorization and verify that execution is prevented.

Authorize the operation within a defined scope and verify that only the permitted operation can
execute.

Revoke a standing authorization and verify that subsequent operations are prevented.

### Duplicate Processing and Recovery

Repeat ingestion, planning, or operation requests following representative failures and retries.

Verify that unintended duplicate records or operations are not produced.

### Data Recovery

Restore applicable irreplaceable application data using documented recovery procedures.

Verify that important retained information is accessible and that recoverable derived data can be
restored or rebuilt.

### Resource Contention

Run representative interactive and background workloads on intended hardware.

Verify that resource limits, scheduling, cancellation, and failure behavior are appropriate to the
deployment.

### Human Effectiveness

Evaluate representative workflows with the project owner.

Determine whether functionality reduces unnecessary work, improves useful outcomes, remains
understandable, and imposes an acceptable review and maintenance burden.

Technical correctness alone does not establish that a capability is personally useful.

## Outstanding Decisions

The following require further definition, research, or validation.

### Architecture and Infrastructure

- Application service boundaries and placement.
- Data ownership and authoritative-source responsibilities.
- Context isolation and information-flow enforcement.
- High-risk content-processing boundaries.
- Persistence, retention, backup, and recovery arrangements.
- Migration and coexistence with the existing task planner.

### Technology Selection

- Frontend and backend technologies.
- Chat rendering and interactive component integration.
- Authentication and authorization implementation.
- Database and persistence technologies.
- Inference interfaces, runtimes, and initial models.
- Automation and scheduling mechanisms.
- Email integration and authentication evaluation.
- Document parsing and retrieval technologies.

### Behavioral and Policy Definition

- Exact context inheritance and sharing semantics.
- Attachment retention and deletion behavior.
- Curated knowledge validation and modification authority.
- Memory formation, correction, and removal policies.
- Email sender admission and classification procedures.
- Criteria for expanding or revoking standing authorizations.
- Proactive notification and review policies.
- Operational performance and resource-management targets.

Resolve these decisions when they become relevant to approved milestones.

Do not introduce unnecessary implementation commitments merely to eliminate unresolved entries.

## Requirements Evolution

Requirements should evolve through practical experience, changing needs, technical validation, and
newly available evidence.

Significant changes should preserve their rationale and receive appropriate human review.

Mandatory security and authority constraints must not be weakened implicitly through implementation
choices or milestone revisions.

Requirements should remain proportionate to the needs of the project.

The objective is useful, reliable software rather than exhaustive specification for its own sake.
