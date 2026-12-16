# Reflection Brief — Harness Engineering Capstone

**Name:** Fernando Shigeru Wakabayashi
**Date:** 2026-11-27

**Environment**

- Model(s): `claude-haiku-4-5-20251001` (Systems 1 & 2 live Anthropic Messages API); offline deterministic validator (System 3); offline recorded response `fixtures/recorded_responses/shift_C_2026-04-30.json` (System 4)
- OS / Python: macOS (`darwin`) / Python `3.13.16` (four isolated `.venv` environments)
- Approx. API spend: ~$0.35 USD total (`$0.1418` measured in `system1/summary.md` for 8 claims + ~$0.20 estimated across 11 Haiku calls in `system2/run.log` covering fact extraction, 2 segment compressions, 6 evals, and 2 control evals)

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** Quote the `stop_reason` sequence from one trace. Name the file and function that decides continue-vs-stop, and how.
   → In `system1/traces/claim_03_water_damage.jsonl` (run `20261127_180635`), the 6-turn `stop_reason` sequence is: Turn 1 `tool_use` (`lookup_policy`), Turn 2 `tool_use` (5x `record_claim_fact`), Turn 3 `tool_use` (`request_clarification`), Turn 4 `tool_use` (`classify_claim`, `assess_severity`), Turn 5 `tool_use` (`route_to_adjuster`), and Turn 6 `end_turn` (no tool calls). Continue-vs-stop is decided by `run()` in `claims_intake/loop.py`: inside `while True`, it returns `FinalState` strictly when `response.stop_reason == "end_turn"`, executes tools and continues strictly when `response.stop_reason == "tool_use"`, and raises `UnexpectedStopReason` for any other value. No prose inspection or hardcoded turn limit drives termination; `Budget.check()` serves only as a token/wall-clock safety net.

2. **Anti-pattern.** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?
   → `tests/test_antipatterns.py` (`test_no_integer_literal_iteration_cap_in_loop`) statically audits the AST of `claims_intake/loop.py` to forbid hardcoded iteration caps such as `for _ in range(N)` or `while turn < N` (and similarly `test_no_string_membership_against_text_in_loop` forbids matching magic strings in assistant prose). If the loop had used a hardcoded cap like `while turn < 5`, `claim_03_water_damage` in run `20261127_180635`—which needed 6 turns because it dynamically inserted `request_clarification` on Turn 3 before routing on Turn 5 and confirming on Turn 6—would have been truncated before `route_to_adjuster` completed or before the final `end_turn`, turning a valid `property_damage` routing into a premature failure or backstop escalation. Using `Budget` (token + wall-clock bounds) instead of a fixed turn cap lets ambiguous claims take as many turns as dynamic decomposition requires while still bounding runaway cost.

3. **Tool design.** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?
   → `classify_claim` and `route_to_adjuster` in `claims_intake/tools.py` both accept the same `CLAIM_TYPES` enum (`["property_damage", "theft", "liability", "auto"]`), as `claim_type` and `queue` respectively. Their descriptions prevent misrouting by explicitly partitioning lifecycle roles: `classify_claim` commits to a type with `confidence` and `rationale` ("If confidence is below 0.6, prefer `escalate_to_human`"), whereas `route_to_adjuster` is marked `TERMINAL TOOL` and instructed to run only when `confidence >= 0.6` and after `assess_severity` has run (also enforced in `_t_route_to_adjuster`, which checks `session.classification is None` and `session.severity is None`). When validation fails, `_err(category, retryable, message)` returns a structured JSON object (`{"is_error": true, "error_category": "permanent"|"transient", "is_retryable": bool, "message": "..."}`), letting the model distinguish permanent schema/ordering violations (e.g., `"classify_claim must be called before routing"`) from retryable transient faults and self-correct inside the loop instead of blindly retrying or crashing.

4. **Your numbers.** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?
   → In `system1/summary.md` (run `20261127_180635`, model `claude-haiku-4-5-20251001`), `claim_03_water_damage` took **6 turns** (1 clarification, `21,847` input / `1,122` output tokens) at an estimated cost of **$0.0275**, and total spend across all 8 fixtures was **$0.1418** with **5 routed and 3 escalated**. This differs from the Exercise 3 README sample (7 routed, 1 escalated, ~$0.05 total) for two reasons: first, model behavior is non-deterministic and Haiku 4.5 ended its turn early without calling a terminal tool on `claim_01_kitchen_fire` (3 turns, `$0.0125`), `claim_02_stolen_bike` (2 turns, `$0.0080`), and `claim_06_low_confidence_escalation` (3 turns, `$0.0124`), triggering `_escalate_without_terminal` in `claims_intake/run.py` (visible in `system1/escalations.jsonl`); second, higher per-turn input token accumulation (~15k–22k input tokens per routed claim across 4–6 turns with full tool schemas and history) pushed total cost to `$0.1418` rather than `$0.05`.

### System 2 — Context strategy

5. **The reduction.** From `budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?
   → From `system2/budget.json` (run `20261127-180646`, counted via the model-authoritative Anthropic `messages.count_tokens` endpoint): baseline transcript is **38,708 tokens**, assembled context is **16,905 tokens**, achieving a **56.33% reduction** (exceeding the ≥50% target). The **`active`** section dominates at **15,789 tokens** (93.4% of the assembled context). It is kept verbatim because it represents the live, unresolved payment-method update (turns 29–48), where exact error codes (`AVS_MISMATCH`), card last-4 (`7782`), billing address details, and the customer's open questions in Turn 48 cannot be lossily paraphrased without risking subtle factual errors during active troubleshooting.

6. **Summarize vs preserve.** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.
   → In `retail_context/compressor.py`, `compress()` enforces a hard rule based on segment status: every segment with `status == "resolved"` is condensed via `summarize_segment()` (which explicitly raises `ValueError` if called on a non-resolved segment), while the active segment is rendered byte-exact via `"\n\n".join(t.render() for t in seg.turns)` (verified by `test_assembled_context_active_segment_byte_exact` in `system2/pytest.log`, 30/30 passed). In `system2/budget.json`, this collapsed `resolved/refund` from `12,334` input tokens to **407 tokens** (`resolved_refund`) and `resolved/subscription` from `11,475` input tokens to **523 tokens** (`resolved_subscription`), while prepending a **204-token** `# Case Facts` block and preserving the **15,789-token** `active` segment untouched at the bottom boundary.

7. **Facts block.** Compare `eval.jsonl` to `eval_control.jsonl`. Which question regressed, and what does that prove?
   → In `system2/eval.jsonl`, all **6/6** evaluation questions passed (Q1–Q6). In `system2/eval_control.jsonl`—where the 204-token `# Case Facts` block is stripped while keeping the rest of the assembled context—Q1 still passed (`$22.14`), but **Q6 regressed** (`passed: false`): asked for the exact structured status token of the payment-method update issue (expected `in_progress`), the model answered `# Status: Unknown` because that canonical structured token is not stated verbatim in the raw conversation turns. This proves the `# Case Facts` block is not merely redundant decoration; it acts as a pinned, schema-normalized anchor at the top of the context window that preserves exact machine-readable state across long multi-issue conversations.

### System 3 — Claude Code config

8. **Path-scoped rules.** Quote the glob frontmatter from one rule file. Why is it better than a directory-level CLAUDE.md for cross-cutting conventions?
   → In `system3/config_snapshot/.claude/rules/api.md`, the YAML frontmatter is:
   ```yaml
   description: Conventions for Node.js API handlers
   paths:
     - "src/api/**/*"
   ```
   Path-scoped rules under `.claude/rules/` are superior to directory-level `CLAUDE.md` files for cross-cutting conventions (such as co-located tests matching `**/*.test.ts` and `**/*.test.tsx` in `.claude/rules/tests.md`, which span `src/components/`, `src/pages/`, and `src/api/`) because a single glob rule activates automatically wherever a matching file lives without duplicating `CLAUDE.md` files across every subdirectory or polluting sessions that never touch those file types.

9. **Forked skill.** Quote the `context: fork` and `allowed-tools` lines. What does running forked + read-only buy you? What breaks without it?
   → In `system3/config_snapshot/.claude/skills/deploy-check/SKILL.md` (lines 4 and 6–16):
   ```yaml
   context: fork
   allowed-tools:
     - Read
     - Grep
     - Glob
     - Bash(git status:*)
     - Bash(git diff:*)
     - Bash(git log:*)
     - Bash(git rev-parse:*)
     - Bash(git ls-files:*)
     - Bash(gh pr view:*)
     - Bash(gh pr checks:*)
   ```
   Running forked keeps verbose pre-deployment discovery output (`git status`, `git diff`, migration greps, PR check JSON) isolated in a sub-agent so only the compact `verdict: pass | fail` summary enters the main session's context window, while the read-only `allowed-tools` allowlist guarantees the skill cannot edit files, run migrations, or push code. Without `context: fork`, megabytes of file listings and diffs would bloat the main conversation; without the read-only allowlist, a misbehaving or prompt-injected deploy check could mutate the working tree or trigger destructive git commands.

10. **Scope.** From the validator output: project-level vs user-level scope. Give one example of each from this config.
    → `system3/validator.log` returned `OK` (`EXIT_CODE: 0`, alongside `35 passed` in `system3/pytest.log`), validating the scope hierarchy documented in `system3/config_snapshot/CLAUDE.md`. **Project-level scope** lives in git and applies to every teammate automatically—for example, `./CLAUDE.md` with its `@.claude/standards/*.md` imports, `.claude/commands/review.md`, and `.claude/skills/deploy-check/SKILL.md`. **User-level scope** lives under `~/.claude/` (never committed to git) for personal preferences—for example, `~/.claude/CLAUDE.md` or a personal stricter variant `~/.claude/skills/deploy-check-strict/` referenced in `SKILL.md` so individual customizations do not affect teammates.

### System 4 — Orchestration

11. **Push work down.** Defects the SQL query returned vs warm-tier total. Name the indexed query. Why does the model never see the full history?
    → In `system4/shift_run.log`, seeding `data/warm.sqlite` from `fixtures/defects.json` loaded **40 total defects**, and running Shift C with `--since 2026-04-01T00:00:00Z` returned **`shift C: 17 new defects`** via `WarmStore.defects_since(since_ts, limit=50)` in `shift_monitor/warm.py`. That query (`SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT ?`) executes against the SQLite index `idx_defects_ts` on `defects(ts)` (verified by `explain_defects_since`). Pushing time-window filtering and row limiting down to SQL means the model never ingests the full defect history—keeping token cost, latency, and noise bounded even after months or years of shift data accumulate in the warm/cold tiers.

12. **Crash recovery.** The resume-vs-fresh decision and its staleness threshold (`recovery.py`). Why is a fresh start with an injected summary sometimes more reliable than resuming?
    → In `shift_monitor/recovery.py`, `decide(state, now)` returns `"fresh"` if `state.steps` is empty or `state.complete` is true; otherwise it compares `now - state.steps[-1].ts` against `STALE_RESUME_THRESHOLD_MINUTES = 30` (~1/16 of an 8-hour shift), returning `"resume"` if within 30 minutes and `"fresh"` if older (verified across `33 passed` in `system4/pytest.log`). Starting fresh with an injected summary of already-captured manifest findings is more reliable after 30 minutes because the plant floor state, active alerts, and partial conversation assumptions from an old crashed run are likely stale; resuming a half-broken transcript risks compounding outdated hypotheses instead of reasoning cleanly over current state.

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?
    → Our `system4/hot_state.json` is **965 bytes**, well under the hard `HOT_STATE_BYTE_BUDGET = 5_120` (5 KB) enforced by `HotState.write_atomic()` in `shift_monitor/state.py` (which also caps `recent_defect_hashes` at `MAX_RECENT_HASHES = 20` and writes atomically via `tempfile` + `os.fsync` + `os.replace`). Because `hot_state.json` is injected into every shift prompt forever (3 shifts/day × 365 days/year), an unbounded state file would grow monotonically until it crowded out the prompt window, inflated per-shift token cost, or failed on corrupted partial writes; enforcing a strict 5 KB ceiling guarantees constant O(1) prompt overhead over an indefinite operational lifetime.

---

## Part 2 — Synthesis

14. **Three layers.** Point to a file/artifact for each layer and justify.
    → **Model:** `system1/traces/claim_03_water_damage.jsonl` (and `system2/eval.jsonl`), where `claude-haiku-4-5-20251001` performs semantic reasoning—noticing basement-flooding ambiguity on Turn 3 to emit `request_clarification`, or answering Q1–Q6 from assembled context—without any hardcoded domain `if claim_type == ...` rules in Python.
    → **Harness:** `claims_intake/loop.py` + `claims_intake/tools.py` (System 1), `retail_context/compressor.py` (System 2), and `system3/config_snapshot/.claude/skills/deploy-check/SKILL.md` (System 3)—the deterministic code and declarative configuration wrapping each model call to control `stop_reason` iteration, schema validation, structured errors, byte-exact active preservation, and tool allowlists.
    → **Orchestration:** `shift_monitor/warm.py`, `shift_monitor/state.py`, and `shift_monitor/recovery.py` (System 4, evidenced by `system4/shift_run.log` and `system4/hot_state.json`), which sit *above* individual model sessions to manage cross-shift SQLite querying (`17/40` defects), bounded atomic hot state (`965 B`), append-only scratchpads (`system4/shift_scratchpad.jsonl`), and 30-minute crash recovery.

15. **Deterministic vs prompt.** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?
    → In System 1, prompt guidance (`SYSTEM_PROMPT`) instructs the model to call either `route_to_adjuster` or `escalate_to_human` before ending its turn, whereas `_escalate_without_terminal()` in `claims_intake/run.py` deterministically enforces in code that no claim ever exits without a terminal outcome—a distinction proven live in `system1/escalations.jsonl`, where Haiku ignored the prompt and stopped early on 3 of 8 claims (`claim_01`, `claim_02`, `claim_06`) yet the code backstop still produced valid escalations. Similarly, System 4 enforces `HOT_STATE_BYTE_BUDGET = 5_120` and atomic `os.replace()` in `shift_monitor/state.py` while letting the model decide the shift summary wording. Deterministic code is right for invariants, safety boundaries, and data integrity (budgets, allowlists, atomic I/O, terminal guarantees); prompt guidance is right for semantic judgment that requires interpreting messy natural language (deciding whether a claim is ambiguous or summarizing defect patterns).

16. **Context, two faces.** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism — how?
    → Both System 2 and System 4 apply the exact same principle—**keep only high-signal, bounded state in the model's context window and compress or externalize everything else**—but at different timescales. Within a single long conversation (System 2, `system2/budget.json`), `retail_context` shrinks a `38,708`-token transcript by `56.33%` to `16,905` tokens by summarizing resolved issues (`407` + `523` tokens), pinning `204` tokens of structured `# Case Facts` at the top, and keeping the active `15,789`-token segment verbatim at the bottom. Across indefinite independent sessions (System 4, `system4/shift_run.log` & `system4/hot_state.json`), `shift_monitor` cannot hold prior transcripts in RAM at all, so it externalizes history into SQLite (`WarmStore.defects_since` filtering `40` rows down to `17`) and carries forward only a `965`-byte JSON handoff (`< 5,120` bytes) plus an append-only `shift_scratchpad.jsonl` (`323` bytes).

17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?
    → In System 1, `tests/test_run_backstop.py` and `tests/test_antipatterns.py` (`30 passed` in `system1/pytest.log`) guarantee both that `_escalate_without_terminal` safely catches an early `end_turn` and that `loop.py` never uses fragile prose matching or hardcoded turn caps; likewise, in System 4 (`33 passed` in `system4/pytest.log`), tests verify atomic `HotState.write_atomic` budget rejection (`> 5,120` bytes) and the 30-minute `recovery.decide` boundary. A single happy-path run—such as `claim_03_water_damage` routing cleanly in 6 turns or Shift C producing a 965-byte `hot_state.json`—never exercises crash recovery, budget overflow, or premature model termination. Verifying these failure-mode invariants via automated tests before shipping prevents silent data loss, corrupted state files, or stuck queues when rare model or infrastructure failures inevitably occur in production.

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.
    → In **System 1 (`claims_intake`)**, the blast radius of a misbehaving model is misrouted adjuster queues (`system1/queues/*.jsonl`), unnecessary human escalations (`system1/escalations.jsonl`), or runaway API spend—it cannot issue payouts or mutate external policy databases because its 7 tools in `claims_intake/tools.py` are strictly scoped to read-only policy lookup, local session state, and append-only JSONL files. Enforcement points bound every failure mode: `session.terminal_called` prevents double-routing, `_t_route_to_adjuster` rejects routing without prior classification and severity, and `_escalate_without_terminal` catches silent early stops (as observed on `claim_01_kitchen_fire` and `claim_02_stolen_bike`). The kill switch is the `Budget` object in `claims_intake/loop.py` (`--max-input-tokens 500000`, `--max-wall-clock-s 180.0`), which raises `BudgetExceeded` to halt any runaway claim loop immediately without silent truncation.

---

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)
    → Two real issues surfaced during setup and live execution. First, on the initial run (`2026-11-22`), `ANTHROPIC_API_KEY` was not yet exported in the shell or `.env`, which blocked live runs of Systems 1 and 2 and left System 2's `pytest tests/ -v` at `28 passed, 2 skipped` (because the two artifact tests require a real `runs/<run_id>/` directory); adding `ANTHROPIC_API_KEY` to `01-ai_engineering/.env` and sourcing it before running `claims_intake.run --all` and `retail_context.run --all` unblocked both systems and brought System 2 to `30 passed` (`system2/pytest.log`). Second, during the live System 1 run (`20261127_180635`), Haiku 4.5 ended its turn without calling a terminal tool on 3 of 8 claims; inspecting `system1/traces/claim_01_kitchen_fire.jsonl` and `system1/escalations.jsonl` confirmed the loop and `_escalate_without_terminal` backstop worked as designed and still exited `0`.

20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed.
    → Grounded in `system1/summary.md` and `system1/escalations.jsonl`—where `claude-haiku-4-5-20251001` stopped with `end_turn` right after `record_claim_fact` on `claim_01_kitchen_fire` (Turn 3) and `claim_02_stolen_bike` (Turn 2) without ever calling `classify_claim` or a terminal tool—I would add a **single bounded continuation nudge** in `claims_intake/run.py` before invoking `_escalate_without_terminal`. Specifically, if `response.stop_reason == "end_turn"` while `not session.terminal_called` and a one-time retry flag has not been used, the runner would append a deterministic user message instructing the model to either complete `classify_claim` + `assess_severity` + `route_to_adjuster` or explicitly call `escalate_to_human`, and only fall back to `_escalate_without_terminal` if it still fails to call a terminal tool. That preserves the `stop_reason`-driven loop contract while dramatically reducing false-positive escalations on straightforward claims when running cost-efficient models like Haiku.
