# Router-judge evaluation

Scores the **router agent's** decision-making (`../../orchestration/router-agent.ts`), not answer
correctness — that's what [`../qas/`](../qas/README.md) is for.

## How it works

1. **`evaluation-runner.ts`** runs `runRouterAgent()` against each question in `test-questions.json`,
   intercepting its console output to build a structured trace: which tool(s) it called, in what order,
   how many iterations, timing, and the final answer. Traces are written to
   `evaluation-results/router-judge-runs/`.
2. **`judge-agent.ts`** takes a trace file and sends each trace to Gemini as an LLM judge, scoring:
   - **Routing correctness** — did it call the right agent(s)?
   - **Efficiency** — minimum necessary tool calls, no redundant iterations?
   - **Answer quality** — complete, accurate, well-structured?
   - **SQL quality** (when the SQL agent was involved)

   It writes a `*-judged.json` report with per-question scores plus aggregate averages and common
   failure patterns.

## Running

```bash
npm run evaluate:router                                            # produces evaluation-results/router-judge-runs/eval-<ts>.json
npm run judge -- evaluation-results/router-judge-runs/eval-<ts>.json  # produces eval-<ts>-judged.json
```

Requires `GEMINI_MODEL`/`GOOGLE_API_KEY` in `.env`, and the Docking Agent API running on port 8088 for
any question that should route there.
