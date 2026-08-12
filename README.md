# EV Supply Chain Multi-Agent System

A multi-agent system for Tesla EV supply chain operations 🚗⚡ — natural-language answers to both
**analytical/historical** questions ("average delivery time per warehouse last quarter") and
**real-time operational** questions ("why was door FCX-D10 reassigned?").

## Architecture

Three agents, one router:

```
                        User question
                              │
                              ▼
                ┌─────────────────────────┐
                │   Router Agent           │   orchestration/router-agent.ts
                │   (Gemini tool-calling   │   decides which agent(s) to call,
                │    loop, max 5 steps)    │   can call both and combine results
                └────────────┬─────────────┘
                     ┌────────┴────────┐
                     ▼                 ▼
          ┌─────────────────┐  ┌──────────────────┐
          │   SQL Agent      │  │  Docking Agent     │
          │  "SQL-of-Thought"│  │  intent-routed QA  │
          │  src/agent.ts    │  │  docking_agent/     │
          │                  │  │                     │
          │ historical /     │  │ real-time schedules,│
          │ analytical SQL   │  │ door status,        │
          │ (counts, trends, │  │ reassignment reasons│
          │ KPIs, joins)     │  │                     │
          └─────────────────┘  └──────────────────┘
```

- **Router Agent** (`orchestration/`) — the top-level orchestrator. Exposes two tools to an LLM
  (`docking_agent_api`, `sql_orchestrator_agent`), can call either or both per question. See
  [orchestration/README.md](orchestration/README.md).
- **SQL Agent** (`src/`) — a looping, multi-step text-to-SQL orchestrator (`runOrchestrator()` in
  `src/agent.ts`): schema linking → KPI decomposition → query planning → SQL generation → execution →
  error correction → optional plotting. Its prompts live in `src/prompts/*.md`, its tools in `src/tools/`.
- **Docking Agent** (`docking_agent/`) — a separate Python/FastAPI service. Uses **intent routing**, not
  text-to-SQL: an LLM classifies the question into a predefined intent, extracts entities, and routes to a
  handler function with a pre-written SQL query. See [docking_agent/README.md](docking_agent/README.md)
  for its own architecture (it has an internal `orchestrator.py`, but that's a standalone tool-protocol
  wrapper for future integrations — the live request path is `api.py → llm_router.py → query_handlers.py`).
- **Evaluation** (`evaluation/`) — two independent LLM-based eval systems: one scores whether *answers*
  are correct (QAS methodology), the other scores whether the *router* picked the right agent(s)
  efficiently (LLM-as-judge over traces). See [evaluation/README.md](evaluation/README.md).

## Directory map

```
orchestration/          Router agent — the top-level multi-agent orchestrator
src/                     SQL Agent
  agent.ts                 orchestrator entry point (runOrchestrator)
  api.ts, api-embeddings.ts  HTTP APIs for the frontend (ports 8000 / 8001)
  prompts/                  the 4 prompts the SQL agent's LLM steps use
  tools/                    schema lookup, SQL execution, plotting, embeddings
  manual-scripts/           ad hoc dev scripts (not an automated suite)
  docs/                     feature docs (conversation history A/B)
docking_agent/           Docking Agent (Python/FastAPI, independent service)
  migrations/               SQLite schema
  tests/                    test suite (run as `python3 -m docking_agent.tests.<name>`)
evaluation/              Both eval systems — see evaluation/README.md
  qas/                      answer-correctness eval (semantic + execution + datatype)
    test-cases/               test questions, schema-extraction/generation workflow
  router-judge/             routing-quality eval (LLM judge over router-agent traces)
frontend/                Minimal ChatGPT-like web UI over the SQL/Docking APIs
data/                    error-taxonomy.json (checked in); ev_supply_chain.db (generated, gitignored)
plots/                   Chart output from the SQL agent's plotting tool (generated, gitignored)
evaluation-results/      Eval run output (generated, gitignored)
generate_data.py         Synthetic EV supply chain data generator
```

## Quick start

### 1. Install dependencies

```bash
npm install
pip install -r requirements-datagen.txt   # for generate_data.py
pip install -r docking_agent/requirements.txt
```

### 2. Generate the database

```bash
python3 generate_data.py            # creates data/ev_supply_chain.db
cd docking_agent && python3 seed_events.py && cd ..   # populates event provenance data
```

### 3. Configure environment

Root `.env`:
```bash
GEMINI_MODEL=gemini-2.5-flash
GOOGLE_API_KEY=your_api_key_here
```

`docking_agent/.env`:
```bash
LLM_PROVIDER=gemini
LLM_API_KEY=your_api_key_here
LLM_MODEL=gemini-2.0-flash-exp
USE_LLM_ROUTER=true
DB_PATH=../data/ev_supply_chain.db
```

### 4. Run the agents

```bash
# SQL Agent API (port 8000)
npm run api

# Docking Agent API (port 8088), in another terminal
cd docking_agent && uvicorn api:app --reload --port 8088

# Web UI (port 3000), in another terminal — see frontend/README.md
npm run frontend
```

Or drive the **Router Agent** directly instead of the web UI (requires a build first, since it imports
the compiled SQL agent — see [orchestration/README.md](orchestration/README.md)):

```bash
npm run build
npm run router
```

### 5. Run the evaluators

```bash
npm run evaluate           # QAS: is the answer correct?
npm run evaluate:router    # router-judge: did the router pick the right agent(s)?
```

See [evaluation/README.md](evaluation/README.md) for the full breakdown of what each measures and where
their test cases live.

## Key technologies

- **TypeScript / Node** (SQL Agent, Router Agent, evaluation) — Gemini 2.5 Flash via `@google/genai`, DuckDB
- **Python / FastAPI** (Docking Agent) — Gemini/OpenAI for intent classification, SQLite, OR-Tools for batch optimization
- **SQLite** — shared database (`data/ev_supply_chain.db`)
