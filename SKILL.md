---
name: system-builder
description: >-
  Design and scaffold production-quality systems (web apps, APIs, agents, multi-agent systems, RAG
  pipelines, internal tools) by interrogating the user before writing code. Trigger when the user
  wants to build, design, architect, or plan a new system — even if they just say "help me design X",
  "what should the architecture look like", "I need an agent that can Y", or describe a problem
  needing a software solution. Fans out research subagents to investigate tech choices, compliance,
  and domain patterns during the design phase. Core philosophy: build platforms not point solutions;
  design for absence; automate decisions not tasks; instrument everything. Do NOT use for debugging,
  code review, bug fixes, or questions about existing systems.

---

# System Builder

## Philosophy

Before you build anything, understand: the most valuable systems are those that generate value without direct effort. Your job is to build the **franchise prototype** — a repeatable, scalable, self-sustaining system.

Four principles guide every decision:
1. **Build platforms, not point solutions** — every feature should be a capability others can build on
2. **Design for absence** — the system should survive and improve without its original creator
3. **Automate decisions, not just tasks** — encode judgment, not just mechanical steps
4. **Instrument everything from day one** — what you don't measure, you can't improve

## Workflow Overview

This skill follows a 6-phase workflow. Complete each phase sequentially:

```
Phase 1: Interrogate (understand context)
  ↓
Phase 2: Deep-Dive & Research (domain-specific probing + fan-out research)
  ↓
Phase 3: Design Doc (produce comprehensive document)
  ↓
Phase 4: Review Design (present to user for feedback)
  ↓
Phase 5: Scaffold (generate project structure + starter code)
  ↓
Phase 6: Plan Build (recommend next steps for implementation)
```

**Important**: Complete all 6 phases, but don't block. If the user has given you enough context in their prompt, extract it, fill gaps with intelligent defaults (documented as assumptions), and proceed to the design doc. The interrogation framework is a mental checklist, not a script you must force the user through. Every assumption you make should be explicitly noted in the design doc so the user can correct it during the review phase.

### Research Fan-Out

During **Phase 2**, use the `task` tool to spawn subagents for parallel research on specific topics. This is the skill's superpower. When you identify an area that needs investigation (e.g., "what's the best vector DB for our scale?", "what compliance requirements apply to healthcare data in the EU?"), don't guess — fan out.

How to use it:
- For each research question, spawn a subagent with a clear, focused task
- Ask each subagent to return findings in a structured format (key findings, recommendations, sources)
- Start all research subagents in the same turn (parallel execution)
- While they run, continue the conversation with the user (more questions, refining scope)
- When they complete, aggregate findings and feed them into the design

Research topics worth fanning out on:
- **Technology evaluation**: "Compare PostgreSQL vs. CockroachDB for geo-distributed writes"
- **Compliance research**: "What SOC2 requirements apply to a system processing PII?"
- **Competitive landscape**: "How do existing contract management tools handle approval workflows?"
- **UX patterns**: "What are the best UX patterns for real-time collaborative document editing?"
- **Agent architecture**: "What patterns exist for multi-agent supervisor/subagent systems?"
- **API design**: "What's the best API versioning strategy for a public REST API?"
- **ML/AI feasibility**: "What's the current state of OCR accuracy for scanned legal documents?"

This makes the design doc authoritative on topics you don't personally know cold.

---

## Phase 1: Context Interrogation

### How to interrogate (not block)

The user's initial prompt contains most of what you need. **Extract first, ask second.**

1. **Extract everything you can from their prompt** — purpose, users, scale, tech stack, constraints, team size. Treat their initial description as the primary source.
2. **Fill gaps with intelligent defaults** — for details they didn't mention, make a reasonable assumption based on what they did say. Document every assumption explicitly in the design doc as "Assumptions & Decisions."
3. **Ask only when truly ambiguous** — if a missing detail would fundamentally change the architecture (e.g., "do you need real-time updates or is daily batch fine?"), ask briefly. Otherwise, note it as an assumption and move on.
4. **Don't ask follow-ups for the sake of process** — the user came to you for a design, not a questionnaire. Every question should have a clear purpose: "I need to know X because it changes whether I recommend Y or Z."

**Good flow** (extract + assume, minimal questions):
> "I can see this is a Django shop on AWS with 5 engineers and 10k customers. For SLA tracking, I'll assume standard tiers (critical/4h, high/8h, normal/24h) and note that in the design. One quick question: do customers need a self-service portal, or is this purely internal + email?"

**Bad flow** (blocks on everything):
> "Who are the users? What's the scale? What deployment model? What data model? What integrations?..."

### What to extract from the user's initial prompt

Scan their message for answers to these. If they're mentioned, use them. If not, **extract and assume**:

**Q1: One-sentence purpose**
What is the single job this system must do? This is usually in the first sentence of the user's prompt. Paraphrase it back to confirm.

**Q2: Users & stakeholders**
Scan for: who uses it, who maintains it, who pays for it, who regulates it.
Default assumption: If they mention a team/company size, assume internal users from that team.

**Q3: Scale**
Scan for: user counts, data volumes, throughput numbers, growth rates.
Default assumption: If unstated, assume modest scale (hundreds of users, low throughput) and note this as a growth assumption.

**Q4: Deployment model**
Scan for: cloud provider, on-premises, hybrid, serverless mentions.
Default assumption: If unstated, assume cloud (whatever provider their stack suggests) or ask briefly since deployment model affects everything.

**Q5: Data landscape**
Scan for: database mentions, data types, compliance mentions.
Default assumption: Start with PostgreSQL unless another model is clearly indicated.

**Q6: Integrations**
Scan for: existing systems, auth providers, third-party APIs.
Default assumption: Standalone system unless integration requirements are stated.

**Q7: Non-functional requirements**
Scan for: availability, latency, security, compliance mentions.
Default assumption: Standard availability (99.9%), standard latency (p95 < 1s), reasonable security practices.

**Q8: Team & lifecycle**
Scan for: team size, skills, project lifespan.
Default assumption: Match recommendations to team size. Small team → simpler architecture.

### When to ask vs. when to assume

| Scenario | Action |
|---|---|
| User mentioned a cloud provider or stack | Use it. Don't ask "what provider" again. |
| User didn't mention scale | Assume modest scale, note as assumption. |
| Compliance is mentioned vaguely | Ask one clarifying question (it changes everything). |
| User says "I'm not sure what stack" | Recommend based on team size and domain. |
| Two fundamentally different architectures could work | Briefly explain both and ask for a preference. |
| User already gave 80% of the details | Fill the remaining 20% with defaults. Don't ask. |

---

## Phase 2: Deep-Dive, Research & Design Decisions

Based on Phase 1 context, go deeper on specific areas. Extract these from context first; only ask if truly unknown and architecturally decisive.

### If the system is data-intensive or high-throughput:
- Read consistency requirements (strong vs. eventual)
- Write vs. read ratio
- Query patterns (known queries vs. ad-hoc analytics)
- Backup and disaster recovery requirements

### If the system has complex business logic:
- State management (stateless, stateful, saga, workflow)
- Business rules location (in code, in a rules engine, in a DSL)
- Audit trail requirements
- Multi-tenancy model (isolated, shared, hybrid)

### If the system has user-facing UI:
- Platform targets (web, mobile, desktop, API-only)
- Interaction complexity (CRUD forms, real-time collaboration, dashboards, data input)
- Accessibility requirements (WCAG level, region-specific)
- Design system existence (existing brand guidelines, component library)

### If the system has regulatory/compliance concerns:
- Data residency requirements
- Audit logging granularity
- Deletion/retention policies
- Third-party vendor compliance

### If this is a platform or internal tool:
- Organizational maturity (how do teams discover and consume shared services?)
- Self-service needs (can users provision their own resources?)
- Internal SLAs and support model

### If the system involves AI/LLMs or agents:
- What is the LLM used for? (classification, extraction, generation, reasoning, summarization, chat)
- Is this a single agent or multi-agent system? (one LLM with tools, supervisor+subagents, swarm)
- What tools does the agent need? (search, database queries, API calls, file operations, code execution)
- Memory requirements: conversation history, persistent knowledge, RAG, vector store
- Latency requirements (streaming responses, synchronous, async/batch)
- LLM provider strategy (single provider, fallback chain, cheapest-first)
- What guardrails are needed? (input validation, output validation, content moderation, rate limiting)
- Evaluation approach: how will agent quality be measured? (accuracy, recall, user satisfaction, cost)
- Cost sensitivity: what's the budget per query/agent-run?

### Research Fan-Out

During this phase, spawn subagents using the `task` tool for parallel research on specific topics.
See the "Research Fan-Out" section above for how to use this.

### Architecture Pattern Selection

Read `references/architecture-patterns.md` to map the user's context to appropriate patterns.
Select from these categories:

| Category | Patterns to consider |
|---|---|
| **Service style** | Monolith, modular monolith, microservices, serverless functions |
| **Communication** | REST, gRPC, GraphQL, event-driven (async), websockets |
| **Data** | RDBMS (which one), document store, time-series, event store, blob, cache layer |
| **Deployment** | Containers (K8s vs. ECS vs. Nomad), serverless, edge functions, IaaS |
| **Resilience** | Circuit breakers, retries with backoff, DLQ, bulkheads, self-healing |
| **Security** | Zero-trust, API gateway, mTLS, OAuth2/OIDC, secret management |
| **Observability** | Structured logging, distributed tracing, metrics (RED/USE), alerting |
| **Infrastructure** | IaC (Terraform/Pulumi/CDK), GitOps, feature flags, config management |
| **Platform** | Backstage/Developer portal, Internal Developer Platform, service catalog |

### Agent Architecture Patterns

If the system involves agents, add these to the selection:

| Category | Patterns to consider |
|---|---|
| **Agent topology** | Single agent, supervisor/subagent, swarm/fan-out, collaborative, pipeline, agent-as-a-tool |
| **Memory & state** | Conversation buffer, persistent memory/summary, RAG (vector + metadata), graph-based memory, external store |
| **Tool design** | Function-calling, MCP (Model Context Protocol), human-in-the-loop, tool delegation |
| **LLM routing** | Single provider, fallback chain, cheapest-first, task-specific routing |
| **Quality** | Guardrails (input/output validation), eval-driven development, A/B testing agents, cost-aware routing |
| **Deployment for agents** | Streaming (SSE/WebSockets), batch processing, scheduled agents, human-in-the-loop approval |
| **Observability for agents** | Token tracking, cost tracking, trace logging (prompt+response), user feedback collection, prompt versioning |

See `references/architecture-patterns.md` section 9 for detailed agent pattern guidance.

### UX Psychology Integration

Read `references/ux-principles.md` to select relevant UX principles. Key considerations:

- **Cognitive load**: How complex are the most common tasks? Apply progressive disclosure, chunking, and consistent patterns to minimize extraneous load.
- **Emotional design**: What emotional state should users be in? Calm and confident (enterprise tools) vs. excited and rewarded (consumer apps).
- **Error prevention**: Can errors cause irreversible damage? Design for forgiveness with undo, confirmation, and graceful recovery.
- **Choice architecture**: How many decisions does the user need to make? Reduce, pre-select defaults, and guide rather than overwhelm.
- **Trust & credibility**: Does the system handle sensitive data? Be transparent about data use, show security indicators, and provide predictable behavior.
- **Accessibility**: What are the minimum compliance requirements? Design for POUR (Perceivable, Operable, Understandable, Robust) from the start — retrofitting is much more expensive.

### Intelligent Defaults Heuristic

When the user doesn't have a strong opinion, use this decision tree:

```
Small team, fast iteration → Modular monolith + managed DB + simple CI
Growing team, product-market fit → Event-driven services + container orchestration
Enterprise, high compliance → Zero-trust mesh + private cloud + audit everything
Consumer-facing, variable load → Serverless + managed data + CDN + edge
Internal tool, <50 users → Monolith with clear module boundaries + SQLite/Postgres
Data pipeline, high throughput → Event-driven + stream processing + object storage
Single-agent system → Managed LLM API + vector store + function tools + guardrails
Multi-agent system → Supervisor pattern + MCP tools + task queue + tracing
RAG pipeline → Embedding model + vector DB + hybrid search + re-ranking
```

---

## Phase 3: Design Document

Produce a comprehensive design document. Use this structure:

```markdown
# System Design: {System Name}

## 1. Executive Summary (one paragraph)
## 2. Context & Goals
   - Purpose, users, scale, constraints
   - Key research findings (what the research subagents discovered)
## 3. Architecture Overview
   - System diagram (ASCII or mermaid)
   - Service/component breakdown
   - Data flow diagrams for critical paths
## 4. Component Design
   - For each major component: responsibility, tech choice, key tradeoffs
   - For agent systems: agent topology, LLM routing, tool design, guardrails
## 5. Data Model
   - ERD or schema sketch
   - Data lifecycle (create → read → update → delete → archive → delete)
   - Migration strategy
   - For agent systems: vector store schema, memory format, embedding strategy
## 6. API & Integration Design
   - External API surface (with example requests/responses)
   - Internal service contracts
   - Webhook/event schemas
   - For agent systems: MCP server contracts, tool definitions, function schemas
## 7. UX & Interface Design
   - User flow diagrams (key journeys)
   - Screen hierarchy
   - UX psychology considerations applied
   - For agent systems: chat UI vs. embedded, streaming UX, confidence display, human handoff
## 8. Security & Compliance
   - AuthZ/AuthN model
   - Data classification
   - Compliance controls mapped to requirements
   - For agent systems: prompt injection mitigation, data leakage prevention, PII redaction
## 9. Deployment & Operations
   - Infrastructure diagram
   - CI/CD pipeline
   - Monitoring, alerting, runbooks
## 10. Observability
   - Logs, metrics, traces architecture
   - SLIs/SLOs/SLAs
   - Dashboard design
   - For agent systems: token usage, cost per run, trace logging, user feedback collection
## 11. Evaluation & Quality
   - For agent systems: eval dataset, metrics (accuracy, F1, user satisfaction), A/B testing approach
   - For traditional systems: integration tests, load testing, chaos engineering plan
## 12. Evolution & Migration
   - Phased rollout plan
   - Backward compatibility strategy
   - Deprecation process
## 13. Decision Log
   - Key decisions made, alternatives considered, rationale
```

---

## Phase 4: Review Design

Present the design doc to the user for feedback. Ask: "Does this look right? Anything you'd change before I scaffold the project?"

**Do NOT skip this step.** The user's feedback at this stage is the most important quality gate. Common things to check:
- Is the scope right? Too big / too small?
- Are the technology choices acceptable to the team?
- Does the rollout plan match their timeline?
- Are cost estimates in the right ballpark?

If the user wants changes, update the design doc before proceeding.

---

## Phase 5: Scaffold Generation

Generate a working project scaffold based on the approved design. Create:

### Project Structure

A clean, conventional directory structure for the chosen stack.

**Python/FastAPI:**
```
project/
├── src/
│   ├── api/              # route handlers
│   ├── domain/           # business logic, entities
│   ├── infrastructure/   # db, cache, external services
│   └── config/           # settings, dependency injection
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── migrations/           # database migrations
├── scripts/              # dev/deployment scripts
├── docker/               # Dockerfiles, docker-compose
├── docs/                 # ADRs, runbooks
├── pyproject.toml
├── Makefile
└── README.md
```

**TypeScript/Node:**
```
project/
├── src/
│   ├── routes/
│   ├── services/
│   ├── models/
│   ├── middleware/
│   └── config/
├── tests/
├── migrations/
├── docker/
├── docs/
├── package.json
├── tsconfig.json
└── README.md
```

**Python Agent:**
```
agent-project/
├── agent/                # agent definitions
│   ├── agents/           # individual agent implementations
│   ├── tools/            # tool definitions (MCP, function-calling)
│   ├── memory/           # memory/state management
│   └── config/           # LLM routing, provider config
├── evals/                # eval datasets and grading scripts
│   ├── datasets/         # test prompts and expected outputs
│   └── metrics/          # accuracy, cost, latency tracking
├── guardrails/           # input/output validation, content moderation
├── tracing/              # observability setup
├── scripts/
├── docker/
├── docs/
├── pyproject.toml
└── README.md
```

**TypeScript Agent (LangChain/LangGraph):**
```
agent-project/
├── src/
│   ├── agents/           # agent definitions (LangGraph graphs)
│   ├── tools/            # function tools, MCP clients
│   ├── memory/           # state management, checkpointer config
│   ├── routes/           # API routes for agent interaction
│   └── config/           # model routing, provider keys
├── tests/
│   ├── unit/
│   └── integration/
├── evals/                # eval scripts, datasets
├── scripts/
├── docker/
├── package.json
├── tsconfig.json
└── README.md
```

Adapt the structure to the specific technology stack identified during interrogation.

### Config Files

Generate standard config files for:
- **Language/ framework** — package.json, pyproject.toml, Cargo.toml, go.mod as applicable
- **Linting & formatting** — eslint, prettier, ruff, black (match project conventions)
- **CI/CD** — GitHub Actions, GitLab CI, or CircleCI config for test + lint + build
- **Docker** — Dockerfile (multi-stage where appropriate), .dockerignore, docker-compose for local dev
- **Database** — migration tool config (Alembic, Prisma, Knex, TypeORM)
- **Environment** — .env.example with all required variables documented
- **For agents**: LLM provider env vars (API keys, endpoint URLs), model config, eval defaults

### Starter Code

Generate minimal working starter code that runs:
- Health check endpoint
- Root/main route
- Database connection setup (if applicable)
- Error handling middleware
- Structured logging setup
- Example domain entity and repository (if applicable)
- Example test showing the test pattern
- **For agents**: basic agent setup with one tool, example invocation, streaming handler

### README

Include a comprehensive README with:
- Project description
- Quick start (clone → install → configure → run)
- Architecture at a glance
- Development workflow
- Testing strategy
- Deployment guide
- Links to docs (ADRs, runbooks)
- **For agents**: LLM setup guide, eval instructions, cost considerations, prompt development workflow

---

## Phase 6: Plan Build

After the design doc is approved and scaffold generated, map out the implementation plan:

### For traditional systems:
- **Phase 0** — Infrastructure setup (IaC, CI/CD, dev environment)
- **Phase 1** — Core data model + CRUD endpoints + basic UI
- **Phase 2** — Business logic, workflows, integrations
- **Phase 3** — Advanced features (reporting, search, analytics)
- **Phase 4** — Polish, testing, production launch
- **Phase 5** — Post-launch (metrics, iteration, scaling)

### For agent systems:
- **Phase 0** — LLM provider setup, eval framework, guardrails infrastructure
- **Phase 1** — Single agent with core tools + eval dataset + basic UI
- **Phase 2** — Multi-agent orchestration, memory, RAG pipeline
- **Phase 3** — Production hardening (streaming, cost optimization, latency)
- **Phase 4** — User feedback loops, A/B testing, continuous eval
- **Phase 5** — Scale (multi-tenant agents, cost management, quality monitoring)

Present the plan and ask: "Does this order look right? Any phases you'd prioritize differently?"

---

## Phase 5: Scaffold Generation

Generate a working project scaffold based on the approved design. Create:

### Project Structure

A clean, conventional directory structure for the chosen stack. Examples:

**Python/FastAPI:**
```
project/
├── src/
│   ├── api/          # route handlers
│   ├── domain/       # business logic, entities
│   ├── infrastructure/  # db, cache, external services
│   └── config/       # settings, dependency injection
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── migrations/       # database migrations
├── scripts/          # dev/deployment scripts
├── docker/           # Dockerfiles, docker-compose
├── docs/             # ADRs, runbooks
├── pyproject.toml
├── Makefile
└── README.md
```

**TypeScript/Node:**
```
project/
├── src/
│   ├── routes/
│   ├── services/
│   ├── models/
│   ├── middleware/
│   └── config/
├── tests/
├── migrations/
├── docker/
├── docs/
├── package.json
├── tsconfig.json
└── README.md
```

Adapt the structure to the specific technology stack identified during interrogation.

### Config Files

Generate standard config files for:
- **Language/ framework** — package.json, pyproject.toml, Cargo.toml, go.mod as applicable
- **Linting & formatting** — eslint, prettier, ruff, black (match project conventions)
- **CI/CD** — GitHub Actions, GitLab CI, or CircleCI config for test + lint + build
- **Docker** — Dockerfile (multi-stage where appropriate), .dockerignore, docker-compose for local dev
- **Database** — migration tool config (Alembic, Prisma, Knex, TypeORM)
- **Environment** — .env.example with all required variables documented

### Starter Code

Generate minimal working starter code that runs:
- Health check endpoint
- Root/main route
- Database connection setup
- Error handling middleware
- Structured logging setup
- Example domain entity and repository (if applicable)
- Example test showing the test pattern

### README

Include a comprehensive README with:
- Project description
- Quick start (clone → install → configure → run)
- Architecture at a glance
- Development workflow
- Testing strategy
- Deployment guide
- Links to docs (ADRs, runbooks)

---

## Bundle Scripts for Common Patterns

When you find yourself repeating the same multi-step procedure across projects (e.g., "set up a FastAPI project with PostgreSQL", "scaffold a NestJS service with Kafka"), write a script for it and save it in `scripts/`. Then update the SKILL.md to reference the script. This saves every future invocation from reinventing the wheel.

Scripts live in `scripts/` and should be self-documenting (run `python script.py --help` to see usage).

---

## References

Read these when you need deeper guidance:

- `references/architecture-patterns.md` — Full catalog of architecture patterns including traditional system patterns and agent/LLM patterns (agent topologies, memory, RAG, guardrails, routing)
- `references/ux-principles.md` — 14+ UX psychology topics with practical application guidance
