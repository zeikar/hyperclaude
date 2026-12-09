---
name: hyper-implement
description: Use when about to execute a multi-task plan from .hyperclaude/plans/. Also when the user invokes /hyperclaude:hyper-implement. Runs each task in a fresh subagent with spec-compliance and code-quality gates between tasks.
---

# hyper-implement

Plan execution gate. Reads a plan, dispatches a fresh subagent per task, runs two reviews (spec compliance, then code quality) before marking each task complete. Uses our own agents (`implementer`, `verifier`) and our own gate skills.

## When to use

- User typed `/hyperclaude:hyper-implement [path]`.
- A multi-task plan exists (typically in `.hyperclaude/plans/`) and you're about to execute it.

Skip when:
- The plan is one step — just do it directly.
- Tasks are tightly coupled and benefit from shared context.
- You're prototyping; reviews are overhead at this stage.

## How to invoke

**Invocation argument:** $ARGUMENTS

### Step 1 — Resolve the plan path

In priority order:

1. If $ARGUMENTS is non-empty, treat it as a path and use it.
2. Else, find the most recent plan via the Bash tool:

   ```bash
   ls -1t .hyperclaude/plans/*.md 2>/dev/null | head -1
   ```

3. If nothing found, tell the user: "No plan file found. Write your plan to `.hyperclaude/plans/<slug>.md` first." Stop.

### Step 1.5 — Reject epic roadmaps

Read the resolved plan's opening lines. If it begins with a YAML frontmatter block containing `tier: epic`, it is an epic roadmap, not an executable task plan: stop before any branch or git work and tell the user, **substituting the resolved roadmap path** into the command: "This is an epic roadmap (`tier: epic`), not an executable task plan. Expand a milestone into a detailed plan first — `/hyperclaude:hyper-plan <this roadmap's path> milestone <K>` (K is one of the `## Milestone N:` entries in this roadmap; passing the path targets THIS epic — omitting it auto-picks the *newest* roadmap instead, which may be a different file) — then run hyper-implement on that detailed plan." Any other plan proceeds, including one carrying only a hook-stamped `plugin-version` frontmatter block.

### Step 2 — Parse and track

Read the plan with the Read tool. Extract every `## Task N: <title>` section with its full text — files-to-create/modify, step-by-step checkboxes, verification commands, commit message.

Track progress in the plan file itself — step 3.5 marks each task's checkboxes `- [x]` as it completes. That file is the only progress record the loop keeps, so it survives context loss.

### Step 2.5 — Clean-tree preflight, then create / switch to the feature branch

**Clean-tree preflight (do this first).** Per-task commits use `git add -A` (step 3.6), so the tree must start clean — otherwise unrelated edits or untracked files (including local secrets) land in the first task's commit. Check:

```bash
git status --porcelain
```

If the output is non-empty (any tracked modification or non-ignored untracked file; `.hyperclaude/` is gitignored, so it never appears), stop and tell the user: "Working tree is not clean. hyper-implement commits per task with `git add -A`; commit, stash, or clean the unrelated changes first, then re-run." Do not branch or start the loop.

Per-task commits land on a feature branch, never the default branch. Derive the slug from the plan filename: strip the `<YYYYMMDD-HHMM>-` timestamp prefix and the `.md` suffix (e.g. `20260517-1946-hyper-implement-code-review-reviser.md` → `hyper-implement-code-review-reviser`). If the filename has no timestamp prefix, use the basename without `.md`.

Find the current branch and act on it:

```bash
git rev-parse --abbrev-ref HEAD
```

- Current branch is `main` or `master` → create or switch to `hyper/<slug>`:

  ```bash
  git switch -c "hyper/<slug>" 2>/dev/null || git switch "hyper/<slug>"
  ```

  (`-c` creates it from the current HEAD; the `||` fallback switches to it if it already exists — a resumed run reuses the same branch.)
- Already on a non-default branch → stay on it; the user pre-selected it, so commit there without nesting a new branch.

Tell the user which branch per-task commits will land on.

### Step 3 — Per-task loop

For each task in order, with a fresh implementer (never reuse one across tasks):

1. **Implementer.** Dispatch via the Agent tool. Prefer `subagent_type: hyperclaude:implementer`, **`run_in_background: false`** (spec review in Step 3.2 gates on this result). Pick `model:` by task complexity rather than leaving the agent's default — mechanical (1–2 files, exact spec): `haiku`; standard (multi-file, integration): `sonnet`; architectural / judgment-heavy: `opus` — and pass the same tier to the Step 3.2 and 3.3 reviewers (as `general-purpose` subagents they would otherwise inherit the lead's model). The verifier (Step 3.4) keeps its frontmatter default. The prompt includes:
   - The full task text (paste it; do not make the subagent re-read the plan file).
   - Project context: where this fits, recent commits.
   - Global constraints from the plan's preamble (zero deps, sandbox invariant, naming traps, etc.).
   - Expected report format: status (DONE, or BLOCKED with the reason — e.g. the plan is wrong), files changed, test counts. (No commit SHA — the lead commits in step 6.)

2. **Spec compliance review.** Once implementer reports DONE, dispatch a fresh **general-purpose** subagent (not the verifier, which runs tests rather than comparing to spec), **`run_in_background: false`** (its verdict gates the fix loop and Step 3.3). Prompt:
   - The full task text.
   - The implementer's report (verbatim).
   - Where the change is: uncommitted in the working tree (`git status`, `git diff HEAD`, plus the untracked files `git status` lists). The task started from a clean tree, so that is exactly this task's work.
   - Instruction: read the actual code; don't trust the report. Look for missing requirements and unrequested extras.
   - Expected outcome: ✅ compliant, or ❌ with specific file:line issues.

   If issues found → re-dispatch the implementer with the fix list, **`run_in_background: false`** (synchronous so re-review sees the fixed tree) → re-review, until ✅ — at most 3 fix rounds. Issues still open after the third → stop the run with the task uncommitted and report them; a re-run needs that work committed, stashed, or discarded first (the clean-tree preflight).

3. **Code quality review.** After spec ✅, dispatch another fresh general-purpose subagent, **`run_in_background: false`** (its approval gates the commit in Step 3.6). Focus on:
   - Clarity (names, decomposition, file responsibility).
   - Test quality (do tests verify behavior, not types?).
   - YAGNI (any unrequested abstractions or features?).
   - Consistency with existing codebase style.
   - Severity-tagged issues: Critical / Important / Minor.

   Point it at the change the same way as Step 3.2. Fix and re-review until the reviewer approves (Minor-only is acceptable; Critical/Important must be fixed), with the same 3-round cap and stop as Step 3.2.

4. **Verifier — when tests or build steps changed.** If the task added or modified test files (`tests/**`, `*.test.*`, `*.spec.*`) or build/CI configuration (`package.json` scripts, smoke script, CI workflow), dispatch `subagent_type: hyperclaude:verifier`, **`run_in_background: false`** (its PASS/FAIL gates the commit). Verifier runs the project's tests, build, and lint and reports PASS / PARTIAL / FAIL with verbatim output. Skip it when the task didn't touch tests or build inputs — the spec/quality reviews already cover code correctness.

5. **Mark the task's step checkboxes as `- [x]` in the plan file.** After both reviews approve, use the Edit tool to convert every `- [ ]` inside the current `## Task N: <title>` block to `- [x]`, leaving other tasks' boxes alone. Do this before the commit so the progress record lands first.

6. **Commit the task (the lead commits — never the implementer).** Only after spec ✅ + quality ✅ (+ verifier PASS when it ran):

   Stage, then check whether anything was staged, then commit only if so:

   ```bash
   git add -A
   git diff --cached --quiet && echo "SKIP: nothing staged" || git commit -m "<task commit message>"
   ```

   - **Message:** the task block's **Commit message** line. If the block has none, synthesize a conventional-commits subject from the task title.
   - **`git add -A` is safe here** because each task starts from the clean tree the preflight guaranteed, so the whole diff is this task's work (implementer + fix-loop edits); `.hyperclaude/` is gitignored, so plan-file checkbox edits and run artifacts never sweep in.
   - **Nothing staged** (`git diff --cached --quiet` exits 0 → no diff, e.g. a pure-verification task) → skip the commit, note "Task N: no file changes — no commit" in the run summary, continue.
   - Record the resulting commit SHA (`git rev-parse HEAD`) for the final summary.

7. **Move on to the next task.**

### Step 4 — Final pass

After all tasks:

- Run the final acceptance — the plan's own, else the project's full test suite — and confirm 0 failures.
- If `/hyperclaude:hyper-code-review` is available, run it for a Codex-side review of the entire diff. Useful catch for cross-task issues.
- **Archive the plan** once every task block was executed (committed or skipped as no-change) and the final acceptance passed. This marks the plan implemented: it does not wait on the optional code-review's findings, and it does not count checkboxes (audit / no-op tasks never get a `- [x]`). It applies when `hyper-implement-loop` runs this skill too. Archive only a direct child of `.hyperclaude/plans/`; a plan passed from anywhere else stays in place. Use a plain `mv` (`.hyperclaude/` is gitignored, so `git mv` fails):

  ```bash
  plan="<resolved plan path>"
  plans_dir=$(cd .hyperclaude/plans 2>/dev/null && pwd)
  plan_parent=$(cd "$(dirname "$plan")" 2>/dev/null && pwd)
  if [ -n "$plans_dir" ] && [ "$plan_parent" = "$plans_dir" ]; then
    mkdir -p .hyperclaude/plans/done && mv "$plan" .hyperclaude/plans/done/
  else
    echo "Plan is not a direct child of .hyperclaude/plans/ — left in place, not archived."
  fi
  ```

  Skip the archive on any early stop before completion (BLOCKED, ambiguity, a fix-loop cap, red acceptance) so a re-run can pick the plan up. Only `plans/` is archived; `research/` and `*-reviews/` stay put (`--resume` depends on prior review artifacts).
- Report the feature branch name, the per-task commit SHAs (and any "no file changes" skips), and the archived plan path.

## Rules

- **Continuous execution.** Don't pause to ask the user between tasks — execute the whole plan. Stop only on BLOCKED, genuine ambiguity, a fix-loop cap, or all tasks done.
- **Local only.** The branch, the per-task commits, and any tag the plan's final task asks for stay local; pushing the branch or a tag is the user's action.
