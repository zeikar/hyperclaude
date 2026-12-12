# Development

Local dev setup, test suite, and release flow for hyperclaude itself. Consumer-side install (just running the plugin) is in the [README](../README.md#quick-start).

## Prerequisites

- **Node 18+** — bridge is stdlib-only; no `npm install` step.
- **`codex-cli >= 0.130.0`** — version-checked at runtime by the bridge.
- **`git`** — for diff-backed gates.
- **Claude Code** — to dogfood the slash commands.

```bash
node --version
codex --version
git --version
```

## Repo layout

See [architecture.md](architecture.md#directory-layout). The shapes that matter for development:

- [skills/](../skills/) — one `SKILL.md` per skill. Edits are picked up by Claude Code on next session start (or `/reload-plugins`).
- [agents/](../agents/) — one `<name>.md` per agent.
- [scripts/codex-bridge.mjs](../scripts/codex-bridge.mjs) plus leaf modules under [scripts/codex/](../scripts/codex/) — the only Codex-spawning code in the plugin. Hooks under [hooks/](../hooks/) are also executable Node scripts but pure orchestration (they never spawn Codex).
- [tests/](../tests/) — `node --test` unit tests.
- [scripts/test/smoke.sh](../scripts/test/smoke.sh) — acceptance smoke checks.

## Running the bridge by hand

The bridge is a regular Node script. You can call it directly to debug a gate without going through Claude Code:

```bash
# Research
echo "add OAuth login to the API" > /tmp/task.txt
node scripts/codex-bridge.mjs research --task-file /tmp/task.txt

# Plan review
node scripts/codex-bridge.mjs plan-review --plan-path .hyperclaude/plans/<file>.md

# Plan review (resume — auto-discover the most recent matching prior review)
node scripts/codex-bridge.mjs plan-review --plan-path .hyperclaude/plans/<file>.md --resume auto

# Plan review (resume — from an explicit prior review)
node scripts/codex-bridge.mjs plan-review --plan-path .hyperclaude/plans/<file>.md --resume .hyperclaude/plan-reviews/<prev>.md

# Docs review (resume after fixing the file)
node scripts/codex-bridge.mjs docs-review --docs-path docs/architecture.md --resume auto

# Code review (default: vs main)
node scripts/codex-bridge.mjs code-review --base main

# Code review with a custom heading title (recorded in frontmatter and used as the "# Code review: …" heading)
node scripts/codex-bridge.mjs code-review --base main --title "v0.4 prep — auth refactor"

# Code review (resume — auto-discover the most recent matching prior review with same target identity)
node scripts/codex-bridge.mjs code-review --base main --resume auto

# Code review (resume — from an explicit prior review)
node scripts/codex-bridge.mjs code-review --base main --resume .hyperclaude/code-reviews/<prev>.md

# Docs review
node scripts/codex-bridge.mjs docs-review --docs-path README.md

# Dry-run any mode (validates argv and loads the mode's prompt template; skips the codex spawn).
node scripts/codex-bridge.mjs research --task "test" --dry-run
```

Output goes to mode-specific subdirectories of `.hyperclaude/` by default — `.hyperclaude/research/`, `.hyperclaude/plan-reviews/`, `.hyperclaude/code-reviews/`, `.hyperclaude/docs-reviews/`. Override with `--out`. `--resume` is supported for `plan-review`, `docs-review`, and `code-review`; not `research`. See [architecture.md](architecture.md#cli-surface) for the full flag reference.

## Tests

```bash
node --test tests/*.mjs            # unit tests for the bridge and setup-doctor (shared fixtures live in tests/helpers/, outside the glob)
bash scripts/test/smoke.sh         # smoke runs core checks (required files, dry-runs, hook invocations, the SessionStart hook byte-for-byte check against the single router template session-start-reminder.md, a `(Claude seat)` snapshot-suffix check, manifest wiring across all hook entries, setup-doctor probe, + 8 Codex probes when codex is on PATH + optional `claude plugin validate` when claude is on PATH)
```

Both must pass cleanly before shipping a release. Zero npm dependencies; nothing to install.

The bridge unit tests are split by topic — `codex-args` (argv parsing / invocation planning, including the `--background` flag: acceptance, rejection of invalid combinations, mutual-exclusion with `--resume`, fresh-spawn `### Change context` injection, and fence-collision guard; and the `--review-brief` flag: acceptance on plan-review / code-review, allowed WITH `--resume`, and rejection elsewhere), `codex-frontmatter` (slug derivation, frontmatter render + parse, `review-brief` persistence), `codex-templates` (template-version frontmatter, resumed prompts, render blocks incl. the `{{REVIEW_BRIEF}}` block + flag-overrides-carried precedence exercised across the spawn tests), `codex-provenance` (plugin-version stamping), `codex-git` (git helpers), `codex-resume` (resume validation + template-version gates, plus the `--resume auto` effective-model stop and the Claude-seat chain break), `codex-usage` (the rate-limits reply parser, window normalization, pace/seat decisions, the envelope, and the `usage` CLI against a mock app-server incl. its timeout), `codex-effective-model` (`getCodexEffectiveModel()` end to end against a mock `codex` on PATH), plus the integration pair `codex-spawn-fresh` / `codex-spawn-resume` (mock-codex spawn shapes incl. the recorded `codex-model-effective`; shared mocks in `tests/helpers/fixtures.mjs`) and `codex-bridge-jsonl` (JSONL parsing, plus the pure `codex doctor` / `codex debug models` parsers); `tests/setup-doctor.test.mjs` covers the prerequisite probe (Node, codex, git, and the reported Claude Code version-floor check). The smoke script:

- Runs the unit test suite (`node --test tests/*.mjs`).
- Verifies that required plugin files exist (manifests, marketplace listing, every `SKILL.md` and agent file, the bridge and `scripts/codex/usage.mjs`, `references/reviewer-seat.md`, the templates including the fresh `code-review.md` and all three resumed variants `plan-review-resumed.md` / `docs-review-resumed.md` / `code-review-resumed.md`, the SessionStart router template `session-start-reminder.md`, and the SessionStart hook).
- Dry-runs the bridge for `research`, `code-review`, and `docs-review` and asserts each emits a JSON success line. (`plan-review` is not dry-run by the smoke script.)
- Runs the `setup-doctor` probe directly and asserts it emits a parseable JSON line with a `checks[]` array.
- When `codex` is on PATH, runs eight Codex surface probes. Three check spawn argv by exit status: `codex exec resume --help`, `codex exec resume --help -c sandbox_mode=read-only` (verifies the `-c sandbox_mode=read-only` config key is accepted on the resume path), and `codex --search exec --help` (verifies the global `--search` flag is accepted before the subcommand — required since every bridge spawn now includes `--search`; this probe also covers the fresh code-review surface, which is `codex --search exec --sandbox read-only -` like the other fresh modes). Three cover effective-model resolution: `codex doctor --json`'s `checks["config.load"].details.model` shape, the `codex debug models` catalog shape (`slug` / `priority` / `visibility`, at least one `list` entry), and `getCodexEffectiveModel()` itself returning a non-empty, non-placeholder string. These three judge codex's stdout CONTENT, not codex's exit status — `getCodexEffectiveModel()` deliberately ignores doctor's exit code, so gating on it here would false-negative on an offline or expired-auth machine. The last two cover `usage`: `codex app-server --help` (its transport) and `node scripts/codex-bridge.mjs usage` itself, checked for envelope shape only (one JSON line, `ok:true`, `seat` codex|claude, a string `summary`, which it echoes) — an offline or unauthenticated machine still passes, because the probe degrades to seat `codex`. Each probe failure prints an upgrade hint or names the recording that would silently stop.
- When `claude` is on PATH, runs `claude plugin validate .` to catch manifest drift.

After the automated checks it prints a **post-release dogfooding checklist** for running each slash command end-to-end inside Claude Code — those steps are not automated, and per the repo's [acceptance policy](#dogfooding-gotchas-and-working-rules) they are flows to exercise after tagging, not a pre-tag gate. `/hyperclaude:hyper-setup` is the last step in the printed checklist (step 11).

Smoke also carries static content assertions over the three `*-loop` skills. Spawn transport: each loop spawns its agent by `subagent_type` with NO `name:` field — paired PRESENT/ABSENT checks, so losing the spawn or reintroducing `name:` both fail — and `references/loop-protocol.md` must name the task-notification `<result>` reply transport. Binding holes: the shared protocol stays free of any loop-specific reply token, while each loop's own `SKILL.md` + `references/failure-protocol.md` pair MUST carry it (`WROTE:` for plan-loop, `files-changed:` for implement-loop and docs-loop), and every loop SKILL must reference the shared protocol and `references/reviewer-seat.md` at Step 0. Deletion locks: no loop file may reintroduce the teammate-era machinery tokens (the experimental env gate, `[DEGRADE]`, `shutdown_request`, the request-id counters and reply prefix, `teammate_name`) or a `§` cross-reference into the deleted protocol sections. Plus plan-loop wording locks: the `10 total reviews` cap phrasing is present and the legacy Minor-gating fragments are absent.

## Local plugin install (for dogfooding)

Symlink the repo into Claude Code's plugin cache so edits are picked up live. Use the version from [.claude-plugin/plugin.json](../.claude-plugin/plugin.json) as the leaf directory name:

Note: Claude Code `>= 2.1.232` is the known-good floor for the background-agent transport used by `hyper-plan-loop` (the autonomous plan-revise loop skill), `hyper-implement-loop` (the autonomous implement-hardening loop skill), `hyper-docs-loop` (the autonomous docs-hardening loop skill), and `hyper-auto` (which chains the plan + implement inner loops) — so it only matters when dogfooding those four. `/hyperclaude:hyper-setup` reports it; nothing gates on it, and all other skills work regardless.

```bash
version=$(node -e 'console.log(require("./.claude-plugin/plugin.json").version)')
ln -s "$(pwd)" ~/.claude/plugins/cache/hyperclaude/hyperclaude/"$version"
```

After symlinking, restart Claude Code or run `/reload-plugins`. To switch back to a clean GitHub install:

```bash
rm ~/.claude/plugins/cache/hyperclaude/hyperclaude/"$version"
```

Then in Claude Code:

```
/plugin marketplace add zeikar/hyperclaude
/plugin install hyperclaude
```

## Dogfooding gotchas and working rules

- `${CLAUDE_PLUGIN_ROOT}` resolves to the *installed cache*, not the working tree, and the cache holds the last released version unless the symlink above is current. A skill run during an unreleased bridge change therefore calls the old bridge and fails (`unknown flag for mode ...` for a new flag, `unknown mode: X` for a new mode). Dogfood such changes with the repo-local `node scripts/codex-bridge.mjs ...` from the repo root.
- No installed user base (see the pre-adoption policy in CLAUDE.md): behavioral acceptance is release, then dogfood. Plans need no isolated-repo E2E or tabletop acceptance procedure (at most one cheap deterministic check); say so in the task preamble so Codex reviews against it. Destructive-risk changes are the exception. Don't add validation, error paths or guard assertions to protect installs that don't exist (smoke's content asserts are a different thing); if review findings keep growing a small change, question the design.
- To check whether a skill's dispatch policy holds, mine real transcripts; source and gotchas are in [measurements.md](measurements.md#method-shared). Subagent turns are in each session's `subagents/agent-*.jsonl`; the `Agent` tool_use `input.subagent_type` / `input.model` is in the main session file, and a plugin agent with no `input.model` runs on its own frontmatter `model:`, not the lead's. A missing `verifier` dispatch does not mean verification was skipped (the lead often runs tests inline).

## Editing skills and agents

Skill files are markdown with YAML frontmatter. The `name` and `description` fields drive Claude's auto-trigger logic — keep `description` specific (it's how Claude decides whether to invoke the skill on its own). Body is plain markdown.

Agent files are the same shape, with an additional `tools:` line listing the allowed tool names. Agents inherit no tools by default — list every tool the agent should have. See [agents/planner.md](../agents/planner.md) for the canonical example.

- Skill and agent prose: sharpen the positive intent rather than adding "Do NOT ..." bans; add a ban only when a reframing can't disambiguate.

When you change a skill / agent that ships an output contract (e.g. frontmatter keys), update the corresponding section in [architecture.md](architecture.md#output-contract) so docs don't drift.

## Editing the bridge

CLI entry: [scripts/codex-bridge.mjs](../scripts/codex-bridge.mjs). Leaf modules: [scripts/codex/](../scripts/codex/) (`args`, `paths`, `resume`, `templates`, `frontmatter`, `slug`, `git`, `codex`, `failure`, `usage`). The entry re-exports its building blocks (`slugify`, `parseArgs`, `buildInvocation`, `renderFrontmatter`, `runCodexResume`, `parseCodexJsonl`, `parseFrontmatter`, `loadResumeContext`, `discoverResumeArtifact`, `fmString`, `renderFailureBody`, `renderFileListBlock`, `renderDiffBaseBlock`, etc.) from the leaf modules so the unit tests can exercise them in isolation. `runCodexExec` is the internal spawn helper used by every mode; it's exercised through the public surfaces and not exported. (`runCodex` and `runCodexReview` were removed in v0.4 in favor of `runCodexExec`.)

Conventions:

- Stdlib only. No `npm install`. If a feature needs a dep, redesign or shell out.
- Every codex invocation that starts a model turn goes through `runCodexExec` or `runCodexResume`. Don't add new spawn paths without re-checking the sandbox argument. The non-model probes — `codex --version`, `codex doctor --json`, `codex debug models`, and the `usage` subcommand's app-server RPC (`readCodexRateLimits`) — are the exception: they run no turn; the app-server one is pinned via `-c` ([architecture.md](architecture.md#sandbox-policy)).
- New flags must be added to `ALLOWED_FLAGS_PER_MODE` and validated in `parseArgs`. The argv parser rejects unknown flags per mode — covered by tests. `usage` takes no flags (not even `--dry-run`).
- When a codex call fails, the bridge still writes a markdown file with the failure captured under `## stderr` so the caller can read what went wrong without re-running.
- `--model <name>` and `--effort <low|medium|high|xhigh|max|ultra>` are available on all four modes. Both have no bridge default (null = inherit `~/.codex/config.toml`). The six `--effort` values are the levels the `codex debug models` catalog offers across models; a given model may support fewer (Codex rejects those), while `none` (plan-mode only in the Codex CLI) and `minimal` (in no catalog entry) are rejected by the bridge. Selection tokens are inserted into argv after the subcommand and before `--sandbox`/`-c sandbox_mode=read-only`, preserving the sandbox invariant. The two flags record new frontmatter keys (`codex-model-requested`, `codex-effort-requested`) only when passed; they are omitted from the artifact when not used. Separately, every non-dry-run spawn resolves the model it actually runs under and records it as `codex-model-effective` — which costs a `codex doctor --json` probe (plus, on a `<…>` placeholder, a `codex debug models`) on the flagless path; passing `--model` short-circuits both probes.

## Templates

Codex prompts live in [templates/codex/](../templates/codex/) — `research.md`, `plan-review.md`, `plan-review-resumed.md`, `docs-review.md`, `docs-review-resumed.md`, `code-review.md`, `code-review-resumed.md`. Variables are `{{UPPERCASE_KEY}}` (e.g. `{{TASK}}`, `{{PLAN}}`, `{{DOCS}}`, `{{DIFF}}`, `{{TARGET_INSTRUCTION}}`). Unknown placeholders are left literal.

- `plan-review-resumed.md` — continuation prompt used when `--resume` is passed to `plan-review`; substitutes `{{PLAN_PATH}}` and `{{REVIEW_BRIEF}}`.
- `docs-review-resumed.md` — continuation prompt used when `--resume` is passed to `docs-review`; substitutes `{{DOCS_TARGET}}`, `{{FILE_LIST_BLOCK}}` (rendered via `renderFileListBlock`), and `{{DIFF_BASE_BLOCK}}` (rendered via `renderDiffBaseBlock`).
- `code-review.md` — fresh `code-review` prompt. Substitutes `{{TARGET_INSTRUCTION}}` (the per-target git-command block), `{{REVIEW_BACKGROUND}}` (optional caller-supplied context injected under a `### Change context` heading when `--background` is passed; empty string otherwise), and `{{REVIEW_BRIEF}}` (optional caller-composed brief of the user's requirements / approved decisions injected under a `### Review brief` DATA heading when `--review-brief` is passed; empty otherwise — the same slot appears on `plan-review.md` and both `*-resumed.md` review prompts). Codex runs those git commands itself under the read-only sandbox to collect the diff — there is no native diff capture; the bridge spawns `codex --search exec --sandbox read-only -` with this rendered prompt, exactly like the other fresh modes.
- `code-review-resumed.md` — continuation prompt used when `--resume` is passed to `code-review`; substitutes `{{TARGET_INSTRUCTION}}` (the exact git command to re-fetch the diff, since `codex exec resume` does not re-trigger diff capture) and `{{REVIEW_BRIEF}}`.

Adding bridge flags (`--model`, `--effort`) that do NOT change a template's prompt body does NOT require a `template-version` bump — the template text is unchanged and resume comparisons remain valid.

When changing a fresh template's prompt body, bump its `template-version` in the SAME file's leading YAML frontmatter — that's the single source of truth. The bridge reads it via `readTemplateWithVersion()` (see [scripts/codex/templates.mjs](../scripts/codex/templates.mjs)) and propagates it into the artifact frontmatter; the renderers no longer hardcode the version. The `*-resumed.md` continuation prompts stay frontmatter-less by design — they inherit the fresh template's version when the artifact is written.

The version is recorded in research / plan-review / docs-review / code-review output frontmatter so consumers can detect prompt drift. Plan-review emits `template-version: 4` (v2 anti-over-engineering rubric reframe in v0.16.0; v3 added the `{{REVIEW_BRIEF}}` slot for the `--review-brief` channel; v4 scaled each fix to the risk); code-review emits `template-version: 6` (v2 added the over-engineering lens; v3 added the `{{REVIEW_BACKGROUND}}` slot for the `--background` channel; v4 added the `{{REVIEW_BRIEF}}` slot; v5 extended the lens to prose accretion; v6 scaled each Fix to the risk); docs-review is at `4` (v2 added the redundancy scope; v3 extended it to appended-beside claims; v4 dropped a misattribution of prose work to the documenter); research is at `1`. Every resumable mode's `--resume` (`plan-review` / `docs-review` / `code-review`; research has no resume path) enforces a version match: a prior artifact whose `template-version` doesn't match the current fresh template's frontmatter is not resumable (e.g. a legacy code-review artifact from the old native `codex exec review` path, or an artifact from before a prompt change). With `--resume auto` the bridge silently falls back to a fresh run (stderr note); with an explicit `--resume <old-path>` it exits non-zero with `resume rejected`. The resumed variants (`*-resumed.md`) are themselves unversioned — bump them freely; the gate keys on the prior artifact's `template-version`, not the resumed template's.

## Release flow

1. **Self-check.** Run `node --test tests/*.mjs` and `bash scripts/test/smoke.sh` until green.
2. **Code review.** `/hyperclaude:hyper-code-review vs <last release tag>` to catch regressions on the diff since the last tag.
3. **Docs sync + review.** `/hyperclaude:hyper-docs-sync uncommitted` then `/hyperclaude:hyper-docs-review` for any docs that changed shape.
4. **Bump version.** Update `version` in [.claude-plugin/plugin.json](../.claude-plugin/plugin.json). **Pre-adoption policy:** a breaking change OR a new feature rides a MINOR bump, not a major (`1.0.0` is a maturity marker, not a strict-semver contract — see [CLAUDE.md](../CLAUDE.md) Release flow). When the bump changes the `vMAJOR.MINOR` shown in the status banner, also update it in [site/index.html](../site/index.html) (search for `the design has converged`; the README header carries no version line). Commit.
5. **Tag.** `git tag -a vX.Y.Z -m "vX.Y.Z: <one-line summary>"`.
6. **Push.** `git push origin main vX.Y.Z`.
7. **Verify GitHub install.** From a fresh checkout: `/plugin marketplace add zeikar/hyperclaude` → `/plugin install hyperclaude` → run a gate.

All seven steps run when the user asks to release — steps 1–3 are validation prerequisites, not optional; never tag/push (4–7) without them. The autonomous `hyper-implement` executor is the exception — during plan execution it never pushes or tag-then-pushes on its own.

## Self-test from a clean state

The smoke script's "manual checklist" walks through running each slash command end-to-end inside Claude Code. Use it after a clean GitHub install to verify the plugin actually works the way the docs describe:

```bash
bash scripts/test/smoke.sh
```

Then follow the printed checklist (research → plan → plan-review → code-review → docs-sync → docs-review → plan-loop → implement-loop → docs-loop → hyper-auto → hyper-setup). Stop and fix at the first failure.
