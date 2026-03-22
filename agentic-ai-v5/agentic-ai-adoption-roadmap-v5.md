# 🚀 Agentic AI Adoption Roadmap for the SDLC

> **From Copilot to Autonomous Pipelines — A Four-Phase Engineering Strategy**

---

| | |
|---|---|
| 📄 **Document** | Agentic AI Adoption Roadmap v3.1 |
| 👤 **Document Owner** | Arijit Kundu |
| 🏢 **Domain** | Ocean Shipping & Freight Booking Platform |
| 📅 **Date** | March 2026 |
| 🔖 **Status** | Living Document — Updated Quarterly |

---

## 📋 Quick Summary

This roadmap defines a **four-phase, 12-month strategy** to embed agentic AI across the entire software development lifecycle for our ocean shipping booking platform. It progresses from individual developer augmentation (GitHub Copilot + Claude) through purpose-built workflow agents, into multi-agent orchestration via AWS Step Functions, and ultimately to self-evolving systems powered by vector-embedded institutional knowledge.

**The core insight**: AI adoption is not a tools problem — it's a *workflow architecture* problem. Each phase restructures how code is written, tested, reviewed, and deployed, with measurable baselines captured from day one.

**Key milestones at a glance:**

| Phase | Name | Timeline | Core Outcome |
|-------|------|----------|--------------|
| 🟢 Phase 1 | **Augment** | Months 1–3 | Every developer productive with AI-assisted coding; TDD prompts; MCP foundation; baselines captured |
| 🔵 Phase 2 | **Assist** | Months 4–6 | 9 purpose-built agents handling tests, reviews, docs, data queries, and triage |
| 🟡 Phase 3 | **Orchestrate** | Months 7–9 | Multi-agent pipelines via AWS Step Functions with human-in-the-loop approvals |
| 🔴 Phase 4 | **Evolve** | Months 10–12 | Self-improving knowledge base with vector search, BI intelligence, and feedback loops |

---

## 📊 The Landscape — Why This Matters Now

The industry is at an inflection point. Organizations that treat AI as a developer convenience tool will be outpaced by those that architect it into their engineering systems.

**Current reality for most engineering teams:**

- 🧑‍💻 **Developer adoption** of AI coding assistants has reached ~60-70% at the individual level, but organizational *workflow integration* lags significantly behind
- 🔄 **SDLC bottlenecks** remain in code review queues, test creation backlogs, documentation drift, and cross-system data lookups
- 📉 **Institutional knowledge** lives in Confluence pages that nobody reads, Teams threads that disappear, and the heads of senior engineers who may leave
- 🚢 **Domain-specific complexity** — ocean shipping involves carrier networks, booking workflows, regulatory documents (SI, BL), ERP/TMS integrations, and real-time schedule/rate data that generic AI tools cannot handle without customization

This document provides the structured path from where we are today to where we need to be.

---

## 🟢 Phase 1: Augment (Months 1–3) — Foundation & Baselines

> *"Standardize the floor so innovation can raise the ceiling."*

### 🎯 Phase 1 Objectives

1. Every developer on the team is proficient with Copilot + Claude in daily workflows
2. Capture quantitative baselines for development velocity, test coverage, and code quality
3. Establish the `AGENTS.md` and `*.instructions.md` configuration layer
4. Introduce TDD prompt patterns for AI-assisted Red-Green-Refactor
5. Begin story chunking discipline with AI assistance
6. Stand up the MCP server foundation for session persistence and context loading
7. Product owners and QA actively contributing to AI-assisted workflows

### 📏 Baseline Metrics to Capture (Week 1–2)

Establishing baselines is critical — you cannot prove improvement without measurement. Capture these in the first two weeks and track weekly thereafter:

| Metric | How to Measure | Tool |
|--------|---------------|------|
| ⏱️ **Avg. time from story start → PR submitted** | Jira timestamps (In Progress → In Review) | Jira API / dashboard |
| ⏱️ **Avg. time from PR submitted → merged** | GitHub PR analytics | GitHub API |
| 🔄 **Avg. PR review cycles** (approvals, change-requests) | GitHub PR review history | GitHub API |
| 🧪 **Test coverage %** per module | JaCoCo reports from Jenkins | Jenkins artifacts |
| 🐛 **Defect escape rate** (bugs found after merge) | Jira bug tickets linked to stories | Jira |
| 📝 **Documentation freshness** | Last-updated dates on Confluence pages vs. related code changes | Confluence API |
| 🏗️ **Build + deploy cycle time** | Jenkins pipeline duration | Jenkins |
| 💬 **Context switches per story** | Developer self-report + Jira comment volume | Survey + Jira |
| 🤖 **AI suggestion acceptance rate** | Copilot dashboard metrics | GitHub Copilot metrics |

> 💡 **Why this matters**: In Phase 2, agents will begin handling test generation, code scaffolding, and doc sync. In Phase 4, we target ≥50% SDLC cycle time reduction vs. Phase 1 baselines. Without clean measurements now, those targets are meaningless.

### 🏗️ Layer 1: Custom Instructions — The AGENTS.md Standard

Every root repository and submodule gets an `AGENTS.md` file in its root. This is the single source of truth that tells any AI agent (Copilot, Claude, MCP-connected agents) how to behave in that codebase.

Additionally, use `*.instructions.md` files for **domain-specific or directory-scoped instructions** that supplement the root `AGENTS.md`.

**Project structure example:**

```
mercury-services/                        ← mono-repo root
├── .github/
│   ├── copilot-instructions.md
│   └── prompts/
│       ├── tdd-red-green-refactor.md
│       ├── code-review-checklist.md
│       ├── story-chunking.md
│       └── booking-api-scaffold.md
├── AGENTS.md                            ← root-level AI instructions
├── booking/
│   ├── AGENTS.md                        ← service-specific overrides
│   ├── booking-service.instructions.md  ← booking domain rules
│   ├── src/
│   └── test/
├── platform/
│   ├── AGENTS.md
│   ├── src/
│   └── test/
├── shipping-instructions/
│   ├── AGENTS.md
│   ├── si-validation.instructions.md    ← SI/BL field validation rules
│   ├── edi.instructions.md              ← EDI message format rules
│   └── src/
├── rate-engine/
│   ├── AGENTS.md
│   ├── pricing.instructions.md          ← rate calculation business logic
│   └── src/
└── docs/
    └── architecture/
```

**Example `*.instructions.md` — `booking-service.instructions.md`:**

```markdown
# Booking Service Instructions

## Context
This service manages ocean shipping bookings from shippers and freight
forwarders through our carrier network. It is the core transactional system
of the platform, handling the full booking lifecycle from quote to cargo
delivery, supporting FCL, LCL, RoRo, breakbulk, and specialty cargo.

## Booking Lifecycle
Quote → Book → Confirm → Amend → SI Submission → BL Issuance → Cargo Movement → Delivery

## Key Domain Concepts
- Cargo movements are tracked through legs and locations (POL, POD, T/S ports)
- Package and container descriptions follow industry-standard formats
- Dangerous goods (DG) bookings require additional IMDG classification fields
- Notifications and outbound EDI/email subscriptions go to partners, customers,
  and carriers based on configurable subscription rules

## Rules for AI Agents
- **Carrier resolution**: Resolve carrier by SCAC code via CarrierRegistry service.
  Never assume carrier from name alone — always resolve through the registry.
- **Booker resolution**: Resolve booker identity (shipper vs forwarder vs agent)
  through BookerProfile. Booker type affects rate visibility and amendment rights.
- **Alias resolution**: Customers and partners may have aliases across systems.
  Always resolve through the AliasService before creating or updating records.
- **Enrichment of booking attributes**: On booking creation, auto-enrich:
  - Package type → standardized UN/CEFACT package code
  - Container type → ISO 6346 container size/type code
  - Locations → UN/LOCODE resolution for all ports and terminals
- **Subscription rules**: Each booking triggers notification subscriptions
  based on: customer preferences, carrier requirements, and trade lane rules.
  Use SubscriptionEngine — never hardcode notification logic.
- **Preferences and customizations**: Customers may have org-level booking
  preferences (default container type, default incoterms, preferred carriers).
  Always check CustomerPreferences before applying system defaults.

## Testing
- Mock carrier responses using fixtures in test/fixtures/carriers/
- Booking creation tests must cover: FCL, LCL, DG, RoRo scenarios
- Amendment tests must validate: state machine transitions, rate recalculation
- Integration tests use testcontainers for MySQL + LocalStack for SQS/S3
```

**Example — `si-validation.instructions.md`:**

```markdown
# Shipping Instructions Validation Rules

## Context
Shipping Instructions (SI) are submitted by shippers and must be validated
before generating a Bill of Lading (BL). Fields vary by carrier and trade lane.

## Mandatory Fields (all carriers)
- Shipper name + address, Consignee name + address
- Port of Loading, Port of Discharge
- Container number(s), Cargo description, Weight (KGS)
- HS Code (6-digit minimum)

## AI Agent Rules
- Validate against CarrierSIProfile for carrier-specific required fields
- Flag missing HS codes as blocking errors, not warnings
- Cross-reference container numbers against booking confirmation
- Never auto-approve SI — always route to ops team for final check
```

### 🔌 MCP Server Foundation (Phase 1)

The Model Context Protocol (MCP) is the integration backbone that enables AI agents to connect to our systems through a standardized, stateful protocol. In Phase 1, we establish the foundation; Phases 2–4 build progressively on it.

**What is MCP?**

MCP follows a client-host-server architecture where the host application (VS Code, Claude Desktop, or a custom app) manages MCP client connections to one or more MCP servers. Each server exposes tools, resources, and prompts that AI agents can discover and invoke through a stateful JSON-RPC session. Think of it as the "USB-C for AI" — a universal connector that lets any AI model interact with any system through a single, standardized protocol.

**Phase 1 MCP Architecture:**

```
┌─────────────────────────────────────────────────────┐
│  VS Code (Host)                                      │
│  ├── Copilot (MCP Client) ──→ MCP Server: Session    │
│  └── Claude (MCP Client)  ──→ MCP Server: Context    │
│                                                       │
│  MCP Servers (Phase 1 scope):                        │
│  ┌─────────────────────────────────────────┐         │
│  │ 🗂️ Session Server                       │         │
│  │   - Session persistence (DynamoDB)      │         │
│  │   - Context loading from AGENTS.md      │         │
│  │   - Project metadata + file tree        │         │
│  │   - Recent PR context                   │         │
│  └─────────────────────────────────────────┘         │
│  ┌─────────────────────────────────────────┐         │
│  │ 📄 Context Server                       │         │
│  │   - Confluence page retrieval           │         │
│  │   - Jira story/epic context             │         │
│  │   - Team conventions from AGENTS.md     │         │
│  └─────────────────────────────────────────┘         │
└─────────────────────────────────────────────────────┘
```

**What gets built in Phase 1:**

| Component | Description | Storage |
|-----------|-------------|---------|
| 🗂️ **Session Server** | Maintains stateful sessions across IDE restarts. Stores session context (loaded files, recent actions, project state) so agents can resume where they left off | DynamoDB (session table with TTL) |
| 📄 **Context Server** | Retrieves project context from AGENTS.md, Confluence, and Jira. Agents call this to load domain knowledge before generating code | In-memory cache + Confluence/Jira API |
| 🔧 **MCP Config** | VS Code `mcp.json` configuration pointing to local MCP servers | Local config file |

**MCP progression across phases:**

| Phase | MCP Role |
|-------|----------|
| Phase 1 | Session persistence + context loading (foundation) |
| Phase 2 | Each agent becomes an MCP server — TDD agent, Code Review agent, Redshift agent etc. are all MCP tool providers |
| Phase 3 | Step Functions orchestrate calls across MCP servers; MCP sessions carry cross-agent context |
| Phase 4 | MCP server acts as the telemetry bridge — instrumenting all agent calls with OTel spans, logging I/O to S3, and recording evaluations to RDS |

**Phase 1 MCP demo target**: Session context working (session persistence + context loading) — realistic timeline is **Week 3–4** given integration complexity.

### 🧪 TDD with AI — Red-Green-Refactor Prompt Patterns

In Phase 1, developers use **prompt-driven TDD** — structured prompts that guide Copilot/Claude through the Red-Green-Refactor cycle. This is manual but disciplined.

**The workflow:**

```
┌─────────────────────────────────────────────────────┐
│  Developer writes/describes the requirement          │
│         ↓                                            │
│  🔴 RED: AI generates failing test from requirement  │
│         ↓                                            │
│  🟢 GREEN: AI generates minimal implementation       │
│         ↓                                            │
│  🔵 REFACTOR: AI suggests improvements               │
│         ↓                                            │
│  Developer reviews, adjusts, commits                 │
└─────────────────────────────────────────────────────┘
```

**Example TDD prompt** (stored in `.github/prompts/tdd-red-green-refactor.md`):

```markdown
## Context
I'm working on {{MODULE_NAME}} in our Java/Dropwizard booking platform.
Refer to AGENTS.md for project conventions.

## Requirement
{{PASTE_REQUIREMENT_OR_AC}}

## Task — Red Phase
Generate a JUnit 5 test class that:
1. Tests the happy path for this requirement
2. Tests at least 2 edge cases (null input, invalid state)
3. Tests the error/exception path
4. Uses Mockito for external dependencies
5. Follows our naming: test_{{methodName}}_{{scenario}}_{{expectedResult}}
6. The test MUST fail if run now (no implementation exists yet)

Do NOT write the implementation yet.
```

**Phase 1 clarity on test generation**: In this phase, *developers drive the TDD cycle using prompts*. The AI assists by generating test code and implementation suggestions, but the developer decides what to test, reviews every generated test, and controls the commit. In Phase 2, a dedicated **TDD Scaffold Agent** will automate this cycle end-to-end from Jira acceptance criteria.

### 📐 Story Chunking — Phase 1 (Manual with AI Assist)

Story chunking begins in Phase 1 as a **developer discipline assisted by prompts**, not an automated agent.

**How it works in Phase 1:**

1. Developer pastes the Jira epic or large story into Claude/Copilot
2. Uses the `.github/prompts/story-chunking.md` prompt
3. AI suggests a breakdown into vertical slices (each slice is deployable + testable)
4. Developer reviews, adjusts, creates sub-tasks in Jira manually

**Example prompt** (`.github/prompts/story-chunking.md`):
```markdown
## Story Chunking Prompt
Given this user story/epic, break it into the smallest vertical slices where
each slice:
- Delivers a testable increment of user value
- Can be completed in ≤3 days
- Has clear acceptance criteria
- Can be independently deployed (feature-flagged if needed)
- Includes: API change + business logic + test + doc update

Story to chunk:
{{PASTE_STORY}}
```

In **Phase 2**, the Story Chunking Agent automates this — reading from Jira API, generating sub-tasks, and pre-populating acceptance criteria from Confluence design docs.

### 👥 Role: Product Owners in Phase 1

| Activity | How POs Contribute |
|----------|-------------------|
| 🎯 **Acceptance Criteria Quality** | Write more precise, structured ACs — AI agents downstream depend on clear ACs for test generation and story chunking |
| 📋 **Story Readiness Reviews** | Participate in reviewing AI-suggested story chunks for business validity |
| 📊 **Baseline Validation** | Confirm that velocity/quality baselines reflect actual team performance |
| 🧪 **UAT Feedback Loop** | Flag when AI-generated tests miss business edge cases — this feeds the prompt library |
| 📝 **Confluence Hygiene** | Ensure design docs and requirements in Confluence are current — these become the source for Phase 2 agents |

### 🧑‍🔬 Role: QA / Testing Team in Phase 1

| Activity | How QA Contributes |
|----------|-------------------|
| 🧪 **Test Pattern Library** | Document existing test patterns, edge cases, and regression scenarios |
| 🔍 **Review AI-Generated Tests** | QA reviews tests generated via TDD prompts for coverage gaps and domain accuracy |
| 📏 **Baseline Test Metrics** | Establish current test coverage %, regression suite pass rate, and manual test hours per sprint |
| 🐛 **Bug Pattern Documentation** | Catalog common bug categories — training data for the QA Automation Agent in Phase 2 |
| 🔄 **Cucumber/Selenium Inventory** | Document existing E2E test suites for handoff to the QA Automation Agent |

### ⚡ Phase 1 Quick Wins Timeline

| Timeframe | Milestone | Owner |
|-----------|-----------|-------|
| 📅 **Week 1–2** | VS Code + Copilot configured across team; Claude Opus 4.6 set as model; baseline metrics captured | Tech Lead |
| 📅 **Week 3–4** | `AGENTS.md` authored for root + key submodules; `booking-service.instructions.md` and `si-validation.instructions.md` created; MCP session context demo | Team |
| 📅 **Week 5–6** | `.github/prompts/` library established with TDD, story-chunking, code-review, and booking-scaffold prompts | Team + QA |
| 📅 **Week 7–8** | Story chunking discipline adopted — all new epics are AI-chunked before sprint planning | PO + Team |
| 📅 **Week 9–10** | First sprint retrospective with AI-assisted velocity comparison vs. baseline | Scrum Master |
| 📅 **Week 11–12** | Prompt library refined based on 2 months of usage; team publishes "lessons learned" | Team |

### 📈 Phase 1 Target Metrics (vs. Baseline)

| Metric | Target |
|--------|--------|
| AI suggestion acceptance rate | ≥30% |
| Test coverage delta | +5–10% across instrumented modules |
| PR cycle time (submit → merge) | 15–20% reduction |
| Story-to-PR elapsed time | Baseline established (measured, not yet targeted) |

---

## 🔵 Phase 2: Assist (Months 4–6) — Purpose-Built Agents

> *"Move from prompts to programs. Each agent does one thing excellently."*

### 🎯 Phase 2 Objectives

1. Deploy 9 purpose-built agents, each targeting a specific SDLC bottleneck
2. Customize the VS Code stack with agent-aware extensions and MCP integration
3. Agents generate tests, scaffold code, sync docs, triage tickets, and query data
4. Capture development time improvements vs. Phase 1 baselines
5. Product owners and QA shift from passive reviewers to active agent collaborators

### 🤖 The Nine Phase 2 Agents

#### 1️⃣ TDD Scaffold Agent
**Trigger**: New Jira story moves to "Ready for Dev"  
**Input**: Jira acceptance criteria + relevant `AGENTS.md` + `*.instructions.md`  
**Output**: Complete test class (Red phase) + skeleton implementation (Green phase) + draft PR

#### 2️⃣ Code Review Agent (Three-Layer Structure)
**Trigger**: PR opened or updated  
**Layers**: Structural (architecture, dependencies) → Security (OWASP, SonarQube, CVEs) → Style (AGENTS.md conventions, naming, Javadoc)

#### 3️⃣ Story Chunking Agent (Automated)
**Trigger**: Epic created in Jira OR story estimated at >8 points  
**Output**: Sub-stories in Jira with ACs, story points, and dependency graph

#### 4️⃣ Requirements & Design Doc Agent
**Trigger**: New epic without linked design doc  
**Output**: Draft Confluence design doc with Problem Statement, API Changes, Data Model, Test Strategy, Rollout Plan. Flags gaps like "Missing carrier integration impact."

#### 5️⃣ Confluence Doc Sync Agent
**Trigger**: PR merged touching API contracts, schemas, or config  
**Output**: Updated Confluence pages + Teams notification

#### 6️⃣ Support Ticket Triage Agent
**Trigger**: New Jira support/bug ticket  
**Output**: Classification, priority suggestion, related PRs, SQS/DLQ analysis for booking issues

#### 7️⃣ QA Automation Agent
**Trigger**: PR merged or manual invocation  
**Output**: New/updated Cucumber features + Selenium tests + coverage delta

#### 8️⃣ Guardrails & Security Agent
**Trigger**: Pre-commit hook + PR creation  
**Output**: Secrets scan, OWASP check, container CVE scan. Blocks on Critical/High.

#### 9️⃣ Redshift & Data Request Agent
**Trigger**: Natural language query via MCP session or Teams command  
**Output**: SQL query + results + visualization

Handles both business queries (FCL/LCL splits, carrier performance, booking amendments, SI/BL pipeline, VAS uptake, cargo mix) and engineering queries (SQS consumer status, DLQ analysis, API latency, ERP/TMS health).

### 📈 Phase 2 Target Metrics (vs. Phase 1 Baselines)

| Metric | Target |
|--------|--------|
| ⏱️ Story-to-PR elapsed time | ≥20% reduction vs. Phase 1 |
| 🧪 Test coverage | +10–15% additional increase |
| 📝 Confluence doc freshness | ≤7 days drift from code changes |
| 🔒 Security findings at PR | 100% of PRs scanned |
| 🎫 Support ticket triage time | ≥40% reduction |
| 🤖 Agent-generated code acceptance rate | ≥60% |

---

## 🟡 Phase 3: Orchestrate (Months 7–9) — Multi-Agent Pipelines

> *"Individual agents are useful. Orchestrated agents are transformative."*

### 🏗️ AWS Step Functions — Why and How

Step Functions is the standard AWS orchestration service for multi-step workflows. AWS prescriptive guidance recommends it for controlled, deterministic multi-agent workflows.

**Key capabilities**: Visual workflow, built-in retry/error handling, state management between steps, `waitForTaskToken` for human-in-the-loop, `Parallel` state for concurrent agent execution, JSONata for native data transformation, full audit trail, and cost-effective pricing (~$0.025/1K transitions).

### 🔄 Pipeline: Story-to-Merge

```
📋 Jira Story "Ready"
     ↓
🧩 Story Chunking Agent → Sub-tasks in Jira
     ↓
🧪 TDD Scaffold Agent → Tests + skeleton on branch
     ↓
🧑‍💻 Developer as Solution Architect + Code Arbiter
   AI agents generate implementation code following AGENTS.md
   and *.instructions.md. Developer designs the solution,
   reviews agent-produced code, ensures architectural integrity,
   and makes the final accept/reject decision.
     ↓
┌─── Parallel ────────────────────────────┐
│ 🔒 Security  │ 📐 Code Review           │
│ 🧪 QA Auto   │ 📄 Doc Sync              │
└──────────────────────────────────────────┘
     ↓
🚦 Quality Gate → Pass / Fail
     ↓
⏸️ Human Approval (Teams Adaptive Card)
     ↓
✅ Auto-merge + deploy to staging
```

> 💡 **The evolving developer role**: As AI agents like Claude Opus become increasingly capable at producing production-grade code that follows project guidelines, the developer's most valuable contribution shifts. Rather than spending the majority of their time typing code, developers become **solution architects and code arbiters** — designing systems, making architectural decisions, defining contracts, and serving as the final authority on whether agent-produced code meets the standard. This is not diminishing the developer role; it is *elevating* it. The agents handle the mechanics of code production at speed and consistency that surpasses manual coding; the developer provides the judgment, creativity, and domain expertise that no agent can replicate. Teams that embrace this shift will find their developers more productive and more fulfilled — focused on the high-value work that drew them to engineering in the first place.

### 🔔 Human-in-the-Loop: Microsoft Teams Integration

| Approach | How It Works | Recommended? |
|----------|-------------|:------------:|
| **Teams Adaptive Cards** | Rich card with PR summary + agent findings + Approve/Reject buttons. Bot calls back to API Gateway → Step Functions taskToken. | ✅ **Primary** |
| **Power Automate Flow** | HTTP trigger → approval card in Teams → response routes to Step Functions | ✅ For multi-approver workflows |
| **M365 Approval Center** | Native Approvals app. Audit trail, delegation. Triggered via Graph API. | ✅ Enterprise audit |
| **Teams Incoming Webhook + Bot** | Lightweight message, bot listens for reactions/replies | ⚠️ Quick start |
| **SES/Exchange Email** | Approval link in email → web form → API Gateway | ⚠️ Fallback only |

**Additional Microsoft ecosystem integrations**: Azure DevOps Boards, Power BI dashboards in Teams tabs, SharePoint for doc storage (Graph API), Microsoft Copilot Studio for custom copilots, Outlook Actionable Messages, Microsoft Graph API for full M365 ecosystem.

### 📈 Phase 3 Target Metrics

| Metric | Target |
|--------|--------|
| ⏱️ Story-to-merge cycle time | ≥35% reduction vs. Phase 1 |
| 🔁 PR iterations before merge | ≥40% reduction |
| 🤖 Pipeline automation rate | ≥70% of PRs through full pipeline |
| ⏸️ Approval response time | ≤2 hours (Teams-based) |

---

## 🔴 Phase 4: Evolve (Months 10–12) — Self-Improving & Intelligent

> *"The system learns from every commit, every review, every production incident."*

### 🧠 Vector Knowledge Base

**Stack**: AWS Bedrock Titan Embeddings v2 → OpenSearch k-NN (1536-dim, HNSW, cosine)

Ingest Confluence, Jira resolutions, PR comments, post-mortems, AGENTS.md, *.instructions.md → chunk → embed → store → hybrid search (BM25 + cosine k-NN via RRF).

### 📊 Business Intelligence Layer

Combines Redshift SQL (structured data → numbers) with vector search (institutional knowledge → context/explanations) for rich, contextual answers to business and engineering questions.

### 🤖 Self-Improving Agents

Agents propose new skills/prompts → `proposals/` directory → PR → team review → approved skills added to `.github/prompts/` or MCP skill registry. **Agents never auto-deploy skills.**

### 📡 AgentOps — OpenTelemetry GenAI Conventions via MCP

**How AgentOps connects to MCP — the concrete flow:**

```
MCP Server (telemetry bridge)
│
│ On every tool invocation:
│  1. Creates OTel span (gen_ai.agent.name, gen_ai.tool.name, session_id)
│  2. Hashes + logs input prompt (full text → S3 only)
│  3. Records token usage (gen_ai.usage.input_tokens / output_tokens)
│  4. Measures response latency (gen_ai.client.operation.duration)
│  5. Closes span with status on completion
│
│ On evaluation events:
│  1. Human accepts/rejects agent suggestion → MCP records evaluation event
│  2. gen_ai.evaluation.score + score.label attached
│  3. Written to RDS for queryable analysis
│
│ Pipeline:
│  MCP Server ──→ OTel Collector ──→ CloudWatch (metrics)
│                                 ──→ S3 (full payloads)
│                                 ──→ RDS (evaluations)
```

**Concrete example — TDD Scaffold Agent call traced through MCP:**
1. Developer triggers TDD agent from VS Code
2. VS Code MCP client sends `executeTool` to TDD MCP server
3. MCP server opens span: `invoke_agent tdd_scaffold` with `gen_ai.request.model=claude-opus-4-6`
4. Agent calls Claude API → tokens and latency recorded
5. Agent invokes Jira MCP tool → nested span: `execute_tool jira_read_story`
6. Agent produces test file → span closed with `status=OK`
7. Developer accepts 4/5 tests → evaluation: `score=0.80`, `label=accepted_with_edits`
8. All spans flow: OTel Collector → CloudWatch dashboards, S3 audit, RDS evaluation queries

**Earlier telemetry (Phase 2–3)**: Token usage and latency via Lambda logging (Phase 2). Step Functions metrics in CloudWatch (Phase 3). Full OTel GenAI instrumentation in Phase 4.

### 📈 Phase 4 Target Metrics

| Metric | Target | Rationale |
|--------|--------|-----------|
| ⏱️ SDLC cycle time | **≥50% reduction** | Knowledge base + self-improving prompts + BI self-service |
| 🧪 Test coverage | ≥85% | Agents continuously fill uncovered paths |
| 🤖 Agent acceptance rate | ≥75% | Feedback loops improve quality |
| 📊 BI self-service rate | ≥60% | Redshift agent handles data requests |

---

## 📅 Quick Wins Timeline

### 🗓️ 30 Days — see Phase 1 milestones (Weeks 1–4)
### 🗓️ 60 Days — see Phase 1 milestones (Weeks 5–8)
### 🗓️ 90 Days — End of Phase 1 (Weeks 9–12)
### 🗓️ 180 Days — End of Phase 2 (all 9 agents operational)

See Phase 1 and Phase 2 sections above for detailed milestone tables.

---

## 📎 Appendix

### A. Six Core AGENTS.md Areas
1. 🏗️ Project Structure  2. 🧪 Testing  3. 📐 Code Style  4. 🔀 Git Workflow  5. 🚀 Build & Deploy  6. 🚢 Domain Context

### B. OpenSearch k-NN Config
`knn_vector(1536)`, HNSW, cosinesimil, ef_construction=256, m=16, ef_search=512. Hybrid BM25+cosine via RRF.

### C. Data Storage
DynamoDB (hot state, 30d) | RDS MySQL (audit logs, 1yr) | S3 (full I/O, 2yr) | OpenSearch k-NN (vectors) | CloudWatch (metrics)

### D. References
1. OTel GenAI Conventions — opentelemetry.io  2. AWS Prescriptive Guidance — docs.aws.amazon.com  3. Deloitte: 26% enterprises in production; 82% plan adoption within 3 years  4. MCP Specification — modelcontextprotocol.io

---

> 📌 *Living document. Feedback via PR.*
>
> **Document Owner**: Arijit Kundu | **Last Updated**: March 2026
