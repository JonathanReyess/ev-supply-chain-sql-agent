# Evaluation

Two independent evaluation systems live here. They score different things and don't share code —
keep that distinction in mind when adding test cases or reading results.

| | [`qas/`](./qas/README.md) | [`router-judge/`](./router-judge/README.md) |
|---|---|---|
| **Question** | "Is the agent's *answer* correct?" | "Did the *router* pick the right agent(s), efficiently?" |
| **Scores** | SQL semantic equivalence, execution/data correctness, datatype validity | routing correctness, tool-call efficiency, answer quality |
| **Method** | Deterministic + LLM-scored rubric (QAS methodology, weighted 40/40/20) | LLM-as-judge over execution traces |
| **Calls** | SQL Agent (`src/agent.ts`) and Docking Agent directly — no router | `orchestration/router-agent.ts` |
| **Test cases** | [`qas/test-cases/test_questions_answers.json`](./qas/test-cases/test_questions_answers.json) (25 questions w/ expected SQL + ground-truth results) | [`router-judge/test-questions.json`](./router-judge/test-questions.json) |
| **Run** | `npm run evaluate` (or `npm run evaluate:quick` for 3) | `npm run evaluate:router` then `npm run judge -- <trace-file>.json` |
| **Output** | `evaluation-results/qas-runs/run-{timestamp}/` | `evaluation-results/router-judge-runs/` |

## Which one should I use?

- Changed a prompt in `src/prompts/`, `agent.ts`'s SQL generation, or a Docking Agent handler? Run **QAS** — it tells you if the answer is still correct.
- Changed `orchestration/router-agent.ts`'s system prompt or tool schemas? Run **router-judge** — it tells you if the router is still calling the right agent(s) without wasted iterations.
- Adding new test questions? Add SQL/answer-correctness cases to `qas/test-cases/test_questions_answers.json` (see `qas/test-cases/QUICK_TEST_WORKFLOW.md` for the generation workflow); add routing-behavior cases to `router-judge/test-questions.json`.

Both write into the gitignored top-level `evaluation-results/` directory — results are run artifacts, not source, and aren't committed.
