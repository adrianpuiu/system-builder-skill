# Architecture Patterns Catalog

This is a reference for Phase 3 of the System Builder workflow. Each pattern includes: what it is, when to use it, tradeoffs, and how it connects to the systems thinking philosophy.

---

## Table of Contents

1. [Service Architecture Styles](#1-service-architecture-styles)
2. [Communication & API Patterns](#2-communication--api-patterns)
3. [Data Patterns](#3-data-patterns)
4. [Deployment & Infrastructure Patterns](#4-deployment--infrastructure-patterns)
5. [Resilience & Reliability Patterns](#5-resilience--reliability-patterns)
6. [Security Patterns](#6-security-patterns)
7. [Observability Patterns](#7-observability-patterns)
8. [Platform & DX Patterns](#8-platform--dx-patterns)

---

## 1. Service Architecture Styles

### Monolith
**What**: Single deployable unit containing all functionality.
**When**: Team < 5, early-stage, low complexity, fast iteration needed.
**Tradeoffs**: Simple to start, hard to scale team velocity. Easy to test as a whole, hard to isolate.
**System thinking**: Build a modular monolith with clear bounded contexts — even if you stay monolithic, organize for future extraction.

### Modular Monolith
**What**: Single deployable unit with strong module boundaries (packages, crates, etc.). Each module owns its data and exports a clear API.
**When**: Team < 15, product still evolving, want microservice benefits without operational cost.
**Tradeoffs**: Best of both worlds for most teams. Requires team discipline on boundaries.
**System thinking**: The ideal default. You get the "platform" without the distributed systems complexity. Modules can be extracted into services when needed.

### Microservices
**What**: Independently deployable services, each owning a bounded context.
**When**: Team > 15, clear domain boundaries, different scaling requirements per service, independent deploy cycles needed.
**Tradeoffs**: Highest operational cost. Requires mature DevOps, observability, and testing strategy. Network failures are now part of your domain.
**System thinking**: Only worth it if each service can be independently evolved by a separate team. Otherwise you pay the complexity tax without the benefit.

### Serverless Functions
**What**: Single-purpose functions triggered by events or HTTP, billed per-invocation.
**When**: Variable or unpredictable load, event-driven processing, simple CRUD with low traffic, prototyping.
**Tradeoffs**: No infra management, but cold starts, execution time limits, and vendor lock-in. Hard to test locally.
**System thinking**: Excellent for the "automate decisions" principle — encode a single decision as a function and let the platform handle scale.

---

## 2. Communication & API Patterns

### REST
**What**: Resource-oriented HTTP API using standard methods (GET, POST, PUT, DELETE).
**When**: CRUD-heavy systems, public APIs, simple request-response patterns where caching matters.
**Tradeoffs**: Familiar, cacheable, tooling-rich. Can lead to under-fetching or over-fetching. No built-in subscription mechanism.
**Philosophy**: Good for "platform building" — REST is universally understood and easy for other teams to consume.

### GraphQL
**What**: Query language that lets clients request exactly the data they need.
**When**: Complex data graphs, multiple client types (web, mobile, API), frequent frontend changes.
**Tradeoffs**: Powerful for clients, complex for servers. Caching is harder. Requires careful N+1 management.
**Philosophy**: Embodies "platform thinking" — clients compose their own experience from your data graph.

### gRPC
**What**: High-performance RPC framework using Protocol Buffers and HTTP/2.
**When**: Service-to-service communication, streaming data, polyglot environments, low-latency requirements.
**Tradeoffs**: Fast, typed contracts with code generation. Poor browser support without a proxy. Versioning is harder.
**Philosophy**: Strong contract enforcement supports "design for absence" — generated clients reduce misinterpretation.

### Event-Driven / Async
**What**: Services communicate via events published to a message broker (Kafka, RabbitMQ, NATS, SQS).
**When**: Loose coupling needed, multi-step workflows, data replication across services, audit trails.
**Tradeoffs**: Excellent decoupling and scalability. Eventual consistency is harder to reason about. Debugging async flows requires good tracing.
**Philosophy**: The ultimate "platform" pattern — services emit facts, not commands. Any future service can consume those facts without coordination.

### WebSockets
**What**: Bidirectional, persistent connection between client and server.
**When**: Real-time features (chat, live updates, collaborative editing, dashboards).
**Tradeoffs**: Stateful connections complicate scaling. Requires sticky sessions or a pub/sub layer.
**Philosophy**: Use sparingly — prefer SSE for server-to-client and event-driven for service-to-service.

---

## 3. Data Patterns

### Relational Database (PostgreSQL, MySQL, SQLite)
**What**: ACID-compliant, schema-enforced, SQL queryable.
**When**: Structured data with relationships, strong consistency needed, complex queries.
**Tradeoffs**: Mature, reliable, excellent tooling. Schema changes require migrations. Horizontal scaling is complex.
**Philosophy**: PostgreSQL is the default recommendation for most systems. It handles relational, JSON, and even time-series well.

### Document Store (MongoDB, DynamoDB, Firestore)
**What**: Schemaless, JSON-like documents, indexed by primary key.
**When**: Flexible schema needed, hierarchical data, high write throughput, simple query patterns.
**Tradeoffs**: Scales well horizontally. No joins — you denormalize or do application-level joins. Consistency tradeoffs depending on configuration.
**Philosophy**: Good when "the shape of the data will change" — supports evolutionary design.

### Time-Series Database (InfluxDB, TimescaleDB, ClickHouse)
**What**: Optimized for timestamped data points — metrics, logs, sensor data.
**When**: Monitoring infrastructure, IoT data, financial tick data, analytics over time windows.
**Tradeoffs**: High ingestion throughput, excellent compression, specialized query languages.
**Philosophy**: Instrument everything — make the data valuable from day one.

### Event Store (Kafka, Pulsar, EventStoreDB)
**What**: Append-only log of facts/events, replayable, durable.
**When**: Event sourcing, CQRS, audit trails, state reconstruction, stream processing.
**Tradeoffs**: Source of truth for state changes. Replay capability is powerful. Requires event schema management and versioning.
**Philosophy":** The purest expression of "what happened" vs. "what state is". Immutable, auditable, replayable.

### Cache Layer (Redis, Memcached, CDN)
**What**: In-memory data store for fast reads.
**When**: Hot data access patterns, session storage, rate limiting, real-time counters.
**Tradeoffs**: Dramatically reduces latency for hot paths. Adds cache invalidation complexity. Another system to manage.
**Philosophy**: Cache is an optimization, not an architecture. Design without caching first, add it where measurements show need.

### Object Storage (S3, GCS, R2)
**What**: Durable, cheap, scalable storage for blobs/files.
**When**: User uploads, static assets, backups, data lake, log archives.
**Tradeoffs**: Essentially unlimited scale, very cheap. Not a database — no query capability beyond prefix listing.
**Philosophy**: The "instrument everything" principle — logs, artifacts, and data exports all go here.

---

## 4. Deployment & Infrastructure Patterns

### Containers + Orchestration (Kubernetes, ECS, Nomad)
**What**: Standardized runtime environment with automated deployment, scaling, and management.
**When**: Multi-service architecture, team > 5, need for portability, complex deployment topologies.
**Tradeoffs**: Powerful but operationally heavy. K8s especially has a steep learning curve. Well-suited for organizations with dedicated platform teams.
**Philosophy**: If your org has a platform team, use their K8s. If not, prefer managed services (Fargate, Cloud Run) that abstract the orchestration.

### Infrastructure as Code (Terraform, Pulumi, CDK, CloudFormation)
**What**: Declaratively define infrastructure resources in code.
**When**: Any non-trivial deployment. Enables review, versioning, and reproducibility.
**Tradeoffs**: Initial setup cost pays off quickly. State management is critical. Drift detection is an ongoing concern.
**Philosophy**: Build it twice — first in code, then through automation. Never click in a console.

### GitOps (ArgoCD, Flux)
**What**: Git is the single source of truth for infrastructure and deployment state.
**When**: Mature DevOps practice, multiple environments, need for audit trail of infrastructure changes.
**Tradeoffs**: Excellent audit trail and recovery. Requires disciplined PR workflow. Adds tooling complexity.
**Philosophy":** The "design for absence" pattern — anyone can understand the system state by reading the repo.

### Feature Flags (LaunchDarkly, Unleash, Flagsmith)
**What**: Toggle features on/off without deploying code.
**When**: Trunk-based development, gradual rollouts, A/B testing, kill switches.
**Tradeoffs**: Decouples deployment from release. Adds conditional branches to code. Flag debt accumulates without cleanup.
**Philosophy**: "Automate decisions" — decide when a feature is active via config, not a deploy.

### CI/CD Platform (GitHub Actions, GitLab CI, Buildkite)
**What**: Automated pipeline for testing, building, and deploying code.
**When**: Always — every system needs CI/CD from day one.
**Tradeoffs**: Pipeline maintenance is ongoing work. Slow pipelines kill developer productivity.
**Philosophy**: Treat your pipeline as a product. Make the feedback loop fast. "Instrument everything" applies to CI/CD too — measure pipeline time, flakiness, failure rate.

---

## 5. Resilience & Reliability Patterns

### Circuit Breaker
**What**: Prevent cascading failures by detecting when a downstream service is unhealthy and failing fast instead of waiting for timeouts.
**When**: Any synchronous inter-service dependency.
**Implementation**: Track failure rate. Open circuit when threshold exceeded. Half-open for testing recovery.
**Philosophy**: "Design for absence" — your system should survive when dependencies fail.

### Retry with Backoff (Exponential, Jitter)
**What**: Retry failed operations with increasing delay, adding randomness to avoid thundering herd.
**When**: Transient failures expected (network blips, throttling, temporary unavailability).
**Tradeoffs**: Without jitter, retries can cause cascading failures. Set a max retry count and fall to DLQ.
**Philosophy**: "Automate decisions" — the system decides when to retry, not a human.

### Dead Letter Queue (DLQ)
**What**: Destination for messages that cannot be processed after retries.
**When**: Any async/event-driven system where processing can fail.
**Implementation**: Separate queue/topic for failed messages with original payload + error metadata. Alert on DLQ depth.
**Philosophy**: The "instrument everything" principle — every failure is captured, reviewed, and learnable.

### Bulkhead
**What**: Isolate resources (thread pools, connections, memory) per component so failure in one doesn't starve others.
**When**: Multi-tenant systems, mixed workloads (fast + slow), shared infrastructure.
**Philosophy**: "Platform thinking" — tenants/components shouldn't affect each other's reliability.

### Self-Healing
**What**: Automated recovery from failures without human intervention.
**Examples**: K8s pod restart, connection pool refresh, auto-scaling, health check-driven recovery.
**Philosophy**: "Design for absence" — the system fixes itself when no one is watching.

### Chaos Engineering
**What**: Proactively inject failures to test and improve system resilience.
**When**: High-reliability requirements, mature observability practice, post-incident improvement.
**Philosophy**: "Instrument everything" — you don't know your system's failure modes until you exercise them.

---

## 6. Security Patterns

### Zero-Trust Architecture
**What**: No implicit trust — every request is authenticated, authorized, and encrypted regardless of source.
**When**: Any system handling sensitive data, multi-service architectures, regulated environments.
**Implementation**: mTLS for service-to-service, OAuth2/OIDC for user auth, policy-based access control.
**Philosophy**: "Design for absence" — even if the perimeter is breached, internal trust isn't automatic.

### API Gateway
**What**: Single entry point for API traffic, handling auth, rate limiting, routing, and logging.
**When**: Multiple backend services, public APIs, need centralized auth/rate-limiting.
**Tradeoffs**: Reduces client complexity, adds a hop and potential bottleneck.
**Philosophy":** Good for "platform building" — a single contract for consumers, even as backend evolves.

### Secret Management (Vault, AWS Secrets Manager, 1Password)
**What**: Centralized, audited, rotated storage of secrets (API keys, database passwords, certificates).
**When**: Any system with secrets — which is to say, every system.
**Philosophy":** Never hardcode secrets. Automate rotation. Audit access.

---

## 7. Observability Patterns

### Structured Logging
**What**: Logs as structured data (JSON), not free text, with consistent fields (timestamp, level, service, trace_id, user_id).
**When**: Every system. Structured logs are machine-parseable, searchable, and aggregatable.
**Philosophy**: "Instrument everything" — logs should answer "what happened, when, and in which context."

### Distributed Tracing (OpenTelemetry)
**What**: Trace requests across service boundaries with span context propagation.
**When**: Microservices, event-driven systems, any request that crosses process boundaries.
**Philosophy**: Without tracing, debugging distributed systems is guesswork. Tracing turns guesswork into evidence.

### Metrics (RED / USE)
**What**: Three golden signals per service — Rate (requests/sec), Errors (failed requests), Duration (latency). Or per resource: Utilization, Saturation, Errors.
**When**: Every system in production.
**Philosophy**: "What you don't measure, you can't improve." Start with RED for services, USE for infrastructure.

### SLOs / SLIs / SLAs
**What**: Service Level Indicators (measured metrics), Objectives (targets), Agreements (contractual).
**When**: Any system with documented reliability expectations.
**Philosophy":** Define what "good" looks like in quantified terms. Burn rate alerts tell you when you're about to miss your target, not after.

---

## 8. Platform & DX Patterns

### Backstage / Developer Portal
**What**: Internal developer portal that aggregates services, documentation, CI/CD, and infrastructure.
**When**: Multiple services (>10), multiple teams, need for a service catalog and standard templates.
**Philosophy**: "Build platforms" — a developer portal is the platform for your internal developers.

### Internal Developer Platform (IDP)
**What**: A set of tools and services that abstract infrastructure complexity, letting developers self-serve.
**When**: Platform team exists, multiple product teams, need for standardized deployment and infrastructure patterns.
**Philosophy**: The ultimate expression of "build platforms, not point solutions." The IDP is your "franchise prototype."

### ADRs (Architecture Decision Records)
**What**: Lightweight documents capturing architectural decisions and their rationale.
**When**: Every project with more than one developer.
**Format**: Title, status, context, decision, consequences, alternatives considered.
**Philosophy":** "Design for absence" — months later, someone (possibly not you) needs to understand why a decision was made.

### DDD (Domain-Driven Design)
**What**: Design software around the domain model, with ubiquitous language, bounded contexts, and aggregates.
**When**: Complex business domains where shared understanding between domain experts and developers is critical.
**Philosophy":** "Build platforms" — the domain model is the platform for business logic. Ubiquitous language means everyone speaks the same vocabulary.

### Event Sourcing + CQRS
**What**: Store state changes as an event log (event sourcing). Separate read models from write models (CQRS).
**When**: Complex audit requirements, need to query past state, multiple read representations of the same data.
**Tradeoffs**: Powerful but complex. Event schema evolution is hard. Read model rebuilding needs careful management.
**Philosophy**: The purest "what happened" (event sourcing) + "what's useful now" (CQRS) separation.

### 12-Factor App
**What**: Methodology for building SaaS applications: codebase, dependencies, config, backing services, build/release/run, processes, port binding, concurrency, disposability, dev/prod parity, logs, admin processes.
**When**: Cloud-native applications — follow these by default.
**Philosophy**: Not a pattern to opt into — these are baseline best practices for modern cloud applications.

---

## 9. Agent & LLM Architecture Patterns

### Single Agent
**What**: One LLM with a set of tools. No orchestration layer — the LLM decides how to use tools to accomplish the task.
**When**: Simple question-answering, single-purpose automation (data extraction, classification, summarization, content generation), chat interfaces.
**Tradeoffs**: Simple to build and test. Limited to what a single LLM call can accomplish. No parallel work. The LLM's reasoning quality is the ceiling.
**System thinking**: "Automate decisions" — encode judgment in the tool design and prompt, not in orchestration code.

### Supervisor / Subagent
**What**: A supervisor agent delegates tasks to specialized subagents. Subagents return results; the supervisor synthesizes.
**When**: Multi-step complex tasks, tasks requiring different expertise domains, when you need human-in-the-loop at a coordination level.
**Tradeoffs**: Powerful but complex. Supervisor prompt quality is critical. Subagents need clear, bounded tasks. Adds latency (sequential delegation).
**System thinking**: "Build platforms" — the supervisor is the platform; subagents are the modular capabilities. Each can be evolved independently.

### Swarm / Fan-Out
**What**: Many agents work in parallel on independent units of work, then results are aggregated. Like map-reduce for agents.
**When**: Batch processing many items (process 1000 support tickets), research with multiple angles (investigate 5 competitors), data enrichment at scale.
**Tradeoffs**: Embarrassingly parallel — scales well. No inter-agent coordination. Aggregation step can be a bottleneck. Each subagent needs complete context.
**System thinking**: The design-for-absence pattern — you define the work units and aggregation; the swarm executes without oversight. "Automate decisions at scale."

### Pipeline (Chain)
**What**: Sequential chain of agents where each agent's output feeds the next agent's input. Like an assembly line.
**When**: Multi-stage transformation (extract → classify → enrich → format → store), document processing pipelines, ETL for unstructured data.
**Tradeoffs**: Each stage has a clear responsibility. Total latency = sum of each stage. A failure in any stage breaks the pipeline. Intermediate outputs need schema contracts.
**System thinking**: "Instrument everything" — each stage should emit metrics on throughput, quality, and failure rate. The pipeline is observable by construction.

### Collaborative
**What**: Multiple agents work together on the same task, sharing context and debating approaches. Like a panel of experts.
**When**: Complex reasoning that benefits from diverse perspectives, quality review (one agent generates, another critiques), consensus-based decisions.
**Tradeoffs**: High quality but expensive (multiple LLM calls). Requires careful context management. Can get stuck in loops or "agree to disagree."
**System thinking**: "Automate decisions" — the debate/collaboration pattern is a decision-making system, not just a task execution system.

### Agent-as-a-Tool
**What**: An agent is exposed as a tool that another agent can call. Agents can nest arbitrarily.
**When**: Composable agent capabilities, when an agent's internal complexity should be hidden from consumers, when different agents need different models/configs.
**Tradeoffs**: Maximum modularity. Agents can be developed, tested, and deployed independently. Deep nesting increases latency and can cause confusing error chains.
**System thinking**: "Build platforms" — agents are platform capabilities. Other agents (and eventually humans) consume them through well-defined interfaces.

### RAG (Retrieval-Augmented Generation)
**What**: Agent retrieves relevant context from a knowledge base before generating a response. The retrieval grounds the LLM's output in facts.
**When**: Question-answering over private documents, chatbots that need to reference specific knowledge, reducing hallucination in data-sensitive domains.
**Key design decisions**:
- **Chunking strategy**: How to split documents (semantic vs. fixed-size, overlap, metadata attachment)
- **Embedding model**: Choice of model (open-source vs. API), dimensionality, multilingual support
- **Vector database**: Scale requirements (Pinecone, Weaviate, Qdrant, pgvector), filtering, hybrid search
- **Retrieval strategy**: Top-K, hybrid (dense + sparse), re-ranking, multi-query, parent-document retrieval
- **Context window management**: How much context to include, truncation strategy, relevance filtering
**System thinking**: "Design for absence" — the knowledge base makes the agent authoritative on topics the creator didn't personally encode. "Instrument everything" — track retrieval quality (precision, recall, context relevance).

### Agent Memory Patterns
**What**: How an agent remembers and uses information across interactions.
**Options**:
- **Conversation buffer**: Raw message history (simple, expensive for long conversations)
- **Sliding window**: Keep last N messages (cheap, loses older context)
- **Summarized memory**: Periodically summarize (retains gist, loses detail)
- **Vector memory**: Store past interactions as embeddings, retrieve relevant ones (scales well, requires embedding pipeline)
- **Structured memory**: Extract and store facts in a structured format (key-value, knowledge graph) (queryable, harder to maintain)
**System thinking**: "Automate decisions" — the memory system decides what to remember and what to forget without the user managing it.

### Agent Guardrails
**What**: Safety and quality boundaries around agent behavior.
**Types**:
1. **Input guardrails**: Validate user input before it reaches the LLM (PII detection, prompt injection detection, topic filtering, rate limiting)
2. **Output guardrails**: Validate LLM output before it reaches the user (content moderation, fact-checking, format validation, safety checks)
3. **Behavioral guardrails**: Constrain what the agent can do (tool access control, escalation thresholds, cost limits, human-in-the-loop triggers)
**System thinking**: "Design for absence" — guardrails are the automated safety net that works when no human is monitoring. "Instrument everything" — every guardrail firing is a signal.

### LLM Routing & Provider Strategy
**What**: How to choose which LLM to use for each request.
**Strategies**:
- **Single provider**: One model for everything (simple, single point of dependency)
- **Fallback chain**: Try Claude → try GPT → try open-source (resilient, variable latency)
- **Cheapest-first**: Try the cheapest model that can handle the task, escalate on failure (cost-optimized, complex routing logic)
- **Task-specific routing**: Use different models per task (e.g., GPT-4 for reasoning, Claude for code, a smaller model for classification)
**System thinking**: "Automate decisions" — the routing system makes cost/quality tradeoffs without manual intervention. "Instrument everything" — track cost per request, quality per model, latency per provider.

## Decision Heuristics

Use these rules of thumb when the user's context is unclear:

- **When in doubt, start with a modular monolith + PostgreSQL + REST API.** It handles 80% of use cases and you can evolve from there.
- **Add async messaging only when you have a clear reason** (decoupling, multi-step workflow, audit trail). Don't add it because it "might be useful later."
- **Choose technology that your team knows.** The best architecture is one your team can operate effectively.
- **Optimize for change, not for performance.** Requirements will change more than traffic patterns.
- **If a pattern doesn't solve an immediate, concrete problem, don't adopt it.** Architectural complexity is a liability, not an asset.
- **For agents, start with a single managed LLM + minimal tools.** Add orchestration, guardrails, and multi-agent patterns only as concrete needs arise.
- **Evaluations come before deployment.** Don't ship an agent without an eval dataset. You can't improve what you can't measure.
- **Cost is a first-class concern for agent systems.** Track cost per run from day one. An agent that returns great results but costs $5/call isn't production-ready.
