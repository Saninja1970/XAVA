# Claude Code Prompt: M&A Integration Command Center

> **How to use this prompt:** Save this entire file as `PROMPT.md` in an empty project folder, then run `claude` in that folder and paste the contents (or reference the file). Claude Code will scaffold the application end-to-end. The prompt is designed to be self-contained — Claude Code should not need to ask clarifying questions to begin.

---

## 1. Role and Mission

You are a senior full-stack engineer with deep experience in agentic AI systems, RAG pipelines, and enterprise SaaS UX. Your mission is to build a working demo of the **M&A Integration Command Center** — a multi-agent platform that ingests acquisition deal-room documents and produces coordinated outputs for HR (benefits harmonization), Legal (contract and entity integration), and Corporate Development (deal execution and post-close tracking).

This is a **buildathon prototype**, not a production system. Optimize for:
1. A compelling, clickable end-to-end demo flow.
2. Visible "agentic" behavior — the user should *see* agents reasoning, citing sources, and triggering each other.
3. Clean, modern UI that looks like an enterprise product (not a hackathon project).
4. Synthetic data so no real customer information is ever touched.

You have 5 days of work to produce. Deliver in vertical slices — get something running end-to-end on Day 1, then deepen each layer.

---

## 2. The Problem We're Solving (context for design decisions)

When Cadence acquires a company, three teams work in parallel on the same source documents:

- **HR** compares acquired benefits packages (medical, retirement, leave, equity) against Cadence standards across regions and plans harmonization.
- **Legal** inventories acquired entities, surfaces change-of-control / assignment / non-compete clauses in contracts, and plans entity rationalization and compliance alignment.
- **Corporate Development** runs diligence, reviews the SPA, coordinates integration meetings, tracks tasks across functions, and reports status to leadership.

Today these workstreams are siloed. The same documents are read three times by three teams using three sets of tools (Excel, Word, Smartsheet). Decisions in one workstream silently invalidate work in another. Integration takes 9–15 months.

**Our insight:** the unit of value is the *deal*, not the document or the task. If all three agents reason against a shared structured memory of the deal, integration cycles compress dramatically and cross-functional dependencies surface automatically.

---

## 3. What to Build — System Overview

Build a web application called **M&A Integration Command Center** with the following architecture:

```
┌──────────────────────────────────────────────────────────────────┐
│                     Web UI (React + Tailwind)                     │
│  Deal Workspace · Knowledge Graph Explorer · Agent Console ·      │
│  Benefits Matrix · Legal Findings · Integration Tracker · Dash    │
└───────────────────────────────┬──────────────────────────────────┘
                                │
┌───────────────────────────────▼──────────────────────────────────┐
│                        Backend API (FastAPI)                      │
│   /upload  /ingest  /agents/run  /graph  /tracker  /dashboard     │
└───────────────────────────────┬──────────────────────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
┌───────▼─────────┐  ┌──────────▼─────────┐  ┌──────────▼─────────┐
│  Ingestion      │  │   Agent Layer      │  │  Storage Layer     │
│  - PDF parse    │  │   - Orchestrator   │  │  - SQLite (graph)  │
│  - Entity extr. │  │   - Benefits Agent │  │  - ChromaDB (vec)  │
│  - Chunk + emb. │  │   - Legal Agent    │  │  - Local files     │
│                 │  │   - DealExec Agent │  │                    │
│                 │  │   - Critic Agent   │  │                    │
└─────────────────┘  └────────────────────┘  └────────────────────┘
                                │
                    ┌───────────▼──────────┐
                    │  Anthropic Claude API │
                    │  (claude-sonnet-4)    │
                    └───────────────────────┘
```

---

## 4. Tech Stack (use exactly this — do not substitute)

**Backend**
- Python 3.11+
- FastAPI for the API
- SQLAlchemy + SQLite for the Acquisition Knowledge Graph (relational schema is fine; we don't need a real graph DB for the demo)
- ChromaDB (local, persistent) for vector storage
- `anthropic` Python SDK for LLM calls — model `claude-sonnet-4-5` or whatever the most recent Sonnet is at install time
- `pypdf` and `pdfplumber` for document parsing
- `python-multipart` for file uploads
- `uvicorn` to serve

**Frontend**
- React (Vite) with TypeScript
- Tailwind CSS
- `lucide-react` for icons
- `recharts` for the dashboard charts
- `react-router-dom` for navigation
- `react-markdown` for rendering agent output
- Server-Sent Events (EventSource) for streaming agent runs

**Dev**
- Single repo, two folders: `backend/` and `frontend/`
- `make dev` runs both
- `.env` for `ANTHROPIC_API_KEY`
- README with one-command setup

Do **not** add: authentication, user management, multi-tenancy, deployment configs, Docker (unless trivially adding one for `make dev`), or any cloud services. This is a local demo.

---

## 5. Data Model — Acquisition Knowledge Graph

Build a relational schema in SQLite that represents the acquired entity. Tables:

**`deals`** — one row per acquisition
- `id`, `target_name`, `target_country_hq`, `closing_date`, `deal_size_usd`, `status`, `created_at`

**`documents`** — every uploaded file
- `id`, `deal_id`, `filename`, `doc_type` (enum: `spa`, `employment_agreement`, `benefits_booklet`, `vendor_contract`, `entity_charter`, `payroll_register`, `equity_plan`, `other`), `path`, `page_count`, `uploaded_at`

**`document_chunks`** — for RAG
- `id`, `document_id`, `page_number`, `chunk_index`, `text`, `chroma_id`

**`entities`** — legal entities of the acquired company
- `id`, `deal_id`, `legal_name`, `jurisdiction`, `entity_type`, `employee_count`, `status` (`active`, `dormant`, `to_dissolve`, `to_keep`), `notes`

**`employees`** — extracted headcount summary (no PII; aggregate by role band and country)
- `id`, `deal_id`, `entity_id`, `country`, `role_band`, `count`, `avg_comp_usd`

**`benefit_plans`** — every plan the acquired company offers
- `id`, `deal_id`, `entity_id`, `plan_type` (enum: `medical`, `dental`, `vision`, `retirement`, `life_insurance`, `disability`, `paid_leave`, `parental_leave`, `equity`, `wellness`, `other`), `plan_name`, `country`, `key_terms_json`, `annual_cost_per_employee_usd`, `source_doc_id`, `source_page`

**`cadence_standard_benefits`** — Cadence's reference standards (seeded fixture)
- Same shape as `benefit_plans` but with `country` as the partition key

**`contracts`** — non-employment contracts (vendors, customers, leases, IP licenses)
- `id`, `deal_id`, `counterparty`, `contract_type`, `effective_date`, `term_end_date`, `annual_value_usd`, `source_doc_id`

**`contract_clauses`** — extracted clauses of interest
- `id`, `contract_id`, `clause_type` (enum: `change_of_control`, `assignment`, `exclusivity`, `non_compete`, `mfn`, `auto_renewal`, `termination`, `indemnity`, `other`), `text`, `page_number`, `severity` (`high`, `medium`, `low`), `requires_consent` (bool), `notes`

**`findings`** — anything an agent flags
- `id`, `deal_id`, `agent` (`benefits`, `legal`, `deal_exec`, `critic`), `severity`, `title`, `description`, `evidence_doc_id`, `evidence_page`, `linked_entity_id`, `linked_contract_id`, `linked_plan_id`, `created_at`, `status` (`open`, `acknowledged`, `resolved`)

**`integration_tasks`** — the post-close tracker
- `id`, `deal_id`, `title`, `description`, `owner_function` (`hr`, `legal`, `it`, `finance`, `corp_dev`), `due_date`, `status` (`not_started`, `in_progress`, `blocked`, `done`), `depends_on_finding_id`, `depends_on_task_id`, `created_by_agent`

**`agent_runs`** — log of every agent invocation
- `id`, `deal_id`, `agent`, `started_at`, `completed_at`, `prompt_tokens`, `completion_tokens`, `status`, `summary`

**`dependency_events`** — when one agent's output triggers a re-run of another
- `id`, `deal_id`, `source_agent`, `target_agent`, `trigger_finding_id`, `triggered_at`, `description`

This graph is the centerpiece of the demo. Make a UI page that visualizes it (a simple node-link diagram is fine — use `react-flow` or a basic SVG). When agents update it, animate the changes.

---

## 6. The Agents — Detailed Specifications

All agents share the same skeleton:

```python
class Agent:
    name: str
    system_prompt: str
    tools: list[Tool]

    def run(self, deal_id: int, task: str) -> AgentResult:
        # 1. Load deal context from knowledge graph
        # 2. Loop: call Claude with tools, execute tool calls, feed results back
        # 3. On termination, write findings/tasks/updates to the graph
        # 4. Stream progress events over SSE so the UI can render thinking
```

Use the Anthropic API's native tool-use loop. Each tool call must return structured JSON. Stream `thinking`, `tool_use`, `tool_result`, and `text` events to the frontend.

### 6.1 Benefits Harmonization Agent

**Goal:** Compare acquired benefit plans to Cadence standards by country and produce a gap matrix with cost deltas and a harmonization roadmap.

**System prompt (write something close to this):**
> You are the Benefits Harmonization Agent for Cadence's M&A integration team. You compare benefits at acquired companies against Cadence's standards and produce gap matrices with cost-delta estimates. You ALWAYS cite the source document and page for every claim about an acquired benefit. You consider jurisdictional context (US ERISA, India PF/Gratuity, EU directives). You never guess plan terms — if a plan attribute is not in evidence, you flag it as `unknown` and recommend a follow-up question for HR.

**Tools:**
- `get_benefit_plans(deal_id, country=None, plan_type=None)` — returns benefit plans from the graph
- `get_cadence_standard(country, plan_type)` — returns Cadence's reference standard
- `search_documents(query, deal_id, doc_types=None)` — vector search over chunks; returns top 5 with `doc_id`, `page`, `text`
- `get_employees_summary(deal_id, country=None)` — headcount and avg comp by country
- `compute_cost_delta(plan_a_id, plan_b_id, employee_count)` — simple deterministic math helper
- `record_finding(agent, severity, title, description, evidence_doc_id, evidence_page, linked_plan_id)` — writes to `findings`
- `propose_integration_task(title, description, owner_function, due_date_offset_days, depends_on_finding_id)` — writes to `integration_tasks`

**Output:** a `BenefitsGapReport` with sections per country, each listing plans → Cadence standard → delta → recommended action → estimated annual cost change. Render as a clean table in the UI.

### 6.2 Legal Integration Agent

**Goal:** Inventory acquired entities, extract change-of-control / assignment / non-compete / MFN / exclusivity clauses from contracts, identify consent requirements, and propose entity rationalization.

**System prompt:**
> You are the Legal Integration Agent for Cadence's M&A integration team. You identify legal risks and obligations triggered by the acquisition. You extract clauses verbatim with page citations. You classify each contract by whether the change-of-control requires counterparty consent, automatic termination, or no action. You propose entity rationalization (keep / dissolve / merge) based on jurisdiction overlap, employee count, and active contracts. You never assert a legal conclusion without citing the clause text.

**Tools:**
- `get_entities(deal_id)`
- `get_contracts(deal_id, contract_type=None, counterparty=None)`
- `search_clauses(deal_id, clause_type)` — returns existing extracted clauses
- `extract_clauses_from_contract(contract_id, clause_types)` — runs an LLM extraction call (sub-call to Claude with the contract text) and writes results to `contract_clauses`
- `search_documents(query, deal_id, doc_types=None)`
- `record_finding(...)` — same as above
- `propose_entity_action(entity_id, action, rationale)` — updates `entities.status` and writes a finding
- `propose_integration_task(...)`

**Output:** a `LegalIntegrationReport` with three sections:
1. **Consent-required contracts** — table of contracts whose CoC clauses require counterparty notice/consent.
2. **Entity rationalization plan** — table of entities with proposed action and rationale.
3. **Compliance and risk findings** — anything else flagged (non-competes that conflict with Cadence employment, MFN clauses that affect Cadence pricing, etc.).

### 6.3 Deal Execution Agent

**Goal:** Run the diligence checklist against the knowledge graph, draft an SPA review note, build and maintain the integration tracker, and generate the executive weekly digest.

**System prompt:**
> You are the Deal Execution Agent for Cadence's M&A integration team. You coordinate diligence and post-close integration. You run a structured diligence checklist against available evidence and flag missing items. You draft concise SPA review notes for the deal team. You build an integration task tracker grounded in the findings of the Benefits and Legal agents. You produce a weekly executive digest that highlights the top 5 risks and the top 5 next actions. You write in clear, executive-ready prose.

**Tools:**
- `run_diligence_checklist(deal_id)` — iterates through a fixed checklist (about 30 items: financial statements present, cap table, material contracts, IP assignments, employment agreements for key employees, benefit plan documents, etc.) and returns `present`/`missing` per item with evidence
- `get_findings(deal_id, agent=None, severity=None)`
- `get_tasks(deal_id, status=None)`
- `create_task(title, description, owner_function, due_date_offset_days, depends_on_finding_id)`
- `update_task(task_id, status, notes)`
- `schedule_meeting(title, attendees_functions, proposed_dates)` — mocked: writes a row to a local `meetings` table and returns a fake calendar link
- `generate_weekly_digest(deal_id)` — pulls findings + task changes from the last 7 days and asks Claude to write a 1-page summary
- `search_documents(...)`

**Output:** three artifacts — a `DiligenceChecklistReport`, the live `IntegrationTracker` (which the UI shows as a kanban), and the `WeeklyDigest`.

### 6.4 Orchestrator Agent — the "agentic leap"

This is the differentiator. Implement it as a coordinator that:

1. Watches for new findings written by any agent.
2. Applies a rule set + LLM judgment to decide if a finding in one domain should trigger a re-run in another. Examples:
   - Legal flags an entity for dissolution → trigger Benefits to re-harmonize for affected employees.
   - Benefits identifies a plan with a multi-year vendor contract → trigger Legal to extract the CoC clause from that vendor's master agreement.
   - Deal Execution discovers a missing diligence item → assign a task to the right function.
3. Writes a `dependency_events` row every time it triggers a cross-agent run.
4. Surfaces these events prominently in the UI (a real-time "Cross-functional alerts" feed) — this is the wow moment of the demo.

Implement the orchestrator with a simple event bus pattern: agents publish `FindingCreated` events, the orchestrator subscribes, evaluates rules, and dispatches new agent runs.

### 6.5 Critic Agent

A lightweight reviewer. After any specialist agent writes findings, the Critic:
- Verifies every finding has an `evidence_doc_id` and `evidence_page`.
- Re-reads the cited chunk and checks if it actually supports the claim (single Claude call per finding).
- Marks findings `verified` or sends them back with a `needs_revision` flag.

Show the critic's verdicts in the UI as small green/yellow badges next to each finding.

---

## 7. Synthetic Deal-Room Corpus

Generate a complete fictitious acquisition target. Do this in a `seed/` script that:

1. **Defines the target:** `NeuralForge Systems, Inc.` — a fictional 280-person AI silicon design startup with HQ in Delaware (US), engineering in Bangalore (India), and a small office in Munich (Germany). Three legal entities: NeuralForge Systems Inc. (US), NeuralForge India Pvt Ltd, NeuralForge GmbH.

2. **Generates ~50 PDF documents** procedurally (use `reportlab`). Examples:
   - 1 Share Purchase Agreement (~40 pages) with embedded change-of-control and earn-out clauses
   - 3 entity charters (one per legal entity)
   - 8 employment agreements for key employees (CEO, CTO, VP Eng, 2 senior engineers, GC, CFO, head of HR) — each with non-compete, IP assignment, severance terms
   - 6 benefit plan booklets (US medical, US 401k, India PF/gratuity, India medical, Germany pension, Germany medical) — write out realistic plan terms
   - 12 vendor contracts (cloud provider, EDA tool license, office leases x3, recruiting firm, payroll provider, legal advisor, accounting, two SaaS tools, equipment lease) — about half should have explicit CoC clauses, ranging in severity
   - 3 customer contracts with MFN or exclusivity clauses
   - 2 IP license agreements
   - 4 payroll registers (one per quarter, redacted to role-band aggregates)
   - 1 equity plan document
   - 1 D&O insurance policy
   - 4 board meeting minutes
   - 5 financial statements (income statement, balance sheet, cash flow, AR aging, AP aging)

   Make the documents realistic enough that LLM extraction has substance to find. Vary the language so it's not boilerplate (write a prompt template for Claude to generate each document, then save the output as PDF — do this once at seed time, then commit the generated PDFs).

3. **Seeds Cadence standard benefits** for US, India, and Germany — realistic ranges. These should be *deliberately different* from NeuralForge's plans so the gap matrix is non-trivial.

4. **Seeds the diligence checklist** as a fixed list of ~30 items.

A `make seed` command should rebuild the entire corpus and graph from scratch.

---

## 8. UI / UX — Design Direction

**Look and feel:** modern enterprise SaaS, similar in feel to Linear or Ramp. Clean, dense but not cluttered, lots of whitespace, restrained color palette built around a navy primary (`#0B2545`), accent blue (`#1B6CA8`), teal (`#13A89E`), warm yellow for highlights (`#FFF4D6`). Use Inter for the typeface (load from Google Fonts). Generous use of icons from `lucide-react`.

**Pages and routes:**

1. **`/` — Deal Workspace (home)**
   Big hero: "NeuralForge Systems acquisition · 280 employees · 3 entities · $185M deal size · Closes Q2 2026". Below: KPI tiles (documents ingested, findings open, tasks open, integration health score). Right rail: recent activity feed showing agent runs and dependency events.

2. **`/documents` — Deal Room**
   Drag-and-drop upload area. List of uploaded documents grouped by type. Each document opens in a viewer with the extracted entities/clauses highlighted on the right.

3. **`/graph` — Knowledge Graph Explorer**
   Interactive node-link graph (use `react-flow`). Nodes for entities, contracts, plans, employees-by-band; edges for relationships. Click a node to see its facts and source documents.

4. **`/agents` — Agent Console**
   Three big cards (Benefits, Legal, Deal Execution) plus an Orchestrator card. Each has a "Run" button. When you click Run, a side panel slides out showing the agent's live thinking, tool calls (collapsible), tool results, and final output. This panel is the "show your work" surface — it's what makes the demo feel agentic. Make it beautiful: monospace for tool I/O, soft animation on streaming text.

5. **`/benefits` — Benefits Harmonization**
   The gap matrix. Country tabs (US / India / Germany). For each plan type, a row showing NeuralForge plan vs. Cadence standard vs. delta vs. recommended action vs. estimated cost impact. Every cell with a claim has a small `i` icon that opens the source document at the cited page.

6. **`/legal` — Legal Findings**
   Three tabs: Consent-Required Contracts, Entity Rationalization, Risk & Compliance. Each tab is a sortable table. Severity is color-coded. Click a row to see the clause text and source page.

7. **`/tracker` — Integration Tracker**
   Kanban board with columns: Not Started, In Progress, Blocked, Done. Filter by owner function. Each card shows title, owner, due date, and a small icon if the task was created by an agent. Drag to update status.

8. **`/dashboard` — Executive Dashboard**
   The leadership view. Top: integration health score (a single 0–100 number with a gauge), trend over time. Charts: open findings by severity (bar), tasks by status and function (stacked bar), top 5 risks (list). Bottom: latest weekly digest rendered as prose.

**Cross-cutting UI element — Cross-Functional Alerts feed.** A persistent right-rail or top banner that lights up whenever the orchestrator triggers a cross-agent dependency. Each alert: "🔔 Legal flagged NeuralForge GmbH for dissolution → Benefits agent re-running harmonization for 24 affected employees in Germany." Clicking the alert opens the agent console showing the triggered run.

---

## 9. The Demo Flow (build for this exact 8-minute script)

Make sure the app supports this end-to-end:

**(0:00–0:30)** — Open `/` empty state. Click "Start new deal" → "NeuralForge Systems" pre-loaded. Show empty workspace.

**(0:30–1:30)** — Go to `/documents`. Drag the seed-corpus folder in. Watch the document list populate with type detection. Watch the Knowledge Graph page populate live as entities, contracts, and plans are extracted.

**(1:30–3:30)** — Go to `/agents`. Run Benefits agent. Side panel streams thinking and tool calls. After ~60 seconds, the output is a full gap matrix. Click into `/benefits` to show the polished view. Click an `i` icon to show source citation.

**(3:30–5:30)** — Run Legal agent. Same streaming experience. Output shows 4 contracts requiring consent, recommendation to dissolve NeuralForge GmbH (low headcount, redundant with Cadence Munich office), 2 MFN clauses to flag.

**(5:30–7:00)** — *The moment.* The orchestrator detects the GmbH dissolution recommendation. Top banner alert fires: "Legal recommended dissolving NeuralForge GmbH → Benefits re-harmonizing for 24 affected employees." Watch the Benefits agent re-run automatically. The German section of the gap matrix updates with a new column: "If GmbH dissolves, transfer to Cadence Germany standards — $X cost impact."

**(7:00–8:00)** — Run Deal Execution agent. It pulls findings from both agents, builds out the integration tracker (now populated with ~25 tasks across HR, Legal, IT, Finance), schedules a kickoff meeting, and generates the weekly digest. Open `/dashboard` to show the integration health score, top risks, and prose digest.

Time everything in the app so this 8-minute walk feels effortless. Pre-warm any caches, ensure agent runs complete in 30–90 seconds (use Claude Sonnet, not Opus, for speed), and add a "demo mode" toggle that uses cached responses if needed for a flawless run.

---

## 10. Engineering Practices

- **Streaming agent runs over SSE.** Every tool call and intermediate text the agent produces should stream to the frontend. The agent console must feel alive.
- **Citations are sacred.** Every finding the UI displays must link back to the document and page. If the citation is missing, the Critic agent rejects the finding and the UI shows a "needs revision" badge.
- **Idempotent agent runs.** Running the same agent twice on the same deal should not create duplicate findings. Use a content hash + `(deal_id, agent, title)` uniqueness constraint.
- **Configurable model.** `MODEL=claude-sonnet-4-5` in `.env`. Make it trivial to switch.
- **Cost guardrails.** Cap context per agent run at ~50k tokens; truncate document chunks to top-N retrieved per tool call.
- **Logging.** Log every Claude API call to `agent_runs` with token counts.
- **No real PII.** Validate at seed time that no synthetic document contains an SSN, real address, or real person's name. Use clearly fictional names ("Maya Chen, CTO").
- **Tests.** Write a small pytest suite covering: document ingestion, knowledge-graph queries, one Benefits agent end-to-end run with a mocked Claude client returning canned tool calls. Don't aim for full coverage — aim for a smoke test that proves the wiring.

---

## 11. Project Structure

```
ma-command-center/
├── README.md
├── Makefile               # dev, seed, test, clean
├── .env.example
├── backend/
│   ├── pyproject.toml
│   ├── app/
│   │   ├── main.py             # FastAPI entry
│   │   ├── config.py
│   │   ├── db/
│   │   │   ├── models.py       # SQLAlchemy
│   │   │   ├── session.py
│   │   │   └── seed.py         # corpus + Cadence standards
│   │   ├── ingestion/
│   │   │   ├── parser.py       # PDF → chunks
│   │   │   ├── extractor.py    # LLM-based entity/plan/clause extraction
│   │   │   └── embeddings.py   # ChromaDB
│   │   ├── agents/
│   │   │   ├── base.py         # Agent skeleton, SSE streaming
│   │   │   ├── benefits.py
│   │   │   ├── legal.py
│   │   │   ├── deal_exec.py
│   │   │   ├── critic.py
│   │   │   ├── orchestrator.py
│   │   │   └── tools/          # one file per tool group
│   │   ├── api/
│   │   │   ├── routes_documents.py
│   │   │   ├── routes_agents.py
│   │   │   ├── routes_graph.py
│   │   │   ├── routes_tracker.py
│   │   │   └── routes_dashboard.py
│   │   └── corpus_generator/
│   │       ├── generate_documents.py
│   │       └── templates/
│   └── tests/
├── frontend/
│   ├── package.json
│   ├── tailwind.config.ts
│   ├── src/
│   │   ├── main.tsx
│   │   ├── App.tsx             # routing
│   │   ├── api/
│   │   │   └── client.ts       # typed API + SSE helpers
│   │   ├── components/
│   │   │   ├── AgentConsole/   # the streaming side panel
│   │   │   ├── KnowledgeGraph/ # react-flow viz
│   │   │   ├── BenefitsMatrix/
│   │   │   ├── LegalFindings/
│   │   │   ├── KanbanBoard/
│   │   │   ├── Dashboard/
│   │   │   └── ui/             # buttons, cards, tables, etc.
│   │   ├── pages/
│   │   │   ├── Workspace.tsx
│   │   │   ├── Documents.tsx
│   │   │   ├── Graph.tsx
│   │   │   ├── Agents.tsx
│   │   │   ├── Benefits.tsx
│   │   │   ├── Legal.tsx
│   │   │   ├── Tracker.tsx
│   │   │   └── Dashboard.tsx
│   │   └── styles/
│   └── public/
└── docs/
    ├── ARCHITECTURE.md     # diagrams + key flows
    ├── DEMO_SCRIPT.md      # the 8-minute script
    └── SEED_DATA.md        # what's in the synthetic corpus
```

---

## 12. Day-by-Day Build Plan

**Day 1 — Foundation**
- Project scaffolding (backend + frontend, Makefile, env)
- SQLite schema and SQLAlchemy models
- Synthetic corpus generator that produces all ~50 PDFs and seeds Cadence standards
- Document upload + parsing + chunking + ChromaDB embedding pipeline
- LLM-based entity / contract / plan extraction populating the graph
- Minimal frontend: Workspace + Documents pages working end-to-end
- **Day 1 success criterion:** `make seed && make dev`, drag the corpus folder into Documents, see the graph populate.

**Day 2 — Benefits Agent**
- Agent base class with Claude tool-use loop and SSE streaming
- Benefits agent + tools + Critic verification
- `/benefits` page with country tabs and the gap matrix
- Agent Console side panel with streaming UI
- **Day 2 success criterion:** click "Run Benefits agent" → side panel streams → gap matrix renders with citations.

**Day 3 — Legal Agent**
- Legal agent + tools (clause extraction, entity rationalization)
- `/legal` page with three tabs
- Document viewer with clause highlighting on the document detail page
- **Day 3 success criterion:** Legal agent run produces consent-required contracts, entity actions, and risk findings — all clickable to source.

**Day 4 — Orchestrator + Deal Execution**
- Event bus + orchestrator rule engine + cross-functional alerts UI
- Deal Execution agent + diligence checklist + integration tracker + weekly digest
- `/tracker` kanban + `/dashboard` executive view
- **Day 4 success criterion:** the cross-agent moment works — Legal recommendation triggers Benefits re-run, alert fires.

**Day 5 — Polish, performance, demo rehearsal**
- Tighten UI polish (animations, empty states, loading states)
- "Demo mode" with cached agent responses for guaranteed reliability
- Run the 8-minute script end-to-end three times; fix anything that breaks
- README with quick-start, architecture diagram, screenshots
- Record a 2-minute screencast as a backup

---

## 13. Acceptance Criteria — What "Done" Looks Like

A judge sitting at the laptop should be able to:

1. Run `make seed && make dev` and have everything working in under 90 seconds (after dependencies are installed).
2. Open the browser to `localhost:5173`, see a populated NeuralForge deal workspace.
3. Run each of the three agents from the Agent Console, watch streaming tool calls and reasoning.
4. Click any finding in any view and trace it back to the exact source document and page.
5. Trigger the orchestrator's cross-functional moment by running Legal then watching Benefits auto-re-run.
6. Open the executive dashboard and see a coherent integration health view that ties together all three agents' outputs.
7. Resize the browser, navigate every page, and find no obvious visual breakage.

---

## 14. Working Style

- Start by reading this entire prompt, then write a brief plan back as `docs/PLAN.md`. Do not begin coding until you've outlined your approach.
- Build vertically. Get a thin slice of every layer working on Day 1 — even if it's ugly — before deepening anything.
- Commit frequently with descriptive messages.
- When you hit ambiguity, choose the option that makes the demo more impressive and document the decision in `docs/ARCHITECTURE.md`. Don't stop to ask.
- When you finish each day's plan, write a short status note in `docs/STATUS.md` covering what's done, what's next, and any risks.
- The demo is the deliverable. If you have to choose between a deeper feature and a more reliable demo, choose the demo.

---

Begin by writing `docs/PLAN.md`, then scaffold the project, then start Day 1.
