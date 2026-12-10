# Harness Engineering with Claude and Claude Code — Complete Execution Log, Agent Architecture & Manual Replication Guide

This document is the **complete, end-to-end record** of everything performed to build, verify, run, analyze, and package the **Harness Engineering Capstone** (`cd15315`). It is written to be **extra verbose and self-contained** so that you can understand:

1. **What actually happened** chronologically across every phase of execution (including what failed or behaved unexpectedly on the first try and how it was resolved).
2. **What the agent roles were**—both at the **orchestration/build level** (the coordinator and parallel subagents/background workers that built and verified the workspace) and at the **application/domain level** (the four Claude-powered/Claude-Code systems themselves).
3. **How every system and agent was invoked** (exact CLI commands, environment variables, virtual environments, models, and flags).
4. **What the exact observed results were** (test counts, run IDs, per-claim outcomes, turn-by-turn `stop_reason` traces, token counts, eval scores, byte sizes, and validator outputs).
5. **How to replicate every single step manually** from scratch in your own terminal.

All official project instructions and the Task List checklist image are persisted in:
- [`../instructions/Harness Engineering with Claude and Claude Code Project.md`](../instructions/Harness%20Engineering%20with%20Claude%20and%20Claude%20Code%20Project.md)
- [`../instructions/Pasted image 20261122114615.png`](../instructions/Pasted%20image%2020261122114615.png)

---

## 1. Chronological Narrative: What Actually Happened

The capstone was completed across two work sessions because the live Anthropic API key was added between sessions. Here is the exact timeline of what occurred:

### Phase 1 — Initial Bootstrap & Offline Verification (`2026-11-22`)
1. **Prerequisite & Workspace Audit:**
   - Verified `Python 3.13.16` and `git 2.50.1` were available on macOS (`darwin`).
   - Verified all four completed reference implementations (`solution/` directories) were present under `01-ai_engineering/project/instructions/projects/`.
   - Checked for `ANTHROPIC_API_KEY` in the shell and `.env`; **it was not yet set**, which blocked live Claude API runs for Systems 1 and 2.
2. **Parallel Subagent Setup (4 Isolated Virtual Environments):**
   - Because each system pins incompatible Anthropic SDK versions (`anthropic==0.39.0` + `httpx<0.28` in System 1 vs `anthropic==0.69.0` in System 2 vs offline validator in System 3 vs `anthropic>=0.40` + `pydantic>=2.6` in System 4), four parallel subagents were launched—one per system—to create an isolated `.venv`, install `pip install -e ".[dev]"`, and execute `pytest tests/ -v`.
   - **Results from Phase 1:**
     - **System 1**: `.venv` created; `pytest tests/ -v` → **30 passed** (`system1/pytest.log`). Live run deferred pending `ANTHROPIC_API_KEY`.
     - **System 2**: `.venv` created; `pytest tests/ -v` → **28 passed, 2 skipped** (`system2/pytest.log`), because the two artifact-contract tests in `tests/test_antipatterns.py` (`test_assembled_context_active_segment_byte_exact` and `test_budget_json_section_counts_sum_consistently`) skip until a live `runs/<run_id>/` exists. Live run deferred pending `ANTHROPIC_API_KEY`.
     - **System 3**: `.venv` created; `pytest tests/ -v` → **35 passed**; offline validator `python -m ecommerce_team_config .` → printed **`OK` (exit `0`)**; captured `validator.log`, `claude_structure.txt`, and full `config_snapshot/` (`CLAUDE.md` + `.claude/`).
     - **System 4**: `.venv` created; `pytest tests/ -v` → **33 passed**; seeded `data/warm.sqlite` with 40 defects from `fixtures/defects.json`; ran Shift C offline against `--recorded-response fixtures/recorded_responses/shift_C_2026-04-30.json` → returned **`shift C: 17 new defects`**, updated `hot_state.json` (**965 bytes**), and appended 1 line to `shift_scratchpad.jsonl`.

### Phase 2 — Instruction Review, Live API Execution, Reflection Brief & Packaging (`2026-11-27`)
1. **Persisted Updated Instructions + Task List Image:**
   - Diffed the Obsidian clipping (`/Users/fernandoshigeruwakabayashi/Desktop/Projetos/Obsidian_00/Clippings/Harness Engineering with Claude and Claude Code Project.md`) against `project/instructions/Harness Engineering with Claude and Claude Code Project.md` (`DIFF_EXIT=0`, identical text).
   - Located the embedded Obsidian Task List image (`Pasted image 20261122114615.png`) in `Obsidian_00/files/`, inspected all 7 checklist items visually, and copied **both** the markdown file and the PNG into `project/instructions/`.
2. **Unblocked Live Runs via `.env`:**
   - Discovered `01-ai_engineering/.env` (created Nov 23) now contained `ANTHROPIC_API_KEY=...` (verified the key name via `grep -o '^[A-Z_]*='` without ever printing the secret).
   - Verified all four `.venv/bin/python` symlinks from Phase 1 were still healthy (`Python 3.13.16`).
3. **Concurrent Live Execution of Systems 1 & 2:**
   - Launched **System 1** (`claims_intake.run --all`) and **System 2** (`retail_context.run --all` followed immediately by `pytest tests/ -v`) concurrently as asynchronous background tasks, sourcing `01-ai_engineering/.env` inside each subshell.
   - **System 2 finished first (exit `0`):**
     - Run ID: `20261127-180646`
     - Baseline `38,708` tokens → Assembled `16,905` tokens (**56.33% reduction**, passing ≥50%).
     - Main eval: **6/6 passed** (passing ≥5/6).
     - Control eval (with `# Case Facts` stripped): Q1 passed, **Q6 regressed** (passing ≥1 regression).
     - Re-ran `pytest tests/ -v`: **30 passed in 1.13s** (all 30 green, 0 skipped!).
     - Copied `budget.json`, `context.md`, `eval.jsonl`, and `eval_control.jsonl` into `done/system2/`.
   - **System 1 finished second (exit `0`):**
     - Run ID: `20261127_180635` (model `claude-haiku-4-5-20251001`, total cost **`$0.1418`**).
     - Processed all 8 claim fixtures cleanly: **5 routed**, **3 escalated**.
     - `claim_03_water_damage` demonstrated full **dynamic decomposition** (6 turns, 1 `request_clarification` call on Turn 3, routed to `property_damage` / `high`).
     - Interestingly, on `claim_01_kitchen_fire` (3 turns), `claim_02_stolen_bike` (2 turns), and `claim_06_low_confidence_escalation` (3 turns), Haiku 4.5 emitted `stop_reason: "end_turn"` right after recording facts without calling a terminal tool—demonstrating live why the deterministic `_escalate_without_terminal()` backstop in `claims_intake/run.py` exists! Every claim still terminated cleanly with exit code `0`.
     - Copied `summary.md`, `escalations.jsonl`, `traces/` (all 8 JSONL traces), and `queues/` (`auto.jsonl`, `liability.jsonl`, `property_damage.jsonl`) into `done/system1/`.
4. **Source Code Deep-Dive & Reflection Brief Authoring:**
   - Read core implementation files across all four systems (`loop.py`, `tools.py`, `run.py`, `test_antipatterns.py`, `compressor.py`, `client.py`, `CLAUDE.md`, `.claude/rules/api.md`, `.claude/skills/deploy-check/SKILL.md`, `warm.py`, `recovery.py`, `state.py`) to guarantee exact function names, line quotes, and architectural accuracy.
   - Wrote [`reflection-brief.md`](./reflection-brief.md) answering all **20 prompts** (Part 1: Per-system 1–13; Part 2: Synthesis 14–18; Part 3: Honest assessment 19–20), citing concrete artifacts from our own runs in every single answer.
5. **Submission Packaging & Verification:**
   - Packaged `system1/`, `system2/`, `system3/`, `system4/`, and `reflection-brief.md` directly at the **top level** of [`harness-engineering-submission.zip`](./harness-engineering-submission.zip) (no wrapper folder, excluding `.DS_Store` / `__MACOSX`) and verified all **52 archived entries** via `unzip -l`.

---

## 2. Agent Roles, What They Did, How They Were Invoked & Their Results

There are **two distinct layers of agents** in this project:
1. **Workspace Build & Verification Agents** — the agents/tasks we used to build, test, run, inspect, and package the capstone.
2. **Domain Agents Inside the Four Systems** — the Claude/Claude-Code agent architectures that the capstone itself evaluates.

### 2A. Workspace Build & Verification Agents (Our Execution Workflow)

| Agent / Worker Role | Phase | How It Was Invoked | Exact Responsibilities | Observed Result |
|---|---|---|---|---|
| **Coordinator Agent** *(Main Antigravity Session)* | Phases 1 & 2 | Interactive user prompt in workspace `01-ai_engineering` | Read project instructions + Task List PNG; persisted instructions into `project/instructions/`; audited `.env` and `.venv`s; orchestrated parallel workers; read source code & traces; authored `reflection-brief.md` and `done/README.md`; packaged and verified submission `.zip`. | All 7 checklist tasks completed; 128/128 tests passing; 20/20 brief questions grounded in real artifacts; flat 52-file `.zip` verified. |
| **System 1 Setup Subagent** *(Build/Test Worker)* | Phase 1 (Nov 22) | Parallel subagent assigned to `Build a Claims Intake Agent.../solution` | Create `.venv`, install `pip install -e ".[dev]"` (`anthropic==0.39.0`, `httpx<0.28`), run `pytest tests/ -v`, save log to `done/system1/pytest.log`. | `.venv` healthy; **30 passed** (including static AST anti-pattern checks). |
| **System 2 Setup Subagent** *(Build/Test Worker)* | Phase 1 (Nov 22) | Parallel subagent assigned to `Engineer a Long-Conversation Context Strategy.../solution` | Create `.venv`, install `pip install -e ".[dev]"` (`anthropic==0.69.0`), run `pytest tests/ -v`, save log to `done/system2/pytest.log`. | `.venv` healthy; **28 passed, 2 skipped** (awaiting live run artifacts). |
| **System 3 Setup & Validation Subagent** *(Build/Test/Run Worker)* | Phase 1 (Nov 22) | Parallel subagent assigned to `Configure Claude Code.../solution` | Create `.venv`, install `pip install -e ".[dev]"`, run `pytest tests/ -v`, run `python -m ecommerce_team_config .`, snapshot `CLAUDE.md` + `.claude/` into `done/system3/config_snapshot/`. | **35 passed**; validator printed **`OK` (exit `0`)**; 9 `.claude/` files + `CLAUDE.md` captured. |
| **System 4 Setup & Offline-Shift Subagent** *(Build/Test/Run Worker)* | Phase 1 (Nov 22) | Parallel subagent assigned to `Build a Multi-Shift Quality Monitoring System.../solution` | Create `.venv`, install `pip install -e ".[dev]"`, run `pytest tests/ -v`, seed `data/warm.sqlite` (40 defects), run `shift_monitor run-shift` offline with recorded response, copy outputs to `done/system4/`. | **33 passed**; **`shift C: 17 new defects`**; `hot_state.json` = **965 bytes**; 1 line appended to `shift_scratchpad.jsonl`. |
| **Live-Run Background Task 1** *(System 1 Execution)* | Phase 2 (Nov 27) | `run_command` (backgrounded): `source .env && .venv/bin/python -m claims_intake.run --all \| tee done/system1/run.log` | Execute all 8 claim fixtures against live Anthropic Messages API (`claude-haiku-4-5-20251001`) and write traces, queues, escalations, and `summary.md`. | **Exit `0`**; run `20261127_180635`; 5 routed, 3 escalated; total cost **`$0.1418`**. |
| **Live-Run Background Task 2** *(System 2 Execution + Retest)* | Phase 2 (Nov 27) | `run_command` (backgrounded): `source .env && .venv/bin/python -m retail_context.run --all \| tee done/system2/run.log && .venv/bin/pytest tests/ -v \| tee done/system2/pytest.log` | Run full 4-stage compression + 6 evals + 2 control evals against live API, then re-run full `pytest` suite to activate artifact verification tests. | **Exit `0`**; run `20261127-180646`; **56.33%** reduction; **6/6** evals passed; **Q6** regressed in control; **`30 passed in 1.13s`**. |

---

### 2B. Domain Agents Inside the Four Systems (Detailed Architecture & Results)

#### System 1 — Insurance Claims Intake Agent (`claims_intake`)
- **Role:** Autonomous ReAct-style claims triage agent that ingests a claimant's initial report, looks up policy coverage, extracts structured case facts, optionally asks a clarifying question when claim type is ambiguous (**dynamic decomposition**), classifies claim type + severity, and calls a single terminal tool (`route_to_adjuster` or `escalate_to_human`).
- **How It Works & How It Is Invoked:**
  - Invoked via `python -m claims_intake.run --all` (default model `claude-haiku-4-5-20251001`, budget `--max-input-tokens 500000`, `--max-wall-clock-s 180.0`).
  - **Loop controller (`claims_intake/loop.py::run`)**: Strictly `stop_reason`-driven (`while True`). Continues **iff** `response.stop_reason == "tool_use"`, returns `FinalState` **iff** `response.stop_reason == "end_turn"`, and raises `UnexpectedStopReason` otherwise.
  - **7 Tools (`claims_intake/tools.py`)**: `lookup_policy`, `record_claim_fact`, `classify_claim`, `assess_severity`, `request_clarification`, and two terminal tools (`route_to_adjuster`, `escalate_to_human`). Errors are never raised to the loop; `_err(category, retryable, message)` returns structured JSON (`is_error`, `error_category`, `is_retryable`, `message`).
  - **Deterministic Backstop (`claims_intake/run.py::_escalate_without_terminal`)**: If the loop returns cleanly on `end_turn` but `not session.terminal_called`, Python deterministically routes the claim through `escalate_to_human` so no claim is ever silently dropped.
  - **Static Anti-Pattern Audit (`tests/test_antipatterns.py`)**: AST tests forbid string-membership checks against model text, hardcoded integer loop caps (`for _ in range(N)` / `while turn < N`), and Python `if claim_type == "..."` branching outside `tools.py`/`pricing.py`.
- **Exact Results from Our Live Run (`runs/20261127_180635`):**

| Claim Fixture | Policy | Outcome | Claim Type | Severity | Turns | Clarifications | Input / Output Tokens | Est. Cost | Notes |
|---|---|---|---|---|---:|---:|---:|---:|---|
| `claim_01_kitchen_fire` | `POL-1001` | `escalated` | — | `-` | 3 | 0 | 9,535 / 584 | `$0.0125` | Stopped on Turn 3 (`end_turn`) after 6 facts; caught by `_escalate_without_terminal` |
| `claim_02_stolen_bike` | `POL-1007` | `escalated` | — | `-` | 2 | 0 | 6,050 / 385 | `$0.0080` | Stopped on Turn 2 (`end_turn`) after 3 facts; caught by `_escalate_without_terminal` |
| `claim_03_water_damage` | `POL-1004` | `routed` | `property_damage` | `high` | 6 | **1** | 21,847 / 1,122 | `$0.0275` | **Dynamic decomposition**: `lookup_policy` → 5× `record_claim_fact` → `request_clarification` → `classify_claim` + `assess_severity` → `route_to_adjuster` → `end_turn` |
| `claim_04_neighbor_injury` | `POL-1002` | `routed` | `liability` | `high` | 5 | 0 | 17,087 / 834 | `$0.0213` | Routed cleanly to `queues/liability.jsonl` |
| `claim_05_auto_collision` | `POL-1003` | `routed` | `auto` | `high` | 4 | 0 | 14,695 / 947 | `$0.0194` | Routed cleanly to `queues/auto.jsonl` |
| `claim_06_low_confidence_escalation` | `POL-1008` | `escalated` | — | `-` | 3 | 0 | 9,451 / 585 | `$0.0124` | Ambiguous storm damage; escalated to `escalations.jsonl` |
| `claim_07_tree_falls_on_car` | `POL-1005` | `routed` | `auto` | `medium` | 4 | 0 | 14,745 / 983 | `$0.0197` | Routed cleanly to `queues/auto.jsonl` |
| `claim_08_minor_porch_damage` | `POL-1006` | `routed` | `property_damage` | `low` | 5 | 0 | 17,282 / 791 | `$0.0212` | Routed cleanly to `queues/property_damage.jsonl` |
| **Total** | **8 claims** | **5 routed / 3 escalated** | — | — | — | **1** | **110,692 / 6,231** | **`$0.1418`** | **Exit code `0`; `pytest tests/ -v`: 30 passed** |

---

#### System 2 — Retail Support Context Strategy (`retail_context`)
- **Role:** Four-stage intra-session context engineering pipeline for a 48-turn multi-issue retail support transcript (resolved refund → resolved subscription cancellation → active `AVS_MISMATCH` payment-method update).
- **How It Works & How It Is Invoked:**
  - Invoked via `python -m retail_context.run --all` (model `claude-haiku-4-5-20251001`, SDK path via `ANTHROPIC_API_KEY`).
  - **Stage 1 (`pruner.py`)**: Deterministic zero-LLM pruning of 57-field `lookup_order` JSON payloads down to 5 essential fields.
  - **Stage 2 (`case_facts.py`)**: Single LLM extraction into a schema-validated 12-field `# Case Facts` Markdown block pinned at the **top** of the context window.
  - **Stage 3 (`compressor.py`)**: Summarizes **only** segments with `status == "resolved"` (`summarize_segment()` raises `ValueError` if called on the active segment); preserves the active segment (turns 29–48) **byte-exact verbatim** at the **bottom** boundary to avoid "lost in the middle" degradation.
  - **Stage 4 (`assemble.py` & `eval.py`)**: Computes model-authoritative token counts via Anthropic's `messages.count_tokens` endpoint, then evaluates 6 factual recall questions (`eval.jsonl`) plus a 2-question control (`eval_control.jsonl`) with `# Case Facts` stripped.
- **Exact Results from Our Live Run (`runs/20261127-180646`):**
  - **Token Reduction (`system2/budget.json`)**:
    - Baseline transcript: **`38,708` tokens**
    - Assembled context: **`16,905` tokens** (**`56.33%` reduction**, ≥50% required)
    - Breakdown: `case_facts` = **`204`**, `resolved_refund` = **`407`** (compressed from `12,334`), `resolved_subscription` = **`523`** (compressed from `11,475`), `active` = **`15,789`** (verbatim, 93.4% of assembled context).
  - **Evaluation (`system2/eval.jsonl`)**: **6/6 PASSED**
    - `Q1` (refund amount `22.14`) → **PASS**
    - `Q2` (cancel reason `duplicate`) → **PASS**
    - `Q3` (failure code `AVS_MISMATCH`) → **PASS**
    - `Q4` (card last-4 `7782`) → **PASS**
    - `Q5` (proration refund `prorated`) → **PASS**
    - `Q6` (exact structured status token `in_progress`) → **PASS**
  - **Control Comparison (`system2/eval_control.jsonl`, `# Case Facts` stripped)**:
    - `Q1` → **PASS** (still recoverable from `resolved_refund` summary)
    - `Q6` → **FAIL (REGRESSED)** — model answered `# Status: Unknown`, proving `# Case Facts` is essential for exact machine-readable state tokens.
  - **Tests (`system2/pytest.log`)**: **30 passed in 1.13s** (all 30 green after live run).

---

#### System 3 — E-Commerce Team Claude Code Config (`ecommerce_team_config`)
- **Role:** Declarative multi-surface Claude Code configuration architecture for a React + Node.js + PostgreSQL monorepo, paired with an offline Python validator.
- **How It Works & How It Is Invoked:**
  - Invoked offline via `python -m ecommerce_team_config .` (no API key required).
  - Validates:
    1. **Project-level entry point** (`CLAUDE.md`) with modular `@`-imports (`@.claude/standards/{frontend,api,database,testing}.md`) and explicit scope boundaries (`./CLAUDE.md` shared in git vs `~/.claude/` personal user-level config).
    2. **Three path-scoped rules** (`.claude/rules/{api,react,tests}.md`) using YAML `paths:` globs (e.g., `paths: ["src/api/**/*"]` in `api.md`, and cross-cutting `**/*.test.ts(x)` in `tests.md`) evaluated with `pathspec`.
    3. **Project-scoped slash command** (`.claude/commands/review.md`) codifying the team's PR review checklist.
    4. **Forked read-only sub-agent skill** (`.claude/skills/deploy-check/SKILL.md`) declaring `context: fork` and a strict read-only `allowed-tools` list (`Read`, `Grep`, `Glob`, read-only `Bash(git ...)` and `Bash(gh pr ...)`), isolating verbose discovery output from the main session and preventing file writes or pushes.
- **Exact Results:**
  - `pytest tests/ -v`: **35 passed** (`system3/pytest.log`).
  - `python -m ecommerce_team_config .`: **`OK`**, **`EXIT_CODE: 0`** (`system3/validator.log`).
  - Full snapshot captured in `system3/config_snapshot/` and indexed in `system3/claude_structure.txt`.

---

#### System 4 — Multi-Shift Quality Monitoring Orchestrator (`shift_monitor`)
- **Role:** Layer 3 cross-session orchestrator that runs once per manufacturing shift indefinitely, coordinating a 3-tier memory architecture (Hot JSON state + Warm SQLite DB + Cold archive), crash recovery, and isolated fork-and-scratchpad hypothesis investigation.
- **How It Works & How It Is Invoked:**
  - Seeded warm tier once with 40 defects from `fixtures/defects.json` into `data/warm.sqlite`.
  - Invoked offline via `python -m shift_monitor run-shift --shift C --warm-db data/warm.sqlite --since 2026-04-01T00:00:00Z --recorded-response fixtures/recorded_responses/shift_C_2026-04-30.json`.
  - **Push-down SQL (`shift_monitor/warm.py`)**: `WarmStore.defects_since(since_ts, limit=50)` filters via indexed SQL (`idx_defects_ts` on `defects(ts)`) so the model sees only new defects (`17`) rather than full history (`40`).
  - **Bounded Atomic Hot State (`shift_monitor/state.py`)**: `HotState.write_atomic()` enforces `HOT_STATE_BYTE_BUDGET = 5_120` bytes and `MAX_RECENT_HASHES = 20`, writing via `tempfile.NamedTemporaryFile` + `os.fsync()` + atomic `os.replace()`.
  - **Crash Recovery (`shift_monitor/recovery.py`)**: `decide(state, now)` compares `now - state.steps[-1].ts` against `STALE_RESUME_THRESHOLD_MINUTES = 30` (~1/16 of an 8-hour shift) to decide `"resume"` vs `"fresh"` (restarting with an injected summary when stale).
- **Exact Results:**
  - `pytest tests/ -v`: **33 passed** (`system4/pytest.log`).
  - Shift C execution (`system4/shift_run.log`): **`shift C: 17 new defects`** (of 40 total in `warm.sqlite`), printing the Shift C capacitor-bank-C-7 / lot `2026-0430-B` quarantine summary.
  - `system4/hot_state.json`: **965 bytes** (18.8% of the 5,120-byte budget).
  - `system4/shift_scratchpad.jsonl`: **1 JSONL line appended** (`323 bytes`).

---

## 3. Complete Step-by-Step Manual Replication Playbook

You can replicate every single step we performed from scratch by running the commands below in order on macOS/Linux.

### Step 0 — Persist Instructions, Set Path Variables & Load `ANTHROPIC_API_KEY`

```bash
# 1. Define workspace paths
PROJECT_ROOT="/Users/fernandoshigeruwakabayashi/Desktop/Projetos/Claude/udacity_ms/01-ai_engineering/project"
SYSTEMS="$PROJECT_ROOT/instructions/projects"
DONE="$PROJECT_ROOT/done"

# 2. Persist the Obsidian instructions markdown + Task List PNG into project/instructions/
cp "/Users/fernandoshigeruwakabayashi/Desktop/Projetos/Obsidian_00/Clippings/Harness Engineering with Claude and Claude Code Project.md" \
   "$PROJECT_ROOT/instructions/Harness Engineering with Claude and Claude Code Project.md"
cp "/Users/fernandoshigeruwakabayashi/Desktop/Projetos/Obsidian_00/files/Pasted image 20261122114615.png" \
   "$PROJECT_ROOT/instructions/Pasted image 20261122114615.png"

# 3. Create evidence folders
mkdir -p "$DONE/system1" "$DONE/system2" "$DONE/system3" "$DONE/system4"

# 4. Load ANTHROPIC_API_KEY from .env (without echoing the secret)
set -a
source "/Users/fernandoshigeruwakabayashi/Desktop/Projetos/Claude/udacity_ms/01-ai_engineering/.env"
set +a

# 5. Verify prerequisites
python3 --version   # Expect Python 3.10+ (observed: 3.13.16)
git --version       # Observed: 2.50.1
test -n "$ANTHROPIC_API_KEY" && echo "API_KEY_READY"
```

---

### Step 1 — System 1: Build, Test, Run Live & Capture Evidence (Tasks 1 & 2)

```bash
cd "$SYSTEMS/Build a Claims Intake Agent with a stop_reason-Driven Loop/exercises/03-dynamic-decomposition/solution"

# 1. Create isolated venv and install pinned dependencies (anthropic==0.39.0, httpx<0.28)
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

# 2. Run all 30 tests (unit tests + static AST anti-pattern audit)
pytest tests/ -v 2>&1 | tee "$DONE/system1/pytest.log"
# Verify: "30 passed"

# 3. Run all 8 claim fixtures live against Claude Haiku 4.5
python -m claims_intake.run --all 2>&1 | tee "$DONE/system1/run.log"
# Verify: exit code 0, summary path printed, total cost ~$0.05–$0.20

# 4. Copy the latest run's artifacts into done/system1/
LATEST_SYS1=$(ls -1dt runs/*/ | head -n 1)
cp "${LATEST_SYS1}summary.md" "${LATEST_SYS1}escalations.jsonl" "$DONE/system1/"
cp -R "${LATEST_SYS1}traces" "${LATEST_SYS1}queues" "$DONE/system1/"

# 5. Inspect summary and dynamic-decomposition trace
cat "$DONE/system1/summary.md"
cat "$DONE/system1/traces/claim_03_water_damage.jsonl"

deactivate
```

---

### Step 2 — System 2: Build, Run Live, Re-Test (30/30) & Capture Evidence (Tasks 1 & 3)

```bash
cd "$SYSTEMS/Engineer a Long-Conversation Context Strategy for a Retail Support Copilot/04-assemble-and-locate/solution"

# 1. Create isolated venv and install pinned dependencies (anthropic==0.69.0)
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

# 2. Initial test run (expect 28 passed, 2 skipped until a live run creates runs/<run_id>/)
pytest tests/ -v

# 3. Run context pipeline + 6 eval questions + 2-question case-facts-stripped control
python -m retail_context.run --all 2>&1 | tee "$DONE/system2/run.log"
# Verify: reduction >= 50% (ours: 56.33%), eval >= 5/6 (ours: 6/6), control regresses >= 1 (ours: Q6)

# 4. Re-run pytest so the 2 artifact-verification tests execute and pass (expect 30 passed)
pytest tests/ -v 2>&1 | tee "$DONE/system2/pytest.log"

# 5. Copy artifacts into done/system2/
LATEST_SYS2=$(ls -1dt runs/*/ | head -n 1)
cp "${LATEST_SYS2}budget.json" "${LATEST_SYS2}context.md" \
   "${LATEST_SYS2}eval.jsonl" "${LATEST_SYS2}eval_control.jsonl" \
   "$DONE/system2/"

# 6. Inspect token budget
cat "$DONE/system2/budget.json"

deactivate
```

---

### Step 3 — System 3: Build, Test, Validate Offline & Snapshot `.claude/` (Tasks 1 & 4)

```bash
cd "$SYSTEMS/Configure Claude Code for a Multi-Surface Monorepo Team/04-plan-mode-and-explore-decision-doc/solution"

# 1. Create isolated venv and install (offline validator; no Anthropic SDK)
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

# 2. Run all 35 validator tests
pytest tests/ -v 2>&1 | tee "$DONE/system3/pytest.log"
# Verify: "35 passed"

# 3. Run the validator against the repository root
python -m ecommerce_team_config . 2>&1 | tee "$DONE/system3/validator.log"
echo "EXIT_CODE: $?" >> "$DONE/system3/validator.log"
# Verify: prints "OK" and exits 0

# 4. Capture .claude/ tree and full config snapshot
find .claude -type f | sort > "$DONE/system3/claude_structure.txt"
mkdir -p "$DONE/system3/config_snapshot"
cp CLAUDE.md "$DONE/system3/config_snapshot/"
cp -R .claude "$DONE/system3/config_snapshot/"

deactivate
```

---

### Step 4 — System 4: Build, Test, Seed Warm DB & Run Shift Offline (Tasks 1 & 5)

```bash
cd "$SYSTEMS/Build a Multi-Shift Quality Monitoring System with Claude Orchestration/04-fork-scratchpad/solution"

# 1. Create isolated venv and install (anthropic>=0.40, pydantic>=2.6)
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

# 2. Run all 33 orchestration tests
pytest tests/ -v 2>&1 | tee "$DONE/system4/pytest.log"
# Verify: "33 passed"

# 3. Seed the SQLite warm tier once with all 40 defects
mkdir -p data
python -c "import json; from pathlib import Path; from shift_monitor.warm import WarmStore; \
w=WarmStore(Path('data/warm.sqlite')); w.initialize(); \
w.insert_many(json.load(open('fixtures/defects.json')))"

# 4. Run Shift C offline against the recorded response (no API spend)
python -m shift_monitor run-shift \
  --shift C \
  --warm-db data/warm.sqlite \
  --since 2026-04-01T00:00:00Z \
  --recorded-response fixtures/recorded_responses/shift_C_2026-04-30.json \
  2>&1 | tee "$DONE/system4/shift_run.log"
# Verify: "shift C: 17 new defects" + Shift C summary printed

# 5. Copy state and scratchpad evidence into done/system4/ and check byte size
cp data/hot_state.json data/shift_scratchpad.jsonl "$DONE/system4/"
wc -c "$DONE/system4/hot_state.json"   # Verify under 5,120 bytes (ours: 965 bytes)

deactivate
```

---

### Step 5 — Author the Evidence-Grounded Reflection Brief (Task 7)

```bash
cp "$SYSTEMS/Project-Harness Engineering with Claude and Claude Code/reflection-brief-template.md" \
   "$DONE/reflection-brief.md"
```

Fill in all 20 prompts in [`reflection-brief.md`](./reflection-brief.md), citing exact numbers, file paths, run IDs, and quoted config/trace lines from your own Steps 1–4 outputs:
- **Part 1 (Q1–Q13):** Per-system evidence (System 1 trace & cost; System 2 `budget.json` & Q6 control regression; System 3 `api.md` glob frontmatter, `deploy-check/SKILL.md` `context: fork` + `allowed-tools`, validator `OK`; System 4 `17/40` defects via `idx_defects_ts`, 30-min `recovery.py` threshold, `965`-byte `hot_state.json`).
- **Part 2 (Q14–Q18):** Cross-system synthesis (Model/Harness/Orchestration 3 layers; deterministic code vs prompt guidance; System 2 intra-session vs System 4 cross-session context management; failure modes proven by tests rather than one happy run; System 1 blast radius & `Budget` kill switch).
- **Part 3 (Q19–Q20):** Honest assessment (missing `ANTHROPIC_API_KEY` + Haiku early `end_turn` backstop; proposed one-time continuation nudge before `_escalate_without_terminal`).

---

### Step 6 — Package & Verify the Flat Submission Archive

Per the submission instructions, `system1/`, `system2/`, `system3/`, `system4/`, and `reflection-brief.md` must sit at the **top level** of a single `.zip` with **no wrapper folder**:

```bash
cd "$DONE"
rm -f harness-engineering-submission.zip
zip -r harness-engineering-submission.zip \
  system1 system2 system3 system4 reflection-brief.md \
  -x "*.DS_Store" "*__MACOSX*"

# Verify flat top-level structure (52 files, no wrapper directory)
unzip -l harness-engineering-submission.zip
```

---

## 4. Final Artifact Inventory (`project/done/`)

```text
done/
├── README.md                              ← This complete execution log & manual replication guide
├── reflection-brief.md                    ← Completed 20-prompt evidence-grounded brief
├── harness-engineering-submission.zip     ← Submission-ready flat zip (52 files, no wrapper folder)
├── system1/
│   ├── pytest.log                         ← 30 passed
│   ├── run.log                            ← Live CLI output (exit 0, $0.1418)
│   ├── summary.md                         ← 8-claim summary table (run 20261127_180635)
│   ├── escalations.jsonl                  ← 3 escalated claims (deterministic backstop)
│   ├── queues/                            ← auto.jsonl, liability.jsonl, property_damage.jsonl
│   └── traces/                            ← 8 per-claim JSONL traces (including claim_03_water_damage.jsonl)
├── system2/
│   ├── pytest.log                         ← 30 passed in 1.13s (re-run after live run)
│   ├── run.log                            ← Live CLI output (exit 0)
│   ├── budget.json                        ← 38,708 → 16,905 tokens (56.33% reduction)
│   ├── context.md                         ← Assembled context (78,493 bytes)
│   ├── eval.jsonl                         ← 6/6 passed
│   └── eval_control.jsonl                 ← Q1 passed, Q6 regressed (proves # Case Facts value)
├── system3/
│   ├── pytest.log                         ← 35 passed
│   ├── validator.log                      ← OK (EXIT_CODE: 0)
│   ├── claude_structure.txt               ← Listing of all 9 .claude/ files
│   └── config_snapshot/                   ← CLAUDE.md + .claude/{commands,rules,skills,standards}/
└── system4/
    ├── pytest.log                         ← 33 passed
    ├── shift_run.log                      ← shift C: 17 new defects + summary
    ├── hot_state.json                     ← 965 bytes (< 5,120-byte budget)
    └── shift_scratchpad.jsonl             ← 1 JSONL hypothesis/conclusion entry (323 bytes)
```
