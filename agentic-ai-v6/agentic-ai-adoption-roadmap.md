# 🚀 Agentic AI Adoption Roadmap for the SDLC

> **From Copilot to Autonomous Pipelines — A Four-Phase Engineering Strategy**

---

| | |
|---|---|
| 📄 **Document** | Agentic AI Adoption Roadmap v4.1 |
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
- 📉 **Institutional knowledge** lives in Confluence pages that nobody reads, chat threads that disappear, and the heads of senior engineers who may leave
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

The Model Context Protocol (MCP) is the integration backbone that enables AI agents to connect to our systems through a standardized, stateful JSON-RPC protocol. Phase 1 establishes the foundation; Phases 2–4 build progressively on it.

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

| Component | Description | Storage |
|-----------|-------------|---------|
| 🗂️ **Session Server** | Maintains stateful sessions across IDE restarts. Stores session context so agents can resume where they left off | DynamoDB (session table with TTL) |
| 📄 **Context Server** | Retrieves project context from AGENTS.md, Confluence, and Jira | In-memory cache + Confluence/Jira API |
| 🔧 **MCP Config** | VS Code `mcp.json` pointing to local MCP servers | Local config file |

**MCP progression across phases:**

| Phase | MCP Role |
|-------|----------|
| Phase 1 | Session persistence + context loading (foundation) |
| Phase 2 | Each agent becomes an MCP server (TDD, Code Review, Redshift, etc.) |
| Phase 3 | Step Functions orchestrate calls across MCP servers; cross-agent context |
| Phase 4 | Full OTel GenAI instrumentation + evaluation pipeline |

> 📌 **MCP-based telemetry bridge** (agent observability via MCP) — to be designed and implemented in Phase 2 & 3.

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

Product owners are not passive consumers of AI adoption — they play an active role from day one:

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
| 🧪 **Test Pattern Library** | Document existing test patterns, edge cases, and regression scenarios — AI agents will learn from these |
| 🔍 **Review AI-Generated Tests** | QA reviews tests generated via TDD prompts for coverage gaps and domain accuracy |
| 📏 **Baseline Test Metrics** | Establish current test coverage %, regression suite pass rate, and manual test hours per sprint |
| 🐛 **Bug Pattern Documentation** | Catalog common bug categories — this becomes training data for the QA Automation Agent in Phase 2 |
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
**Output**: Complete test class (Red phase) + skeleton implementation (Green phase)

```
Jira Story AC  ──→  [ TDD Scaffold Agent ]  ──→  Failing test class
                                                  + skeleton impl
                                                  + PR draft branch
```

- Reads ACs from Jira API
- Cross-references `AGENTS.md` for project conventions and `*.instructions.md` for domain rules
- Generates JUnit 5 tests following team naming conventions
- Creates implementation skeleton that makes tests compile but fail
- Opens draft PR with `[TDD-SCAFFOLD]` prefix

#### 2️⃣ Code Review Agent (Three-Layer Structure)
**Trigger**: PR opened or updated
**Layers**:

| Layer | Focus | Tool Integration |
|-------|-------|-----------------|
| 🏗️ **Structural** | Architecture patterns, dependency direction, module boundaries | AST analysis |
| 🔒 **Security** | OWASP Top 10, SQL injection, secrets in code, dependency CVEs | SonarQube + OWASP Dependency Check |
| 📐 **Style** | Team conventions from `AGENTS.md`, naming, Javadoc completeness | Checkstyle rules |

- Posts findings as PR review comments (not blocking — advisory)
- Severity levels: 🔴 Critical (blocks merge), 🟡 Warning, 🟢 Suggestion
- Integrated with SonarQube quality gate — agent reads SonarQube results and synthesizes

#### 3️⃣ Story Chunking Agent (Automated)
**Trigger**: Epic created in Jira OR story estimated at >8 points
**Input**: Epic description + linked Confluence design docs
**Output**: Sub-stories in Jira with ACs, story points, and dependency graph

- Fetches epic details from Jira API
- Pulls related design documents from Confluence
- Generates vertical slices (each deployable + testable)
- Creates sub-tasks in Jira with pre-populated ACs
- Posts dependency diagram as Jira comment

#### 4️⃣ Requirements & Design Doc Agent
**Trigger**: Manual invocation or new epic without linked design doc
**Input**: Epic description, stakeholder notes, related Confluence templates
**Output**: Draft design document in Confluence following team template

- Reads Confluence design doc templates
- Generates sections: Problem Statement, Proposed Solution, API Changes, Data Model Changes, Test Strategy, Rollout Plan
- Links to existing architecture docs and AGENTS.md
- Flags gaps: "No error handling strategy specified" / "Missing carrier integration impact"

#### 5️⃣ Confluence Doc Sync Agent
**Trigger**: PR merged to main (if PR touches API contracts, schemas, or config)
**Input**: Git diff + existing Confluence pages
**Output**: Updated Confluence pages with change summary

- Watches for changes to API endpoints, database schemas, config properties, and carrier integration mappings
- Updates the corresponding Confluence pages automatically
- Adds a "Last synced from commit: abc123" footer
- Posts notification: "📄 Updated [Booking API Reference] from PR #456"

#### 6️⃣ Support Ticket Triage Agent
**Trigger**: New Jira support ticket created (type = Bug or Support)
**Input**: Ticket description + stack traces + related logs
**Output**: Enriched ticket with classification, priority suggestion, and related code pointers

- Classifies ticket: Booking Error / Carrier Integration / Rate Engine / SI/BL / Infrastructure
- Searches codebase for related error messages and stack traces
- Links to potentially related recent PRs and deployments
- Suggests priority based on: customer impact, frequency, and blast radius
- For booking-related issues: checks SQS consumer logs and DLQ messages

#### 7️⃣ QA Automation Agent
**Trigger**: PR merged OR manual invocation for regression suite updates
**Input**: Changed code + existing Cucumber feature files + Selenium tests
**Output**: New or updated E2E test scenarios

- Detects which user flows are affected by code changes
- Generates Cucumber feature files for new scenarios
- Updates Selenium page objects if UI components changed
- Runs regression suite and reports coverage delta
- Integrates with QA team's existing test management workflow

#### 8️⃣ Guardrails & Security Agent
**Trigger**: Pre-commit hook + PR creation
**Input**: Staged code changes
**Output**: Security scan results + remediation suggestions

- **Pre-commit**: Scans for hardcoded secrets, API keys, PII in logs
- **PR-level**: Runs OWASP Dependency Check, SonarQube security rules
- **Container scan**: Checks Dockerfile for known vulnerable base images
- Posts blocking review if Critical/High severity findings
- Moved to Phase 2 (not Phase 4) — security scanning must be early

#### 9️⃣ Redshift & Data Request Agent
**Trigger**: Natural language query via MCP session or chat command
**Input**: Business question in plain English
**Output**: SQL query + results + visualization suggestion

This agent addresses one of the biggest time sinks — data requests that pull developers away from feature work.

**Capabilities:**
- Translates natural language to Redshift SQL
- Understands our data warehouse schema: bookings, carrier_rates, shipment_events, container_tracking, invoice_line_items
- Handles domain-specific queries:
  - *"What is the volume of FCL bookings for Maersk on the Shanghai-Rotterdam leg this quarter?"*
  - *"Show me the top 10 carriers by booking count for LCL in Southeast Asia"*
  - *"What's the average time from booking confirmation to SI submission for RoRo shipments?"*
  - *"Which SQS consumers are processing booking orders vs shipping instructions?"*
  - *"What are the DLQ messages for the carrier-rate-update queue in the last 24 hours?"*
- Applies row-level security based on user role
- Caches frequent queries in DynamoDB for fast repeat access
- Writes query audit trail to RDS

**Tech-side queries (for engineering team):**
- SQS consumer processing status and throughput
- DLQ message analysis and root cause patterns
- Booking volume by carrier and transport leg
- API latency percentiles by endpoint
- ERP/TMS integration success rates

### 🔧 VS Code Stack Customization (Phase 2)

| Extension / Config | Purpose |
|-------------------|---------|
| GitHub Copilot (Claude Opus 4.6) | AI code completion with project-aware context |
| MCP Session Extension | Connect to MCP server for session persistence and context loading |
| Custom Snippets | Team-specific code patterns from `AGENTS.md` |
| SonarLint | Real-time security and quality scanning |
| Jira Extension | Story context without leaving the editor |

### 👥 Role: Product Owners in Phase 2

| Activity | How POs Contribute |
|----------|-------------------|
| 🤖 **Story Chunking Review** | Review AI-generated story chunks for business accuracy; approve or adjust |
| 📄 **Design Doc Collaboration** | Review AI-generated design docs; fill in business context the agent cannot infer |
| 🎯 **AC Refinement Feedback** | When TDD agent generates poor tests, trace back to AC quality — improve ACs |
| 📊 **Support Triage Validation** | Validate that triage agent classifications match actual business priority |
| 📈 **Velocity Dashboards** | Own the team velocity dashboard showing AI-assisted vs. pre-AI performance |

### 🧑‍🔬 Role: QA / Testing Team in Phase 2

| Activity | How QA Contributes |
|----------|-------------------|
| 🧪 **QA Automation Agent Training** | Feed existing test patterns and regression scenarios to the agent |
| 🔍 **Agent Test Review** | Review and approve all AI-generated Cucumber/Selenium tests before they enter the suite |
| 📋 **Coverage Gap Analysis** | Identify areas where AI-generated tests miss domain edge cases (carrier-specific, regulatory) |
| 🐛 **Triage Agent Feedback** | Validate support triage classifications; feed corrections back to improve triage accuracy |
| 🔄 **Regression Suite Curation** | Own the regression suite — decide which AI-generated tests are promoted to the main suite |

### 📈 Phase 2 Target Metrics (vs. Phase 1 Baselines)

| Metric | Target |
|--------|--------|
| ⏱️ Story-to-PR elapsed time | ≥20% reduction vs. Phase 1 |
| 🧪 Test coverage | +10–15% additional increase |
| 📝 Confluence doc freshness | ≤7 days drift from code changes |
| 🔒 Security findings at PR | 100% of PRs scanned (vs. periodic) |
| 🎫 Support ticket triage time | ≥40% reduction (auto-classified) |
| 🤖 Agent-generated code acceptance rate | ≥60% (accepted without major changes) |

---

## 🟡 Phase 3: Orchestrate (Months 7–9) — Multi-Agent Pipelines

> *"Individual agents are useful. Orchestrated agents are transformative."*

### 🎯 Phase 3 Objectives

1. Chain Phase 2 agents into automated multi-step pipelines
2. Deploy AWS Step Functions as the orchestration backbone
3. Implement human-in-the-loop approval gates for high-risk actions
4. MCP session context provides cross-agent memory and continuity

### 🏗️ AWS Step Functions — Why and How

**Why Step Functions (and not just Lambda chains)?**

Step Functions is the standard AWS orchestration service for multi-step workflows and is well-suited for agent orchestration because:

- **Visual workflow**: Each agent's execution is visible in the Step Functions console — you can see exactly where a pipeline is, what succeeded, what failed
- **Built-in retry/error handling**: If the Code Review Agent times out, Step Functions retries automatically with configurable backoff — no custom retry logic needed
- **State management**: Each step's output becomes the next step's input, managed by Step Functions (not your code). Session context from DynamoDB is passed between agents cleanly
- **Human-in-the-loop**: The `waitForTaskToken` pattern allows a pipeline to pause and wait for human approval before proceeding
- **Parallel execution**: Run Security Agent + Code Review Agent + QA Agent simultaneously on the same PR using `Parallel` state, then merge results
- **Cost**: Pay per state transition (~$0.025 per 1,000 transitions for Standard workflows), not per compute hour
- **Audit trail**: Every execution is logged with full input/output history — critical for compliance
- **JSONata support**: Native data transformation between agent steps without Lambda glue code

**Is this standard practice?** Yes. AWS prescriptive guidance recommends Step Functions for controlled, deterministic multi-agent workflows (as opposed to Amazon Bedrock Agents for conversational/dynamic orchestration). For our use case — SDLC pipelines with defined steps and approval gates — Step Functions is the established pattern.

**When to use Step Functions vs. Bedrock Agents:**

| Use Case | Recommended |
|----------|-------------|
| Defined SDLC pipeline (PR → Review → Test → Deploy) | ✅ Step Functions |
| Free-form conversational agent (data queries, support chat) | ✅ Bedrock Agents or MCP |
| Hybrid (pipeline with an AI reasoning step) | Step Functions orchestrating a Bedrock Agent call |

### 🔄 Pipeline Example: Story-to-Merge Automation

```
┌────────────────────────────────────────────────────────────────┐
│                    AWS Step Functions Pipeline                   │
│                                                                  │
│  📋 Jira Story "Ready"                                          │
│       │                                                          │
│       ▼                                                          │
│  🧩 Story Chunking Agent ──→ Sub-tasks created in Jira          │
│       │                                                          │
│       ▼                                                          │
│  🧪 TDD Scaffold Agent ──→ Test + skeleton on draft branch      │
│       │                                                          │
│       ▼                                                          │
│  👨‍💻 Developer implements (human step)                          │
│       │                                                          │
│       ▼                                                          │
│  ┌─── Parallel ──────────────────────────────────┐              │
│  │ 🔒 Security Agent  │ 📐 Code Review Agent     │              │
│  │ 🧪 QA Agent        │ 📄 Doc Sync Agent        │              │
│  └───────────────────────────────────────────────┘              │
│       │                                                          │
│       ▼                                                          │
│  🚦 Quality Gate (all agents pass?)                              │
│       │ NO → Return to developer with consolidated feedback      │
│       │ YES ↓                                                    │
│       ▼                                                          │
│  ⏸️  Human Approval Gate (waitForTaskToken)                      │
│       │  → Notification to tech lead (Slack/Teams — TBD)        │
│       │  → Approve / Reject via interactive message              │
│       ▼                                                          │
│  ✅ Auto-merge + deploy to staging                               │
└────────────────────────────────────────────────────────────────┘
```

### 🔔 Human-in-the-Loop: Approval Options (Slack/Teams — TBD)

| Approach | Pros | Cons | Recommended? |
|----------|------|------|:------------:|
| **Slack/Teams Interactive Messages** | Instant; inline approve/reject buttons; threaded context; audit trail | Requires app setup | ✅ **Primary** |
| **Custom Web Dashboard** | Full context display; multi-approver workflows; rich UI | Build + maintain overhead | ✅ For complex approvals |
| **AWS SNS → Lambda → Slack/Teams** | Simple; leverages existing SNS infrastructure | Less interactive than native app | ✅ Quick start |
| **SES Email with approval link** | Universal; works without Slack/Teams | Slow response; easy to miss; poor UX | ⚠️ Fallback only |
| **Jira Workflow Transition** | Already in developer flow; auditable | Slower feedback loop | ⚠️ For non-urgent approvals |
| **PagerDuty / Opsgenie** | Good for production deploy approvals | Overkill for code review | ❌ Only for prod gates |

**Recommendation**: Interactive messages in the team's primary messaging platform as the primary approval channel. The pipeline sends a rich message with PR summary, agent findings, and approve/reject buttons. The app calls back to an API Gateway endpoint that sends the `taskToken` to Step Functions to resume the workflow.

### 📈 Phase 3 Target Metrics

| Metric | Target |
|--------|--------|
| ⏱️ Story-to-merge cycle time | ≥35% reduction vs. Phase 1 |
| 🔁 PR iterations before merge | ≥40% reduction |
| 🤖 Pipeline automation rate | ≥70% of PRs go through full pipeline |
| 🚦 Quality gate pass rate (first attempt) | ≥60% |
| ⏸️ Approval response time | ≤2 hours |

---

## 🔴 Phase 4: Evolve (Months 10–12) — Self-Improving & Intelligent

> *"The system learns from every commit, every review, every production incident."*

### 🎯 Phase 4 Objectives

1. Build an embedded vector knowledge base from institutional knowledge
2. Business Intelligence layer with Redshift + vector search
3. Agents evolve by writing and proposing new skills and prompts
4. Full observability with OpenTelemetry GenAI conventions
5. Achieve ≥50% SDLC cycle time reduction vs. Phase 1 baselines

### 🧠 Vector Knowledge Base Architecture

**Stack**: AWS Bedrock Titan Embeddings v2 → OpenSearch k-NN index

**How it works**:

1. **Ingest**: Confluence pages, Jira resolutions, PR review comments, incident post-mortems, `AGENTS.md` files, `*.instructions.md` files → chunked into ~500-token segments
2. **Embed**: Each chunk is embedded using AWS Bedrock Titan Embeddings v2 (1536-dimensional vectors)
3. **Store**: Vectors stored in OpenSearch with `knn_vector(1536)` field type using HNSW (Hierarchical Navigable Small World) algorithm
4. **Query**: Agents perform hybrid search — BM25 keyword matching + cosine similarity on vectors — for best-of-both-worlds retrieval
5. **Use**: Agents retrieve relevant institutional context before generating code, tests, or docs

**Why this approach?** We already run Elastic OpenSearch in our stack. Adding k-NN vector capability is a configuration change, not a new service. Titan Embeddings v2 on Bedrock is serverless and priced per token (no provisioned capacity needed).

### 📊 Business Intelligence Layer

Phase 4 introduces an **AI-powered BI capability** that combines structured Redshift queries with semantic vector search for richer, more contextual answers to business questions.

**Ocean Shipping Domain BI Examples:**

| Question Type | Example | How It Works |
|--------------|---------|--------------|
| 📦 **Booking Analytics** | "What's our FCL vs LCL split by trade lane for Q1?" | Redshift SQL on `bookings` + `transport_legs` |
| 🚢 **Carrier Performance** | "Which carriers have the highest booking-to-BL conversion rate?" | Redshift join: `bookings` → `shipping_instructions` → `bill_of_lading` |
| 💰 **Rate Intelligence** | "How do our spot rates for Shanghai-LA compare to last month?" | Redshift time-series on `carrier_rates` + `rate_benchmarks` |
| 🔄 **Booking Changes** | "How many booking amendments per carrier per month? What are the common change types?" | Redshift aggregation on `booking_amendments` with category breakdown |
| 🔌 **ERP/TMS Integration** | "What's our ERP sync success rate by customer?" | Redshift on `erp_sync_events` |
| 📋 **SI/BL Pipeline** | "What's the average time from SI submission to BL issuance by carrier?" | Redshift date-diff on `shipping_instructions` → `bill_of_lading` |
| 🔍 **Visibility** | "Which shipments on the Asia-Europe leg are delayed >48hrs?" | Redshift on `shipment_events` + `ocean_schedules` |
| 📊 **VAS Uptake** | "What percentage of bookings include value-added services? Which VAS is most popular?" | Redshift on `booking_vas_line_items` |
| 🏗️ **Cargo Mix** | "Show me the breakbulk and specialty cargo volume trend over the last 6 months" | Redshift time-series on `bookings` filtered by cargo_type |

**Hybrid Search for Context-Rich Answers:**

When a question requires both data *and* context:
- *"Why did our Maersk FCL volumes drop in February?"* → Redshift gives the numbers, vector search retrieves relevant incident reports, carrier communications, and rate change notices from Confluence

```
User Question
     │
     ├──→ Redshift SQL (structured data) ──→ Numbers + charts
     │
     └──→ Vector Search (institutional knowledge) ──→ Context + explanations
              │
              ▼
        Combined Answer with data + narrative
```

### 🤖 Self-Improving Agents: Writing New Skills & Prompts

In Phase 4, agents don't just execute skills — they **propose new ones**:

**How it works:**

1. Agent detects a recurring pattern (e.g., "I keep being asked to generate rate comparison reports with the same structure")
2. Agent drafts a new skill or prompt definition:
   ```markdown
   # Proposed Skill: Rate Comparison Report Generator
   ## Trigger: "compare rates for [trade lane] between [carriers]"
   ## Template: ...
   ## Data Sources: carrier_rates, rate_benchmarks
   ```
3. Proposed skill is written to a `proposals/` directory and a PR is opened
4. Team reviews the proposed skill — approve, modify, or reject
5. Approved skills are added to the `.github/prompts/` library or MCP skill registry

**Key rule**: Agents **never auto-deploy skills**. All proposed skills go through team review. This is innovation with guardrails.

### 📡 AgentOps Observability — OpenTelemetry GenAI Conventions

Observability is how you know your agents are working, how well, and where they're struggling. We adopt the **OpenTelemetry GenAI Semantic Conventions** as our observability standard.

**What are OTel GenAI Conventions?**

OpenTelemetry has defined a standardized set of attributes, metrics, spans, and events specifically for GenAI operations. This means we can instrument our agent calls using a universal schema that works across any observability backend (CloudWatch, Datadog, Grafana, etc.).

**Key telemetry signals we capture:**

| Signal | OTel Attribute | What It Tells Us |
|--------|---------------|------------------|
| 🎯 **Model called** | `gen_ai.request.model` | Which model each agent is using (Claude Opus 4.6, Titan Embeddings, etc.) |
| 📊 **Token usage** | `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens` | Cost tracking and context window efficiency |
| ⏱️ **Latency** | `gen_ai.client.operation.duration` | How long each agent call takes |
| 🔧 **Tool calls** | `gen_ai.tool.name`, `gen_ai.tool.call.id` | Which MCP tools agents are invoking |
| ❌ **Errors** | `error.type` | Agent failure classification |
| 🤖 **Agent spans** | `gen_ai.agent.name`, `invoke_agent` | Trace the full lifecycle of agent invocations |
| 📐 **Evaluation scores** | `gen_ai.evaluation.score`, `gen_ai.evaluation.score.label` | Quality assessment of agent outputs |

**Evaluation of Agent Outputs:**

The OTel GenAI conventions include a dedicated **Evaluation Event** (`gen_ai.evaluation`) that lets us score agent outputs systematically:

```
Agent Output
     │
     ▼
Evaluation Pipeline
     ├── Automated checks (test pass rate, lint score, security scan pass)
     ├── Human feedback (PR review accept/reject/change-request)
     └── Downstream signals (did the generated code cause bugs? did the doc get edited after sync?)
           │
           ▼
     Evaluation Event recorded with:
     - score: 0.85
     - score.label: "accepted_with_minor_changes"
     - evaluator.name: "code_review_acceptance"
```

**Where does telemetry data go?**

| Data Type | Storage | Queryable Via |
|-----------|---------|---------------|
| Agent spans + metrics | CloudWatch (via OTel Collector) | CloudWatch Metrics / Dashboards |
| Evaluation scores | RDS MySQL (structured, queryable) | SQL queries / Grafana |
| Full agent input/output payloads | S3 (archived for compliance and retraining) | Athena / Redshift Spectrum |
| Token usage + cost data | RDS MySQL | Grafana cost dashboards |
| Errors + anomalies | CloudWatch Logs + SNS alerts | CloudWatch Alarms |

**What can be captured earlier (Phase 2–3)?**

Basic telemetry doesn't need to wait for Phase 4:

| Phase | What to Capture | How |
|-------|----------------|-----|
| **Phase 2** | Token usage per agent call, context window utilization, response latency | Simple logging in agent Lambda functions |
| **Phase 2** | Custom prompt / skill usage frequency | Log which `.github/prompts/` template was invoked |
| **Phase 3** | Step Functions execution metrics (step duration, failure rate, retry count) | Native Step Functions metrics in CloudWatch |
| **Phase 3** | Pipeline-level success/failure rates | CloudWatch dashboards |
| **Phase 4** | Full OTel GenAI convention instrumentation, evaluation pipeline, S3 archival | OTel Collector + GenAI semantic conventions |

### 📈 Phase 4 Target Metrics (vs. Phase 1 Baselines)

| Metric | Target | Rationale |
|--------|--------|-----------|
| ⏱️ **SDLC cycle time** (story → production) | **≥50% reduction** | Phase 3 was ≥35%; Phase 4 adds knowledge base context, self-improving prompts, and BI eliminating data-request bottlenecks |
| 🧪 **Test coverage** | ≥85% across all modules | Agents continuously generate tests for uncovered paths |
| 📝 **Doc drift** | ≤48 hours | Vector-embedded docs + auto-sync |
| 🤖 **Agent output acceptance rate** | ≥75% | Agents learn from feedback and improve over time |
| 💰 **Cost per agent call** | Tracked and optimized monthly | OTel token usage data drives model/prompt optimization |
| 📊 **BI query self-service rate** | ≥60% of data requests handled by agent (not developer) | Redshift agent + vector context |

> 💡 **Why ≥50% (not just ≥35%)?** Phase 3's 35% target comes from pipeline automation alone. Phase 4 adds three multipliers: (1) knowledge base reduces context-gathering time, (2) self-improving prompts reduce iteration cycles, (3) BI agent eliminates the data-request interrupt that pulls developers out of flow.

---

## 📅 Consolidated Quick Wins Timeline

### 🗓️ 30 Days (Month 1)

| # | Action | Owner | Status |
|---|--------|-------|--------|
| 1 | VS Code + Copilot configured; Claude Opus 4.6 as primary model | Tech Lead | ⬜ |
| 2 | Root `AGENTS.md` authored and committed | Team | ⬜ |
| 3 | Baseline metrics dashboard created (Jira + GitHub + Jenkins) | Tech Lead | ⬜ |
| 4 | First `*.instructions.md` files: `booking-service.instructions.md` and `si-validation.instructions.md` | Domain Leads | ⬜ |
| 5 | `.github/prompts/` directory with TDD + story-chunking prompts | Team | ⬜ |
| 6 | PO briefing: structured AC writing guidelines for AI compatibility | PO + Tech Lead | ⬜ |
| 7 | QA team documents existing test patterns and regression scenarios | QA Lead | ⬜ |

### 🗓️ 60 Days (Month 2)

| # | Action | Owner | Status |
|---|--------|-------|--------|
| 8 | `AGENTS.md` extended to 3+ submodules | Team | ⬜ |
| 9 | Story chunking adopted for all new epics before sprint planning | PO + Team | ⬜ |
| 10 | TDD prompt workflow validated on 5+ stories | Developers | ⬜ |
| 11 | First velocity comparison: AI-assisted sprint vs. baseline | Scrum Master | ⬜ |
| 12 | Code review prompt added to `.github/prompts/` and tested | Team | ⬜ |
| 13 | QA reviews first batch of AI-generated tests for coverage gaps | QA Lead | ⬜ |

### 🗓️ 90 Days (Month 3 — End of Phase 1)

| # | Action | Owner | Status |
|---|--------|-------|--------|
| 14 | Prompt library refined based on 2 months of team feedback | Team | ⬜ |
| 15 | MCP session context demo (session persistence + context loading) | Tech Lead | ⬜ |
| 16 | Phase 1 retrospective: lessons learned, metrics review, Phase 2 planning | Team | ⬜ |
| 17 | First sprint where every story uses AI-assisted TDD | Team | ⬜ |
| 18 | Confluence hygiene audit — PO ensures design docs are current | PO | ⬜ |
| 19 | Phase 2 agent specifications drafted and prioritized | Tech Lead + Team | ⬜ |

### 🗓️ 180 Days (Month 6 — End of Phase 2)

| # | Action | Owner | Status |
|---|--------|-------|--------|
| 20 | All 9 Phase 2 agents deployed and operational | Team | ⬜ |
| 21 | Redshift & Data Request Agent handling ≥40% of data queries | Data Lead | ⬜ |
| 22 | TDD Scaffold Agent generating tests for all new stories | Tech Lead | ⬜ |
| 23 | Confluence Doc Sync Agent maintaining ≤7-day drift | Tech Lead | ⬜ |
| 24 | Security scanning on 100% of PRs via Guardrails Agent | Security Lead | ⬜ |
| 25 | QA Automation Agent contributing to regression suite | QA Lead | ⬜ |
| 26 | Support Ticket Triage Agent classifying ≥80% of incoming tickets | Support Lead | ⬜ |
| 27 | Phase 2 metrics review: development time improvement vs. Phase 1 | Scrum Master | ⬜ |
| 28 | Phase 3 Step Functions pipeline design complete | Tech Lead | ⬜ |

---

## 📎 Appendix

### A. The Six Core Areas Every Root `AGENTS.md` Should Cover

These are the foundational sections every `AGENTS.md` file should include. They provide the minimum context any AI agent needs to operate correctly in your codebase:

1. **🏗️ Project Structure** — Module layout, package conventions, key directories. Tells the agent where things live.
   ```markdown
   ## Project Structure
   - `src/main/java/com/shipping/booking/` — Booking service core
   - `src/main/java/com/shipping/carrier/` — Carrier integration layer
   - `src/test/` — Mirror structure for tests
   - `config/` — Environment-specific configurations
   ```

2. **🧪 Testing Conventions** — Test framework, naming patterns, coverage expectations.
   ```markdown
   ## Testing
   - Framework: JUnit 5 + Mockito
   - Naming: test_{method}_{scenario}_{expected}
   - Coverage target: 80% line coverage (JaCoCo)
   - Integration tests: testcontainers for MySQL, LocalStack for SQS/S3
   ```

3. **📐 Code Style** — Formatting, naming, architectural patterns.
   ```markdown
   ## Code Style
   - Google Java Style Guide
   - Max line length: 120 chars
   - DTOs are immutable (use builders, not setters)
   - All public APIs have Javadoc
   ```

4. **🔀 Git Workflow** — Branching model, commit conventions, PR rules.
   ```markdown
   ## Git Workflow
   - Branch from: main
   - Branch naming: feature/JIRA-123-short-description
   - Commit format: [JIRA-123] Imperative description
   - PRs require: 1 approval + green CI + no SonarQube blockers
   ```

5. **🚀 Build & Deploy** — How to build, test, and deploy.
   ```markdown
   ## Build & Deploy
   - Build: mvn clean verify
   - Docker: docker build -t booking-service .
   - Deploy: Jenkins pipeline → ECR → ECS (Blue/Green)
   ```

6. **🚢 Domain Context** — Business domain rules that affect code decisions.
   ```markdown
   ## Domain Context
   This is an ocean freight booking platform.
   - Booking lifecycle: Quote → Book → Confirm → SI → BL → Track
   - Carrier integration: 80+ carriers via API/EDI
   - Key entities: Booking, ShippingInstruction, BillOfLading, Rate, Container
   ```

### B. OpenSearch k-NN Vector Configuration Reference

For Phase 4's vector knowledge base, here is the technical configuration:

```json
{
  "settings": {
    "index": {
      "knn": true,
      "knn.algo_param.ef_search": 512
    }
  },
  "mappings": {
    "properties": {
      "content_vector": {
        "type": "knn_vector",
        "dimension": 1536,
        "method": {
          "name": "hnsw",
          "space_type": "cosinesimil",
          "engine": "nmslib",
          "parameters": {
            "ef_construction": 256,
            "m": 16
          }
        }
      },
      "content_text": { "type": "text" },
      "source_type": { "type": "keyword" },
      "source_id": { "type": "keyword" },
      "updated_at": { "type": "date" }
    }
  }
}
```

**Key parameters explained:**

| Parameter | Value | Why |
|-----------|-------|-----|
| `dimension` | 1536 | Titan Embeddings v2 output dimension |
| `method.name` | `hnsw` | HNSW (Hierarchical Navigable Small World) — industry standard for approximate nearest neighbor search. Balances recall and speed. |
| `space_type` | `cosinesimil` | Cosine similarity — standard for text embedding comparison |
| `ef_construction` | 256 | Higher = better index quality, slower build (256 is a good production balance) |
| `m` | 16 | Number of neighbors per node in the HNSW graph (16 is the standard default) |
| `ef_search` | 512 | Higher = more accurate search, slightly slower (512 is generous for our corpus size) |

**Hybrid search** combines BM25 (keyword) and k-NN (semantic) results:
- BM25 finds exact term matches (great for code references, error messages, carrier names)
- Cosine k-NN finds semantically similar content (great for "how did we handle X last time?")
- Results are merged using reciprocal rank fusion (RRF)

### C. Data Storage Strategy

| Data Type | Store | Retention | Query Pattern |
|-----------|-------|-----------|---------------|
| 🔥 Hot pipeline state (in-flight Step Functions) | DynamoDB | 30 days | Point lookups by execution ID |
| 📋 Structured audit logs (agent actions, evaluations) | RDS MySQL | 1 year | SQL queries for reporting |
| 📦 Full agent I/O payloads | S3 | 2 years | Athena / Redshift Spectrum for analysis |
| 🔍 Vector embeddings | OpenSearch k-NN | Rolling (re-embedded quarterly) | Hybrid BM25 + cosine search |
| 📊 Metrics + token usage | CloudWatch + RDS | 90 days (CW) / 1 year (RDS) | Dashboards + SQL |
| 💾 Cached Redshift queries | DynamoDB | 7 days TTL | Exact-match key lookup |

### D. Industry References & Further Reading

1. OpenTelemetry GenAI Semantic Conventions — [opentelemetry.io/docs/specs/semconv/gen-ai/](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
2. AWS Prescriptive Guidance: Agentic AI Orchestration Models — [docs.aws.amazon.com/prescriptive-guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-serverless/orchestration-models.html)
3. Deloitte Survey: 26% of enterprises have agentic AI in production; 82% plan adoption within 3 years
4. AWS Step Functions + Bedrock Integration — [aws.amazon.com/blogs/machine-learning](https://aws.amazon.com/blogs/machine-learning/orchestrate-generative-ai-workflows-with-amazon-bedrock-and-aws-step-functions/)
5. Model Context Protocol Specification — [modelcontextprotocol.io](https://modelcontextprotocol.io)

---

> 📌 *This is a living document. It evolves as we learn. Feedback, corrections, and improvements are welcome via PR to this repository.*
>
> **Document Owner**: Arijit Kundu | **Last Updated**: March 2026
