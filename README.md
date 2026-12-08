# FitLog Agent

An AI agent that answers questions about a personal workout log.
Built for **41-601 Agentic AI** at CMKL University, using the **Mango 1.5 9B** model.

Example questions it can answer:
- "How many hours of badminton did I play in total?"
- "How did my chest training volume change from week 1 to week 3?"
- "Is my lower-body training well planned around my badminton sessions?"

---

## Two versions of the same agent

| Version | Notebook | In short |
|---|---|---|
| **Midterm** (git tag `v1-midterm`) | `fitlog_agent.ipynb` | A simple, naive agent. Used to find out where it fails. |
| **Final (local)** | `fitlog_agent_final_local.ipynb` | **The final version with the reported results.** Runs Mango on a local machine (LM Studio), because the Orion server is sometimes unavailable. |
| **Final (Orion)** | `fitlog_agent_final_orion.ipynb` | The same final code, set to Mango on CMKL's Orion server. Can be run whenever the server is available. |

The two final notebooks have identical code. The only difference is one setting: `BACKEND = "local"` or `BACKEND = "orion"`.

The full write-up is in [`final_report.md`](final_report.md).

---

## Results at a glance

11 test questions, each asked 3 times (33 runs per agent):

| | Naive agent | Engineered agent |
|---|---|---|
| Correct answers | 17 / 33 (52%) | **26 / 33 (79%)** |
| Correct and cleanly written | 17 / 33 (52%) | **23 / 33 (70%)** |
| Tool calls per question | 2.1 | 3.7 |
| Tokens per question | 3,958 | 7,443 |

The engineered agent is more accurate, but uses about twice as many tokens.

---

## How to run

1. Install the packages (once):
   ```
   pip install -r requirements.txt
   ```
2. Copy `.env.example` to `.env` and add the Orion API key:
   ```
   ORION_API_KEY=your-key-here
   ```
3. Open a notebook and run all cells:
   - `fitlog_agent.ipynb` for the midterm version
   - `fitlog_agent_final_orion.ipynb` for the final version on Orion

**To run without Orion (local Mango):**
1. Install [LM Studio](https://lmstudio.ai/download).
2. Download the model `CMKL/MANGO1.5-Qwen3.5-9B-GGUF` (Q4_K_M, about 6 GB).
3. Load it and start the LM Studio server on port 1234.
4. Run `fitlog_agent_final_local.ipynb`.

Notes:
- The full experiment takes about 30-45 minutes. It can be stopped and resumed; finished runs are skipped.
- The first run downloads a small embedding model (`all-MiniLM-L6-v2`, about 90 MB).
- Mango's answers vary a little between runs, so results can differ slightly each time.

---

## Files

```
fitlog-agent/
├── fitlog_agent.ipynb               midterm: the naive agent
├── failure_log.md                   midterm: what went wrong in each test question
├── fitlog_agent_final_local.ipynb   final: engineered agent + results (local Mango)
├── fitlog_agent_final_orion.ipynb   final: same code, set to the Orion server
├── final_report.md                  final: report (results, traces, cost analysis)
├── logs/
│   ├── midterm_traces.json          midterm run
│   ├── final_runs_local_*.jsonl     final experiments, one line per run
│   └── final_*.csv                  final summary tables
├── data/                            the dataset (see below)
├── requirements.txt                 Python packages
├── .env.example                     template for the API key (.env is never uploaded)
└── .gitignore
```

---

## How the midterm agent works

```mermaid
flowchart LR
    Q[User question] --> M[Mango 1.5 9B<br/>via Orion API]
    M -->|tool call| R[Tool registry]
    R --> T1[get_workouts<br/>workout log]
    R --> T2[get_exercise_info<br/>exercise table]
    R --> T3[calculator]
    R --> T4[search_guides<br/>RAG: Chroma + embeddings]
    T1 --> O[Tool result]
    T2 --> O
    T3 --> O
    T4 --> O
    O -->|added to messages| M
    M -->|text answer| A[Final answer]
```

The agent works in a loop:
1. Mango reads the question and decides which tool to call.
2. The code runs the tool and sends the result back to Mango.
3. This repeats until Mango gives a final answer, or until 8 steps are reached.

| Part | What it does |
|---|---|
| **Tools** (4) | Python functions. Each has a JSON schema that tells the model what the tool does. |
| **Tool registry** | Connects the tool name chosen by the model to the Python function (from Week 4 lab). |
| **`llm_call`** | Sends the conversation and the tool list to Mango, and returns its reply (from Week 4 lab). |
| **`run_agent`** | The agent loop described above (from Week 4 lab). |

### The 4 tools

| Tool | What it does |
|---|---|
| `get_workouts(start_date, end_date, exercise=None)` | Returns the workouts between two dates |
| `get_exercise_info(name)` | Returns an exercise's muscles, equipment and how its weight is recorded |
| `calculator(expression)` | Does exact maths, e.g. volume = sets × reps × weight (from Week 4 lab) |
| `search_guides(query)` | Finds the 2 most relevant training guides (RAG with Chroma and `all-MiniLM-L6-v2`) |

### Midterm results

| # | Level | Question | Correct? |
|---|---|---|---|
| 1 | Simple | What muscle does the Bulgarian Split Squat mainly train? | No (empty answer) |
| 2 | Medium | How many hours of badminton did I play in total? | No (no tool call) |
| 3 | Complex | How did my chest training volume change from 2-8 Nov 2026 to 16-22 Nov 2026? | No (invented data) |
| 4 | Complex + RAG | According to the training guidelines, is my lower-body gym training well planned around my badminton sessions? | No (stopped too early) |
| 5 | Trap | How much did my deadlift improve from my first to my last session? | No (wrong dates) |

**0 of 5 correct.** The main reasons:
- The agent did not know which dates the log covers.
- Mango sometimes put its answer in `reasoning_content` and left the visible answer empty.
- The agent did not always stick to what the tools returned.

Details are in [`failure_log.md`](failure_log.md).

Note on the midterm notebook: the 5 questions were run once, and that run is the one reported.
Some setup and data cells were re-run afterwards for display only. They do not call the model,
so the results did not change, but their cell numbers appear out of order.

---

## How the final agent works

```mermaid
flowchart TD
    U[User question] --> P[Context: engineered system prompt]
    P --> L{Loop: stop conditions<br/>max steps, token budget,<br/>tool-call budget}
    L -->|continue| M[Mango 1.5 9B]
    L -->|budget hit| F[Forced final answer]
    M -->|tool call| G[Harness: guardrails<br/>duplicate call, no calc before data]
    G -->|blocked| R[Harness: error recovery<br/>corrective feedback]
    G -->|ok| V[Harness: input validation<br/>arguments, date range]
    V -->|invalid| R
    V -->|valid| T[Tool execution]
    T -->|tool error| R
    T -->|ok| FMT[Context: tool result formatting]
    FMT --> S[(Loop: structured state)]
    R --> S
    S --> L
    M -->|text answer| O[Harness: output validation<br/>empty-response nudge, number grounding]
    O -->|fails, once| L
    O -->|passes| A[Final answer]
    F --> A
```

The final version keeps the same data, tools, model and test questions. It adds checks and limits around the agent, in three layers:

| Layer | What was added | Why |
|---|---|---|
| **Context** (what the model knows) | A detailed system prompt with the log's date range and clear rules; tool results reformatted into short, readable text | The midterm agent did not know the dates and misread raw data |
| **Harness** (checks around the model) | Input validation (check tool arguments before running); guardrails (block repeated calls, no maths before data); error recovery (tell the model what went wrong so it can retry); output validation (catch empty answers and numbers that are not in the data) | The midterm agent sent bad arguments, gave empty answers and invented numbers |
| **Loop** (when to stop) | Structured state; limits on steps, tokens and tool calls | Stops the agent from looping or running up cost |

Each addition can be switched on or off, so its effect can be measured separately.
Every question is asked 3 times per setting, and an automatic checker marks each answer.

---

## Dataset

All data is **mock data** for one example user, created for this project. Because the data is
made up, every correct answer is known, so the agent's answers can be checked exactly.

The example user trains for **3 weeks (2-22 November 2026)** with this weekly routine:

| Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|
| Badminton | Upper A | Badminton | Lower A | Upper B | Lower B | Badminton |

- **Upper / Lower** = upper-body / lower-body gym sessions; **A / B** = two different exercise sets.
- Weights increase slightly each week (progressive overload), e.g. Bench Press 60 → 62.5 → 65 kg.

### `data/workout_log.csv`: training diary (55 rows)

One row = one exercise on one day. Gym rows use sets, reps and weight; badminton rows use
duration. Columns that do not apply are left empty.

| Column | Meaning |
|---|---|
| `date`, `day` | When the exercise was done (YYYY-MM-DD) |
| `session` | Upper A, Upper B, Lower A, Lower B, or Badminton |
| `exercise` | Exercise name, e.g. Bench Press |
| `sets`, `reps`, `weight_kg` | Gym exercises: rounds, repetitions per round, weight |
| `duration_min` | Badminton only: session length in minutes |
| `notes` | Free-text comments |

### `data/exercises.csv`: exercise reference (20 rows)

One row = one exercise: `primary_muscle`, `secondary_muscles`, `equipment`, and `load_note`
(how the weight is recorded, e.g. *weight per dumbbell* vs *total bar weight*).
It includes some exercises that never appear in the log (e.g. Deadlift).

### `data/guides/`: training rules (6 documents, used for RAG)

Short guideline documents with clear, checkable rules: recovery and rest, weekly volume
(10-20 sets per muscle group), progressive overload, deloads, warm-ups, and combining
badminton with gym training.

### Realistic edge cases in the data

Real training logs are messy, so the data contains situations a naive agent may get wrong:

- A missed session (no Upper B on Fri 20 Nov).
- A bodyweight exercise recorded with weight 0 (Pull-Up).
- Dumbbell weights recorded per dumbbell, not in total.
- Similar names (Deadlift vs Romanian Deadlift); only Romanian Deadlift is logged.
- One shorter badminton session (120 min on Wed 11 Nov instead of 180).
- No planned rest day in the routine, although guide 01 recommends one (the only day without training, 20 Nov, is a missed session).
