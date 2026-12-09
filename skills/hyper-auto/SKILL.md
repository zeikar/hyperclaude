---
name: hyper-auto
description: Use when plan-harden → implement-harden should chain in one gesture — hyper-plan-loop produces a clean plan, then hyper-implement-loop executes and hardens it. Also when the user invokes /hyperclaude:hyper-auto. For manual control between phases use /hyperclaude:hyper-plan-loop, inspect the plan, then /hyperclaude:hyper-implement-loop.
---

# hyper-auto — chain hyper-plan-loop into hyper-implement-loop

Single-gesture pipeline: `hyper-plan-loop` converges → `hyper-implement-loop` runs on the produced plan. Stops cleanly at any terminal state in between. No cron, no merge, no push, no autonomous follow-up rounds — just the two loops, chained.

## When to use

- User has a task description and wants the full plan-harden → implement-harden chain in one go.

## When to skip

- A plan already exists → use `/hyperclaude:hyper-implement-loop` directly.
- User wants to inspect / hand-edit the plan before implementing → use `/hyperclaude:hyper-plan-loop`, then decide.

## Procedure

### Step 1 — Run hyper-plan-loop

Invoke `/hyperclaude:hyper-plan-loop <task>` with the user's task description verbatim, minus any seat override. Let it run to terminal state.

Each inner loop seats its own reviewer per `${CLAUDE_PLUGIN_ROOT}/references/reviewer-seat.md`; a "review with Claude" / "use Codex" given to `hyper-auto` decides both loops' seats.

### Step 2 — Branch on plan-loop's terminal state

- **Clean exit** (no blocking findings — plan-loop converged) → capture the plan path from the loop's report, proceed to Step 3.
- **Cap reached** (plan-loop's "revise loop" report — blocking findings still open after the seat's review budget) → STOP. Surface plan-loop's terminal report verbatim. Do NOT proceed.
- **Any other terminal failure** (bridge failure, planner-write/format failure, reply-contract failure, unparseable review, etc.) → STOP, surface the underlying report verbatim.

Implementing on a plan with unresolved blocking findings wastes the implement-loop budget on a known-broken input — this is the safety boundary.

### Step 3 — Run hyper-implement-loop

Invoke `/hyperclaude:hyper-implement-loop <plan-path-from-Step-1>` with the canonical plan path captured from plan-loop's report. Let it run to terminal state.

### Step 4 — Compose the report

Relay both phases' final-report terminal facts so the user can audit the full chain. Do not paraphrase or invent fields — with one exception: drop `hyper-plan-loop`'s "Next step: /hyperclaude:hyper-implement <plan path>" recommendation. Step 3 already ran the implement phase, so relaying it would tell the user to re-implement an implemented plan.

**Plan-loop bullets to relay** (Step 8 of `hyper-plan-loop`, minus the suppressed Next-step):
- The plan path.
- Slug-source (research-reused vs freshly-derived).
- The `Reviewer seat:` line and review iterations consumed.
- The final review verdict.
- Residual non-blocking findings (informational, never gating).
- Claude seat: the dropped findings (a dropped Blocker leads the composed report) and the not-resumable note.

**Implement-loop bullets to relay** (Step 7 of `hyper-implement-loop`, verbatim; if the implement-loop STOPs before Step 7, relay its terminal report verbatim instead):
- All `reviewArtifacts[]` paths.
- The `Reviewer seat:` line and review iterations consumed.
- The final review verdict.
- Residual non-blocking findings, with the `/simplify` recommendation when the implement-loop made one.
- Claude seat: the dropped findings (a dropped Blocker leads the composed report) and the not-resumable note.
- Any `resume-failed` / `fallback` rounds noted.
- Branch / working-tree state + the implement-loop's own Next-step (this is the actionable user guidance for the composed flow's exit).

## Anti-patterns

- Proceeding to implement-loop when plan-loop hit cap-reached ("revise loop" report). The plan still has unresolved blocking findings — the implement-loop is not the place to compensate.
- Calling this skill when a plan already exists. Use `hyper-implement-loop` directly; running plan-loop on a plan-shaped task description duplicates work.
- Hiding the intermediate plan-loop failure under a generic "auto failed" message — always surface the underlying terminal state so the user can diagnose.
- Modifying the plan between Step 1 and Step 3. The implement-loop receives the canonical plan-loop output as-is; out-of-band edits break the audit trail.
