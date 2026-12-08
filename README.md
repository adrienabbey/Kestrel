# Kestrel

**Kestrel** is a self-hosted, local-first, AI-integrated personal productivity, knowledge, and
operations workspace.

Its purpose is to help individuals make more effective use of their time, attention, information,
and capabilities while retaining ownership of their data, software, and workflows.

Kestrel is built around a central principle:

> **Understand broadly, act narrowly.**

## Product Vision

Kestrel aims to bring conversational AI, personal knowledge, productivity tools, and controlled
automation together into a cohesive environment.

Its primary development priorities are:

- **Private conversational AI:** Locally hosted intelligent assistance for reasoning, research,
  learning, writing, and problem-solving.
- **Persistent conversations and projects:** Organized conversations, contextual resources, and
  appropriate information boundaries.
- **Intelligent task planning:** Assistance with identifying, prioritizing, reconsidering, and
  accomplishing meaningful work.
- **Email triage and obligation detection:** Secure processing of approved correspondence to
  identify important messages, forgotten follow-ups, and potential obligations.

Future capabilities may include AI-integrated note-taking, personal knowledge retrieval,
cross-conversation memory, daily productivity dashboards, reflective background processing, and
controlled delegated operations.

Kestrel should become more useful as it learns, without becoming less understandable, controllable,
or trustworthy.

See the [product vision](docs/vision.md) and [development roadmap](docs/roadmap.md) for additional
context.

## Current Status

Kestrel is **early experimental software**.

The existing implementation is a deterministic daily task-planning prototype built around Nextcloud
Tasks, Activepieces, and Google Tasks.

The expanded conversational assistant and productivity workspace are currently in the foundation and
architecture validation stage.

### Implemented Prototype

The existing planner provides the following functionality:

- Read approved Nextcloud Tasks collections through CalDAV.
- Preserve a read-only service-account boundary around canonical Nextcloud task content.
- Normalize task metadata, including start dates, deadlines, priorities, and age.
- Generate a deterministic ranked daily plan.
- Preserve overdue and imminent deadline visibility.
- Give academic tasks additional lead time and deadline visibility.
- Periodically surface stale undated tasks for reconsideration.
- Project the daily plan into a Google Tasks list named `Kestrel Today`.
- Preserve task provenance and selection reasoning.
- Reconcile and reorder the derived projection idempotently.
- Support scheduled hourly execution.

The current planner does not use an LLM at runtime.

Ollama is included in the prototype deployment stack for future local inference capabilities, but is
not part of the current planning path.

### Not Yet Implemented

The expanded conversational application, organized projects, AI-integrated knowledge and memory,
email intelligence, model-assisted planning, and controlled authoritative actions are planned
capabilities rather than existing product features.

See [development status](docs/status.md) for the current development focus.

## Current Prototype Architecture

```text
                 AUTHORITATIVE
                 Nextcloud Tasks
                Personal + Classes
                         |
                         | read-only CalDAV
                         v
                  Activepieces
             normalize / plan / reconcile
                         |
                         | Google Tasks API
                         v
                 "Kestrel Today"
                 derived projection
```

Nextcloud Tasks remains the authoritative task store.

The Google Tasks projection is a rebuildable, mobile-friendly working surface rather than a second
authoritative task store.

Google Tasks was selected for its practical accessibility on Android. It is not intended to be a
permanent dependency if a suitable alternative becomes available.

The canonical executable implementation is
[`flows/build-kestrel-today.json`](flows/build-kestrel-today.json).

See [architecture](docs/architecture.md) and [planner policy](docs/planner-policy.md) for additional
implementation details.

## Design Principles

- **Digital sovereignty:** Preserve user ownership of information, infrastructure, and workflows.
- **Local-first inference:** Process personal information using approved local inference services.
- **AI-native, but not AI-dependent:** Preserve essential information and conventional functionality
  when inference is unavailable.
- **Human agency:** Support informed decisions, constructive collaboration, and meaningful human
  authority.
- **Least privilege:** Restrict capabilities to the information, tools, and permissions they need.
- **Controlled automation:** Use deterministic software for hard policy rules and models for
  appropriate judgment-oriented work.
- **Earned autonomy:** Expand operational permissions deliberately based on demonstrated competence
  and explicit authorization.
- **Provenance and transparency:** Preserve meaningful links between information, recommendations,
  decisions, and actions.
- **Reliability and recoverability:** Favor predictable behavior, safe failures, reproducible
  deployment, and recoverable information.
- **Pragmatic extensibility:** Prefer mature FOSS technologies, open standards, and reasonable
  modularity without introducing unnecessary complexity.

Kestrel should optimize useful human outcomes rather than maximize automation or interaction
frequency.

## Installing the Current Prototype

Kestrel is currently intended for technically competent self-hosters.

Installation instructions apply to the existing deterministic planner, not the planned expanded
application.

### Recommended Setup

The recommended installation path is an interactive, LLM-guided setup using the repository's
documented configuration contract.

Start with the [guided setup prompt](docs/guided-setup-prompt.md).

The setup process should:

1. Review the repository and relevant configuration documentation.
2. Deploy the prototype services.
3. Import the existing Activepieces flow.
4. Configure dedicated service credentials and deployment-specific variables.
5. Validate the flow through manual execution.
6. Verify repeat-run reconciliation.
7. Enable scheduled execution after successful validation.

The Activepieces flow is intended to be imported rather than reconstructed manually.

See the [setup reference](docs/setup-reference.md) for detailed configuration requirements.

### Deployment Baseline

The existing Docker Compose stack includes:

- Activepieces application and worker services.
- PostgreSQL with pgvector.
- Redis.
- Ollama.

The pinned versions represent the previously tested prototype baseline rather than permanent
technology commitments.

The planner also requires:

- Access to approved Nextcloud Tasks collections through a dedicated, read-only account.
- A Google Tasks connection with a uniquely named `Kestrel Today` list.

A clean installation using only the public repository and guided setup material remains an
outstanding validation activity.

### Configuration

Start from [`.env.example`](.env.example) when configuring the local infrastructure.

The Activepieces flow separately requires the following project variables:

```text
NEXTCLOUD_BASE_URL
NEXTCLOUD_USERNAME
NEXTCLOUD_APP_PASSWORD
NEXTCLOUD_PERSONAL_COLLECTION
NEXTCLOUD_CLASSES_COLLECTION
KESTREL_TIMEZONE
```

These are Activepieces project variables, not repository environment variables.

Do not commit credentials, populated environment files, or private deployment information.

## Security and Privacy

Kestrel handles personal operational information and should be deployed accordingly.

The existing prototype intentionally lacks authoritative Nextcloud task-write capability when
deployed with the recommended read-only account permissions.

Google projection writes are permitted because the projection is rebuildable derived state.
Protection of unrelated Google tasks relies on application-level reconciliation boundaries and must
not be mistaken for service-enforced credential restrictions.

Future consequential operations should use narrowly scoped connectors, deterministic policy
enforcement, appropriate authorization, and meaningful audit records.

External correspondence, documents, retrieved information, and model-generated output must not
independently establish operational authority.

Until the project documents otherwise:

- Deploy Kestrel only in trusted environments.
- Do not expose development services directly to the public Internet.
- Use dedicated, least-privilege credentials.
- Review permissions before connecting personal information sources.
- Do not grant models unrestricted access to source systems or execution capabilities.
- Keep sensitive information and credentials outside public source control.

See the [security model](docs/security-model.md) and [security policy](SECURITY.md) for additional
details.

## Development Direction

Kestrel is developed primarily to address the practical needs of its project owner.

It is publicly distributed as free and open-source software, both as an engineering portfolio
project and to make its capabilities available to others who may find them useful.

Development is incremental, adaptive, and oriented toward independently valuable outcomes.

The project should favor practical daily usefulness, appropriate automated testing, meaningful
verification, and maintainable implementation over speculative features or unnecessary architectural
complexity.

Development priorities and technical decisions may change as practical experience and new
information warrant.

See the [contribution guidelines](CONTRIBUTING.md) and [agent instructions](AGENTS.md) for the
development approach and governance boundaries.

## Documentation

### Product and Planning

| Document | Purpose |
| --- | --- |
| [Product vision](docs/vision.md) | Motivation, guiding principles, and long-term direction |
| [Product requirements](docs/requirements.md) | Behavioral requirements, constraints, and preferences |
| [Roadmap](docs/roadmap.md) | Prioritized and adaptable development direction |
| [Ideas backlog](docs/backlog.md) | Captured opportunities and future research |
| [Development status](docs/status.md) | Current progress and recommended next actions |

### Architecture and Operations

| Document | Purpose |
| --- | --- |
| [Architecture](docs/architecture.md) | System architecture and implementation boundaries |
| [Security model](docs/security-model.md) | Trust boundaries and operational authority |
| [Planner policy](docs/planner-policy.md) | Deterministic task-planning behavior |
| [Setup reference](docs/setup-reference.md) | Prototype installation and configuration |
| [Guided setup prompt](docs/guided-setup-prompt.md) | Interactive prototype installation assistance |
| [Security policy](SECURITY.md) | Security reporting and deployment cautions |

### Development Governance

| Document | Purpose |
| --- | --- |
| [Agent instructions](AGENTS.md) | Development rules and human authority boundaries |
| [Contribution guidelines](CONTRIBUTING.md) | Project contribution practices |
| [Development workflows](docs/workflows.md) | Reusable development procedures |
| [Milestone M0](docs/milestones/m0.md) | Foundation and architecture validation |
| [AI-assisted development](docs/ai-usage.md) | AI usage disclosure and attribution |

## AI-Assisted Development

Kestrel has been developed with substantial assistance from generative AI, primarily ChatGPT by
OpenAI.

The project concept, requirements, architectural direction, security boundaries, task semantics,
testing, integration, and final project decisions are directed by Adrien Abbey. ChatGPT has been
used extensively to draft source code, configuration, documentation, troubleshooting steps, and
design proposals.

Much of that generated material has been incorporated after iterative testing and discussion rather
than being independently rewritten line-by-line. Accordingly, the repository should not be
interpreted as code and prose authored entirely by hand.

Adrien Abbey is responsible for the project's direction, integration, testing, maintenance, and
decisions about what generated material is accepted into the repository.

See [AI-assisted development](docs/ai-usage.md) for additional details.

## License

Kestrel is licensed under the [MIT License](LICENSE).
