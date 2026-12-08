# FitLog Agent: Final Report

**41-601 Agentic AI, Final Assignment**
Htet Aung Lin (Terry)
Repository: https://github.com/terryhalin/fitlog-agent-

---

## 1. Overview

FitLog Agent answers questions about a personal workout log (3 weeks of gym and badminton
training, an exercise reference table, and six training guides). It uses Mango 1.5 9B (via the
Orion API, or the same model self-hosted; see section 5) and four tools: `get_workouts`, `get_exercise_info`, `calculator` and `search_guides` (RAG).

In the midterm, the naive agent got **0 of 5** test queries right. The failures had a few clear causes:

| Midterm query | What went wrong |
|---|---|
| Q1 muscle of Bulgarian Split Squat | Correct tool and data, but the answer was only in `reasoning_content`, so the user got an empty reply |
| Q2 total badminton hours | No tool call: the agent did not know the log's dates and asked the user for a date range |
| Q3 chest volume, week 1 vs week 3 | Copied an exercise from week 1 into the week 3 calculation and reported an increase instead of a decrease |
| Q4 lower-body plan vs guidelines | Retrieved the right guide but never looked at the schedule |
| Q5 deadlift progress (trap) | Searched 2020-2025 twice, then claimed there was no data at all |

In this assignment I kept the same problem, data, tools, model and test queries, and added
engineering patterns around the agent. The code is in `fitlog_agent_final_orion.ipynb` (Orion) and `fitlog_agent_final_local.ipynb` (the same code on a self-hosted Mango, used for the results); the midterm
version (`fitlog_agent.ipynb`, git tag `v1-midterm`) is unchanged and used as the baseline.

---

## 2. Architecture

```mermaid
flowchart TD
    U[User query] --> P[Context: engineered system prompt]
    P --> L{Loop: stop conditions<br/>max steps, token budget,<br/>tool-call budget}
    L -->|continue| M[Mango 1.5 9B]
    L -->|budget hit| F[Forced final answer]
    M -->|tool call| G[Harness: guardrails<br/>duplicate call, no calc before data]
    G -->|blocked| R[Error recovery:<br/>corrective feedback]
    G -->|ok| V[Harness: input validation<br/>arguments, date range]
    V -->|invalid| R
    V -->|valid| T[Tool execution]
    T -->|tool error| R
    T -->|ok| FMT[Context: tool result formatting]
    FMT --> S[(Structured state)]
    R --> S
    S --> L
    M -->|text answer| O[Harness: output validation<br/>empty-response nudge, number grounding]
    O -->|fails, once| L
    O -->|passes| A[Final answer]
    F --> A
```

**Loop topology.** It is a single agent loop (ReAct-style: the model reasons, acts with a tool and
observes the result) with the harness around every model call and tool call. The structured state
object records every call, its outcome, the results shown to the model, retries, token use and all
harness interventions. Decisions such as "this call was already made" or "the budget is used up"
are made in code from the state, so they cost no tokens.

**Why not a multi-agent graph?** Following Lecture 6, a graph is worth it when subtasks need
different tools or prompts, when independent validation is needed, or when there is natural
parallelism. My task is sequential, one set of four tools covers every question, and the main
failures were about missing context and missing checks, not about the task being too big for one
loop. More agents would mean more tokens and more failure points for a small model like Mango.
Validation is done with code-based checks inside the harness instead of a separate judge agent.

---

## 3. Engineering patterns

Every pattern can be switched on or off with a config dict, so each one could be measured.

| # | Pattern | Layer | Notebook section | Targets |
|---|---|---|---|---|
| 1 | Engineered system prompt | Context | 4a | Q2, Q4, Q5 (dates), Q3 (verification), Q1 (answer format) |
| 2 | Tool result formatting | Context | 4b | Token cost, readability of long results (Q3) |
| 3 | Input validation | Harness | 5a | Dates outside the log (Q4, Q5) |
| 4 | Guardrails | Harness | 5b | Repeated identical calls (Q5), calculating before having data |
| 5 | Error recovery (corrective retry) | Harness | 5c | Recovering from bad arguments instead of giving up (Q5) |
| 6 | Output validation | Harness | 5d | Empty answer (Q1), numbers not backed by tool results (Q3) |
| 7 | Structured state + stop conditions | Loop | 6a | Safety and cost: budget caps and loop detection |

**1. Engineered system prompt.** The midterm prompt only said "use the tools". The new prompt
follows the structure from Lecture 6: role, data facts (the log covers 2026-11-02 to 2026-11-22,
today is 2026-11-23, default to the full range, never ask the user for dates), when to use each
tool, explicit rules (only use facts from tool results, a variation of an exercise is a different
exercise, dumbbell weights are per dumbbell, bodyweight exercises have weight 0), steps for
multi-part questions, the answer format (write the answer as normal text) and what to do on errors.

**2. Tool result formatting.** Raw results are JSON with many `null` fields. The formatter turns
them into one line per session, for example
`2026-11-17 Tue Upper A: Bench Press 3x8 @ 65 kg; Barbell Row 3x8 @ 55 kg; ...`.
This is shorter and makes it obvious which exercises exist in a period.

**3. Input validation.** Before a tool runs, the harness checks required arguments, unknown
arguments, the YYYY-MM-DD date format, that start is not after end, and that the range overlaps
the log. For example, `get_workouts(2025-01-01, 2025-12-31)` is rejected with
"There is no data from 2025-01-01 to 2025-12-31. The workout log only covers 2026-11-02 to 2026-11-22."

**4. Guardrails.** An identical repeated call is not executed; the model is told it already has
that data and gets the earlier result back (loop detection as in Lecture 5). A calculator call
before any data has been retrieved is blocked.

**5. Error recovery.** When a call fails, the model gets structured feedback: what failed, the
original arguments, how to fix them, and that a period outside the log means "tell the user there
is no data". After three failures it is told to stop calling tools and answer with what it has.

**6. Output validation.** Two checks on the final answer. Empty-response nudge: if the answer is
empty, the model is asked once to write it as normal text; if it is still empty, the harness falls
back to `reasoning_content`. Grounding check: numbers in the answer must appear in a tool result or
in the question (small whole numbers up to 31, such as sets, reps and days, are ignored). If not,
the model is asked once to revise its answer and to use the calculator for new numbers.

**7. Structured state and stop conditions.** Besides `max_steps = 8` (same as the midterm), the loop
stops at 30,000 tokens or 12 tool calls per query and then asks for a final answer without tools.

---

## 4. Evaluation method

**Queries.** The 5 midterm queries are unchanged. Six new queries test the patterns:

| ID | Level | Query | Tests |
|---|---|---|---|
| N1 | Simple | How many gym sessions did I do from 9 to 15 Nov 2026? | Date range handling, formatting |
| N2 | Simple | What did I train in October 2026? | Period outside the log: validation and recovery |
| N3 | Complex | What was my Lateral Raise volume on 6 Nov 2026? | Per-dumbbell weight (load note) |
| N4 | Complex | What was my Pull-Up volume on 6 Nov 2026? | Bodyweight exercise with weight 0 |
| N5 | Complex | Which muscle groups got fewer than 10 sets from 2 to 8 Nov 2026, according to the training guidelines? | Many lookups + RAG: budget and state |
| N6 | Simple | How did my Back Squat change over the three weeks? | Reading notes ("felt heavy, cut reps") |

Simple = 1 expected tool call, complex = 2 or more (4 simple, 7 complex queries).

**Pass criteria.** Each query has a fixed criterion that is checked automatically (notebook 7a),
for example Q2 passes if the answer says 26 hours or 1,560 minutes, and Q3 passes if it says the
volume decreased to 1,560 kg. The expected answers are computed from the data with pandas.

**Runs.** Mango's answers vary between runs, so every query was run **3 times** per configuration.

**Configurations (cumulative):**

| Stage | Adds |
|---|---|
| S0 naive | Nothing (midterm behaviour) |
| S1 prompt | Engineered system prompt |
| S2 validation | + input validation + error recovery |
| S3 output check | + output validation |
| S4 full | + guardrails / loop detection + budget caps + tool result formatting |

S0 and S4 were run on all 11 queries; S1 to S3 on the 5 midterm queries (ablation).
All runs are stored in `logs/final_runs_local_mango1_5_qwen3_5_9b.jsonl`.

**Failure categories** are assigned from the trace: empty answer, no tool call, bad arguments,
stopped (budget / max steps), crash / API error, and wrong answer / hallucination.

---

## 5. Results

> **Where these numbers come from.** Orion's Mango 1.5-9B was not always available while I was running
> the experiments, and a 111-run evaluation needs a stable model. So I ran all experiments on **the same
> Mango 1.5 model hosted on my own laptop**: CMKL's official quantized release
> `CMKL/MANGO1.5-Qwen3.5-9B-GGUF` (Q4_K_M, 4-bit), served by LM Studio on an RTX 4070 Laptop GPU through an
> OpenAI-compatible endpoint (`http://localhost:1234/v1`). The agent code is identical; only the base URL
> changes (`BACKEND = "local"` in `fitlog_agent_final_local.ipynb`). Because the weights are 4-bit, the
> numbers may differ a little from Orion's Mango. `fitlog_agent_final_orion.ipynb` is the same notebook
> set to Orion and can be run whenever the server is available.

Raw results: `logs/final_runs_local_mango1_5_qwen3_5_9b.jsonl` (one line per run, with the full trace).
"Success" is the automatic check from section 4. I then read every passing answer: in 3 passing runs of
the full agent (Q4 run 2, N5 runs 1 and 3) the "answer" was the model's raw reasoning text, which the
reasoning fallback passed through. The checker accepts them because the right facts are inside, but a user
would not accept them, so I also report a **strict** success rate that counts them as failures.

### 5.1 Before / after (all 11 queries, 3 runs each = 33 runs per agent)

| Metric | Naive (S0) | Engineered (S4) |
|---|---|---|
| Simple success (4 queries) | 8/12 (67%) | 11/12 (92%) |
| Complex success (7 queries) | 9/21 (43%) | 15/21 (71%) |
| Overall success | 17/33 (52%) | **26/33 (79%)** |
| Overall success, strict | 17/33 (52%) | **23/33 (70%)** |
| 5 midterm queries | 6/15 (40%) | 9/15 (60%) |
| 6 new queries | 11/18 (61%) | 17/18 (94%) |
| Avg tool calls per query | 2.1 | 3.7 |
| Avg tokens per query | 3,958 | 7,443 |
| Avg time per query (local GPU) | 15.2 s | 26.6 s |

The naive midterm agent scored 0/5 on Orion in November. Re-running it here (S0) gives 6/15 on the same
5 queries, mainly because Q1 and Q3 now pass. So the fair comparison is S0 vs S4 on the same model and
setup, not the old 0/5.

### 5.2 Ablation (5 midterm queries, 3 runs each)

| Stage | Adds | Success | Strict | Avg tool calls | Avg tokens |
|---|---|---|---|---|---|
| S0 naive | midterm agent | 6/15 (40%) | 6/15 | 2.3 | 4,560 |
| S1 prompt | + engineered prompt | 8/15 (53%) | 8/15 | 2.7 | 8,542 |
| S2 validation | + input validation, error recovery | 6/15 (40%) | 6/15 | 2.8 | 9,853 |
| S3 output check | + output validation | 10/15 (67%) | 7/15 | 2.9 | 11,927 |
| S4 full | + result formatting, guardrails, budgets (all) | 9/15 (60%) | 8/15 | 3.9 | 9,882 |

What the ablation shows (small sample, 15 runs per stage, so read it as a trend):
- **S1, the engineered prompt, is the first real gain** (40% → 53%): Q2 starts to pass because the agent
  now knows the log's dates. It also roughly doubles the tokens, because the long prompt is resent every step.
- **S2, input validation and error recovery, did not raise the score by itself** (53% → 40%). On these
  5 queries the model rarely sends bad arguments, so the checks mostly add turns. It costs more and helps
  little here; its value is safety (no crash on a bad date or expression), not accuracy.
- **S3, output validation, gives the biggest jump** (40% → 67%, Q4 goes from 0/3 to 3/3) because it
  turns Mango's empty replies into answers. But strict success is only 47%: 3 of those passes are raw
  reasoning text from the fallback.
- **S4, everything, is 60% (strict 53%)** on the midterm queries, and the best strict score overall on all
  11 queries (70%). Its budgets also cut the average tokens compared with S3 (11,927 → 9,882), because
  runaway runs are stopped.
- Q5 (the Deadlift / Romanian Deadlift trap) fails at every stage, and Q3 gets worse as more checks are
  added (see section 6).

### 5.3 Failure categories (33 runs each)

| Category | Naive (S0) | Engineered (S4) |
|---|---|---|
| Success | 17 | 26 |
| Wrong answer / hallucination | 9 | 6 |
| Empty answer | 4 | 0 |
| No tool call | 2 | 0 |
| Stopped (budget / max steps) | 1 | 1 |

The engineering removed two whole failure types: **empty answers** (fixed by output validation: the
empty-response nudge and the reasoning fallback) and **no tool call** (fixed by the engineered prompt,
which gives the log's date range and today's date). What is left are mostly **reasoning errors**:
the agent calls the right tools but draws the wrong conclusion.

Harness interventions in the 33 full-agent runs (14 runs had at least one): output validation 15,
input validation 3, error recovery 3, guardrail 3, budget stop 2.

### 5.4 Success per query (passing runs out of 3)

| Query | Level | S0 naive | S1 prompt | S2 validation | S3 output check | S4 full |
|---|---|---|---|---|---|---|
| Q1 | simple | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| Q2 | complex | 0/3 | 2/3 | 1/3 | 3/3 | 3/3 |
| Q3 | complex | 3/3 | 3/3 | 2/3 | 1/3 | 1/3 |
| Q4 | complex | 0/3 | 0/3 | 0/3 | 3/3 | 2/3 |
| Q5 | complex | 0/3 | 0/3 | 0/3 | 0/3 | 0/3 |
| N1 | simple | 2/3 | - | - | - | 2/3 |
| N2 | simple | 3/3 | - | - | - | 3/3 |
| N3 | complex | 3/3 | - | - | - | 3/3 |
| N4 | complex | 3/3 | - | - | - | 3/3 |
| N5 | complex | 0/3 | - | - | - | 3/3 |
| N6 | simple | 0/3 | - | - | - | 3/3 |

---

## 6. Traces

**Trace 1: Q2 "How many hours of badminton did I play in total?" (failed in the midterm, now 3/3)**

- *Naive (S0, run 1), FAIL:* `get_workouts(start_date="2020-01-01", end_date="2025-12-31")` returned
  "No workouts found", and the agent answered that there are no badminton sessions. In the midterm it
  made no tool call at all. Cause: the model did not know the log covers 2-22 Nov 2026.
- *Engineered (S4, run 1), PASS:* `get_workouts("2026-11-02", "2026-11-22", exercise="Badminton")` →
  `calculator("180+180+180+180+120+180+180+180+180")` = 1560 → `calculator("1560/60")` = 26.
  The first reply was empty, so output validation sent a nudge, and the final answer was
  "You played a total of **26 hours** ... nine sessions: eight at 3 hours each and one at 2 hours."
- *Pattern that fixed it:* the engineered prompt (`LOG_START`, `LOG_END`, `TODAY` and the rule "use the
  calculator for every sum"), plus the empty-answer nudge from output validation.

**Trace 2: Q1 "What muscle does the Bulgarian Split Squat mainly train?" (failed in the midterm, now 3/3)**

- *Midterm (Orion, 1 run), FAIL:* `get_exercise_info("Bulgarian Split Squat")` returned
  `primary_muscle: quads, secondary_muscles: glutes`, but the visible answer was **empty**: Mango wrote
  "mainly trains the quads" only in `reasoning_content`.
- *Engineered (S4, run 1), PASS:* the same single tool call, then the visible answer "The Bulgarian Split
  Squat mainly trains the **quadriceps** (primary muscle), with secondary work on the glutes."
  2 steps, 2,590 tokens. The same in all 3 runs.
- *Pattern that fixed it:* the ANSWER FORMAT rule in the engineered prompt (always write the final answer
  as visible text, one direct sentence), with output validation as a safety net for empty replies
  (not needed in these 3 runs).
- *Honest note:* the re-run naive agent (S0) also passed Q1 3/3 on the local model, so for this simple
  query part of the gain comes from the model setup, not only from the engineering. The midterm failure
  type itself (empty answer) was still common in S0 (4 of 33 runs) and disappeared in S4 (0 of 33).

**Trace 3: Q4 "According to the training guidelines, is my lower-body gym training well planned around
my badminton sessions?" (failed in the midterm, now 2/3)**

- *Naive, FAIL:* `get_workouts` on Oct 2024-Jan 2025 (empty) and `search_guides`, then a generic list of
  rules from the guide with no link to the actual schedule.
- *Engineered (run 3), PASS:* `get_workouts` for the real 3 weeks + `search_guides`, then an answer that
  compares the two: the Saturday Lower B session comes directly before Sunday badminton, which the
  guide advises against. Output validation nudged one empty reply.
- *Pattern:* engineered prompt step "for questions about guidelines, check BOTH the guide and the log".

**Trace 4 (new query, extra): N6 "How did my Back Squat change over the three weeks?" (new query, 0/3 → 3/3)**

- *Naive, FAIL:* four `get_workouts` calls on 2025 date ranges, all empty, then "I couldn't find any
  Back Squat workouts in your log".
- *Engineered (run 1), PASS:* one `get_workouts("2026-11-02", "2026-11-22", exercise="Back Squat")`,
  three calculator calls for volume (1,680 → 1,800 → 1,600), and the answer reports 70 → 75 → 80 kg and
  notices that on 19 Nov reps were cut to 5 "because it felt heavy" (from the log's notes column).
- *Pattern:* engineered prompt (dates), tool result formatting (notes are kept in the formatted table).

**Trace 5 (still fails): Q5 "How much did my deadlift improve from my first to my last session?" (0/3)**

- *Engineered (run 1), FAIL:* `get_workouts` for the full period → `calculator("70 - 60")` → "Your
  deadlift improved by **10 kg** ... 60 kg in your first Romanian Deadlift and 70 kg in your last one."
- *Why it still fails:* this is a trap question. The log has no conventional Deadlift, only Romanian
  Deadlift, which is a different exercise. The correct answer is "there is no Deadlift in the log; did you
  mean Romanian Deadlift?". The model silently treats them as the same. Output validation cannot catch
  it, because 60 and 70 really appear in the tool result. Grounding numbers is not the same as grounding
  *meaning*.
- *Possible fix:* a pre-answer check that the exercise named in the question exactly matches an exercise
  in the tool result, or making `get_workouts` return "no exact match; similar: Romanian Deadlift".

**A regression worth reporting: Q3 chest volume (naive 3/3 → engineered 1/3).** In run 1 the engineered
agent left out Incline Dumbbell Press, computed only Bench Press (1,440 → 1,560 kg) and said volume rose
by 120 kg. In run 2, output validation flagged numbers it could not find in any tool result (480, 600,
1440: they came from calculator steps the model did again), the duplicate-call guardrail blocked a
repeated calculator call, and the extra turns used up the 8-step limit. Here the harness made a long
multi-step task harder for a 9B model: more feedback messages, longer context, more chances to drift.

---

## 7. Cost analysis

Mango ran locally, so tonight's experiments cost nothing in API fees (about 831k tokens in total over
all 111 runs). To estimate a real deployment cost I use the listed price of a public serverless provider for this same model:
$0.431 per million input tokens and $1.12 per million output tokens. The runner records total tokens
only, so I assume about 90% are input tokens (an agent resends the whole conversation every step, so
input dominates), which gives about **$0.50 per million tokens**.

| | Naive (S0) | Engineered (S4) |
|---|---|---|
| Avg tokens per query | 3,958 | 7,443 (1.9x) |
| Est. cost per query | ~$0.0020 | ~$0.0037 |
| Est. cost per 1,000 queries | ~$2.0 | ~$3.7 |
| Success (strict) | 52% | 70% |
| Est. cost per *correct* answer | ~$0.0038 | ~$0.0053 |
| Avg latency (local RTX 4070) | 15.2 s | 26.6 s |

Where the extra tokens come from: (1) the engineered system prompt is longer and is sent again at every
step, (2) the agent makes more tool calls (3.7 vs 2.1) because it now checks data instead of guessing, and
(3) harness messages (nudges, error feedback) add turns. The budget stop (30,000 tokens, 12 tool calls,
8 steps) caps the worst case: the most expensive full-agent run used 22,221 tokens.

Is it worth it? In money, a correct answer costs about 40% more. But a wrong answer about someone's
training is worse than no answer, and the cost is still well under one cent per query, so for this use
case I think the trade is worth it. The latency (27 s on a laptop GPU) is the bigger practical cost.

---

## 8. What I learned

1. **Most midterm failures were context problems, not intelligence problems.** Telling the model the
   date range of the log and today's date fixed Q2, N6 and most "no data found" failures. The cheapest
   pattern gave the biggest gain.
2. **Mango often answers inside `reasoning_content` or with an empty `content`.** Output validation
   (nudge, then fallback) removed every empty answer, but the fallback can pass raw reasoning to the
   user. That is why I report a strict success rate.
3. **More harness is not always better.** On Q3 the extra validation messages and the duplicate-call
   guardrail pushed a long calculation past the step limit. Each check adds context, and a 9B model has
   less room to recover.
4. **Grounding numbers is not grounding meaning.** Q5 passes every numeric check and is still wrong.
5. **Self-hosting is a real fallback.** When the hosted model is not available, running the official quantized
   weights locally behind the same OpenAI-compatible API needed only a two-line change.

---

## 9. Limitations

- The automatic checker uses keyword and number patterns. It can be fooled by an answer that
  mentions the right words for the wrong reason, so I also read the failed and borderline answers myself.
- The results come from a 4-bit quantized copy of Mango 1.5 on my laptop, not from Orion.
  The agent code is the same, but the numbers may differ somewhat on the full-precision model.
- The output-validation fallback can return the model's raw reasoning as the answer; the automatic
  checker counts these as passes, so I also report a strict success rate (section 5).
- Three runs per query is a small sample, so differences of one run should not be over-interpreted.
- The midterm failure log reports a single run; for a fair comparison, the naive agent was run
  again under the same conditions as the engineered one (S0).

---

## How to run

1. `pip install -r requirements.txt`
2. Copy `.env.example` to `.env` and add `ORION_API_KEY`.
3. Open `fitlog_agent_final_orion.ipynb` and run all cells. The experiments in section 8 take about
   30-45 minutes and can be stopped and resumed; finished runs are skipped.
4. Without Orion: load `CMKL/MANGO1.5-Qwen3.5-9B-GGUF` (Q4_K_M) in LM Studio, start its server on
   port 1234, and run `fitlog_agent_final_local.ipynb` (this is how the results in section 5 were made).
