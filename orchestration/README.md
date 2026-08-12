# Router Agent (top-level orchestrator)

`router-agent.ts` is the entry point that ties the two subsystem agents together. It's a Gemini-powered
tool-calling loop: given a user question, it decides which agent(s) to call, can call them multiple times
to answer multi-step questions, and combines the results into one final answer.

```
User question
      │
      ▼
 router-agent.ts  (Gemini function-calling loop, max 5 iterations)
      │
      ├── docking_agent_api      → HTTP POST http://localhost:8088/qa   (../docking_agent)
      │                              real-time schedules, door status, reassignment reasons
      │
      └── sql_orchestrator_agent → runOrchestrator() from ../dist/agent.js  (../src/agent.ts)
                                     historical/analytical SQL questions (counts, averages, trends)
```

## Tools it exposes to the LLM

| Tool | Backs onto | Use for |
|---|---|---|
| `docking_agent_api` | Docking Agent's `/qa` HTTP endpoint | "current/now/today", door schedules, reassignment reasons |
| `sql_orchestrator_agent` | SQL Agent's `runOrchestrator()`, imported directly | "how many/average/total/trend", historical aggregations |

The router can call both tools in sequence for questions that need real-time status *and* historical
analysis (e.g. "average delivery time per warehouse, and which warehouse has the most shipments right now").

## Running it

The SQL agent is imported from the **compiled** output, not the TypeScript source, so build first:

```bash
npm run build              # compiles src/agent.ts -> dist/agent.js

# in a separate terminal: start the Docking Agent API (see ../docking_agent/README.md)
cd docking_agent && uvicorn api:app --reload --port 8088

# back at the repo root
npm run router              # runs orchestration/router-agent.ts against a demo question
```

`runRouterAgent(question, maxIterations)` is also exported for programmatic use — this is what
`../evaluation/router-judge/evaluation-runner.ts` imports to generate traces for the routing-quality
evaluator (see [../evaluation/README.md](../evaluation/README.md)).
