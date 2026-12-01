# plan-verify

A PLE harness that splits one task across three roles in three separate
conversations: a planner, a worker, and a verifier. Same agent loop as the
`minimal` sample, run three times with different tools, different prompts, and
different visible context.

The design follows from the failure mode we saw most often: a wrong premise
carried through a chain of correct arithmetic. A model that produced the
premise cannot be trusted to catch it, because from inside its own conversation
the premise still looks right. A second conversation that never sees the
reasoning, only the deliverables and the plan, can.

## How it works

`agent()` wraps `minimal`'s tool-calling loop (backoff retries, context-overflow
trimming, wrap-up calls) as a reusable function taking a message history, a tool
list, and a step deadline. `solve()` calls it in three stages:

1. **Planner** (`bash`, `read_file`) explores the project files and writes a
   structured plan: each required deliverable, its exact path and format, the
   engineering method, and how the result should be verified. It does not write
   deliverables.
2. **Worker** (`bash`, `read_file`, `write_file`) receives the task instruction
   and the plan, produces the deliverables, and writes the summary that becomes
   `final_message`. It cannot modify the plan.
3. **Verifier** (`bash`, `read_file`) starts a fresh conversation containing
   only the task instruction, the plan, and the worker's summary, without the
   worker's intermediate reasoning. It inspects the deliverables and replies
   either `PASS` or a numbered list of issues. Issues go back into the worker's
   conversation for one fix round (`MAX_FIX_ROUNDS = 1`).

### Time budget

The budget is expressed as fixed fractions rather than left to the model's
judgement, because a model asked to "stop when you are nearly done" will spend
the whole allowance and leave nothing for review.

| Step | Wraps up when | Constant |
|---|---|---|
| Planner | 10% of total task time is used | `PLAN_SHARE` |
| Worker | 25% of total task time remains | `CHECK_SHARE` |
| Verifier | 12.5% remains | `CHECK_SHARE / 2` |
| Fix round | 4 minutes remain | `WRAP_UP_SEC` |

A check or fix step starts only if at least 2 minutes remain before its own
wrap-up deadline (`MIN_STEP_SEC`), so the harness never begins a step it cannot
finish. Each step's wrap-up call gets up to 4 minutes.

## Configuration

`submission.yaml` declares `model_api: google-cloud/gemini-4-argon`. The code
reads `OPENAI_BASE_URL`, `OPENAI_API_KEY`, `MODEL_NAME`, and `MAX_OUTPUT_TOKENS`
(default `32000`, overridable under `env:`). Role prompts (`PLANNER`, `WORKER`,
`VERIFIER`) and the time-share constants sit at the top of `serve.py`.

This harness does not call task MCP servers, so `kit check` prints a warning at
the `mcp` stage. That is expected.

## Files

| File | Purpose |
|---|---|
| `serve.py` | Multi-role loop, time budgeting, role prompts |
| `taskbridge.py` | Serve protocol implementation |
| `requirements.txt` | Pinned `openai` and `websockets` versions |
| `submission.yaml` | Model declaration, build command, server start command |
| `artifacts/` | Export target for `eval/run.py` dev-set results |

## Measured behaviour

On four engineering tasks we built ourselves (beam bracing, foundation
settlement, quantity reconciliation, falsework collapse review), this harness
scored 1.000 on all four with `gemini-4-argon`, at 29,532 output tokens,
304,257 input tokens, and 724 seconds in total.

Two findings that shaped the code, both from comparing against a reasoning-heavy
model on the same three tasks:

- **Model choice dominates prompt tuning.** Seven prompt revisions moved output
  not at all (flat around 20.7k on one task). Switching models cut output from
  89,273 to 22,378 tokens across three tasks, −74.9%.
- **One run proves nothing.** Re-running identical code changed input tokens by
  71%. Any claim about input volume or step count here rests on at least three
  repeats.

These are self-built tasks, not the official dev set, so the numbers indicate
the shape of the cost curve rather than predict a leaderboard position.
