# Measurements

Numbers that back a decision but are too bulky for [decisions.md](decisions.md), and too costly to re-derive from scratch. Each entry states what was measured, how, and what it settled. **Not a changelog** — a measurement lands here only when a later reader would otherwise have to re-run it.

## Method (shared)

The data source is the local transcript corpus: `~/.claude/projects/**/subagents/*.jsonl` plus each session's own `<session-id>.jsonl`. Per assistant entry, `message.usage` carries `cache_creation_input_tokens`, `cache_read_input_tokens`, `cache_creation.ephemeral_{5m,1h}_input_tokens`, and `output_tokens`; `message.diagnostics.cache_miss_reason` carries `{type, cache_missed_input_tokens}`. Spawn metadata is the sibling `*.meta.json` (`agentType`, `customAgentType`, `taskKind`).

Two gotchas that will corrupt any re-run:

- **Dedupe by `message.id`.** One API request is logged once per content block, so a naive line count multiplies usage by 2–3x.
- **Cost weights, in base-input-equivalents:** 5-minute cache write **1.25x**, 1-hour cache write **2x**, cache read **0.1x** (and a read refreshes the TTL), output **5x** on Opus. Per [prompt-caching pricing](https://platform.claude.com/docs/en/build-with-claude/prompt-caching).

## 2026-08-17 — `name:` at spawn drops the plugin agent definition

**Question.** Why did `hyper-plan-loop` burn the 5-hour limit far faster than a linear session?

**Cross-tab over 434 subagent transcripts.** Agent definition resolved → `skill_listing` 0 in **165/165**. Teammate with the definition lost → `skill_listing > 0` in **62/62**, and the count equalled the round count exactly. Zero overlap.

**Single-session A/B**, same agent, same prompt, Claude Code 2.1.233: `hyperclaude:planner` + `name:"probe-plugin"` → `skill_listing` 1 (47 skills), `deferred_tools` 56. Same spawn without `name:` → **both 0**, and a second round via `SendMessage` to the returned `agentId` showed an empty `cache_miss_reason`.

**Cost shape.** Each round re-attached the listing, invalidating the message-level cache while `cache_read` stayed pinned at the system+tools floor (13,818 tokens). Observed re-write ladders: 131k→228k over 8 rounds, 161k→512k over 9. Per-request weight: teammate 56k vs one-shot subagent 13k (**4.1x**).

**Ruled out by direct test:** the model (one-shot fable had the best cache ratio in the corpus), `tools:` array-vs-comma frontmatter syntax, and Claude Code version (2.1.226 shows both outcomes).

**Settled:** upstream bug, not a design flaw in agent teams — see [decisions.md](decisions.md) and anthropics/claude-code #78234 / #81746. Fixed in v1.12.0.

## 2026-08-17 — `ENABLE_PROMPT_CACHING_1H` is net negative here

**Question.** Subagents cache at a 5-minute TTL while the main thread gets an hour. Should we override it?

**Mechanism.** Claude Code selects the TTL from a `querySource` allowlist — default `["repl_main_thread*", "sdk", "auto_mode", "memdir_relevance"]`, which no subagent source matches. `ENABLE_PROMPT_CACHING_1H` overrides it for every source; `FORCE_PROMPT_CACHING_5M` forces the other way; and `isUsingOverage` forces 5m regardless, which is why cache behaviour degrades further past a usage limit.

**Simulation over 480 subagent transcripts.** Expiry-driven re-writes were re-scored as reads, every other write re-scored at the 1h rate:

| bucket | files | A: today (5m) | B: 1h | B/A |
|---|---|---|---|---|
| named, span ≤5min | 14 | 1.30M | 1.81M | 1.39 |
| named, span >5min | 55 | 104.33M | 126.21M | 1.21 |
| one-shot, span ≤5min | 244 | 35.76M | 44.82M | 1.25 |
| one-shot, span >5min | 167 | 96.51M | 108.85M | 1.13 |
| **total** | **480** | **237.90M** | **281.69M** | **1.184** |

**Break-even.** Saving 1.15x per token moved write→read against paying 0.75x extra on every remaining write, expiry-driven tokens must be **39%** of all write tokens. Strict classification puts them at 12.7%, the loosest at 16.8%, and counting *every* write after a 5–60min gap at 18.8% — so the verdict does not turn on the classification.

**Settled:** do not set it. Every bucket loses, including the multi-round loop agents the override was meant to help.

## 2026-08-17 — a cache keepalive is not worth building

**Question.** If the TTL cannot be changed, can a periodic refresh keep the agent's cache warm across a Codex review?

**Mechanism is available.** The timer objection was wrong: a backgrounded `sleep N; echo PING` returns its output to the lead as a task notification, giving an alarm with no scheduler in skill prose. Verified directly.

**Value, over 105 observed expiry boundaries.** A read refreshes the TTL at 0.1x, so bridging a gap costs one refresh per ~4 minutes of it. Gap distribution: 66 at 5–10min, 20 at 10–30min, 3 at 30–60min, **16 over 60min**.

| refresh cap | boundaries bridged | budget spent but still expired | net |
|---|---|---|---|
| 1 | 43 | 62 | +2.7% |
| 2 | 77 | 28 | +4.8% |
| **3** | 84 | 21 | **+5.2%** |
| 5 | 86 | 19 | +5.1% |
| unbounded | 105 | 0 | **−18.2%** |

Unbounded is catastrophic because bridging a >60min gap needs 15+ refreshes, each reading the full live context.

**Settled:** the optimum is ~5% of subagent weight — roughly **1% of session weight**, since subagents were 22% of the measured session — and 21 of 105 boundaries still spend the budget and expire, because gap length is unknowable when the refresh is scheduled. Not built.

## 2026-08-18 — post-release dogfood confirms the transport

**Question.** Does the v1.12.0 transport behave as designed on a real run?

**Subject.** `project-wander`, a `hyper-plan-loop` run: 26 requests, 25 minutes, 4 Codex review rounds converging `Send back for fixes` → `Ship after fixes`.

**Definition resolved.** Spawn metadata carried `agentType: "hyperclaude:planner"` — the namespaced type, no `name:`. **`skill_listing` 0, `deferred_tools_delta` 0** across the whole run.

**Round boundaries behave differently in kind, not degree.** Under the old teammate transport `cache_read` sat at the 13,818-token system+tools floor at every boundary and the whole conversation was re-written. Here, sub-5-minute boundaries kept `cache_read` at **89k–132k** and re-wrote only an 8–24k delta — the conversation prefix survives. One boundary of the eight exceeded the TTL (354s): `cache_read` collapsed to 5,192 and 80k was re-written, exactly the accepted 5-minute-TTL exposure.

**Caveat.** Whole-run `write:read` was 1:7.6, the top of the old teammate range rather than clearly outside it — a 25-minute single run is dominated by its initial write. The per-boundary `cache_read` figures are the signal, not the run-level ratio.

## 2026-09-02 — four bridge timeouts, four healthy runs killed

**Source differs from the shared Method above.** Not the Claude transcript corpus but codex's own rollout logs: `~/.codex/sessions/<YYYY/MM/DD>/rollout-*-<codex-thread-id>.jsonl`, located via the `codex-thread-id` in the failed artifact's frontmatter. Event timestamps are what establish stall length and time-of-death.

Four artifacts in a consumer repo carried `# (codex failed)` + `timed-out=true`:

| artifact | rollout evidence | what the 600s kill interrupted |
|---|---|---|
| `docs-reviews/…-architecture.md` (04:58) | 113 events; 424s stall from 05:01:13 → **recovered** → 05:08:44 reasoning → 05:09:02 `agent_message` | the finished review body mid-print, truncated at `### Verdict` |
| `docs-reviews/…-architecture.md` (05:17) | 33 events; 604s stall from 05:18:10 → response at 05:28:14 with `last_token_usage` | 37s before the response landed |
| `research/…-cancel-workflow.md` | 203 events; longest normal gap 73s; 4 `spawn_agent`, nesting depth 10; 3.88M tokens | report writing, just after sub-agent results were collected |
| `research/…-child-python-workflow.md` | 290 events; **zero gaps over 60s**; 4 `spawn_agent`; 6.50M tokens | same |

**4/4 killed work that would have completed. Zero genuinely wedged.**

Three gotchas that will corrupt a re-run:

- **Artifact mtime is not run duration.** `child.kill()` hit only the npm Node wrapper; a surviving descendant held the stdout pipe, so `close` — and the artifact write — lagged the deadline by up to six minutes, with an exit signature of `status=0, signal=null`. Measure from the rollout's first and last event instead.
- **`codex_core::tools::router: error=timeout_ms must be at least 10000` in stderr is not the cause.** It is the router rejecting a `wait_agent{"timeout_ms":1000}` argument below its floor; the model corrects to a valid value within ~3s and continues. Sub-agents share the parent's stderr, so such a line can appear with no matching event in the parent rollout.
- **Judging an idle threshold by normal event spacing is the trap.** The largest healthy gap was 73s, which suggests idle-240s is safe; the two real stalls were 424s and 604s and both self-recovered, so that threshold kills exactly the runs a reaper is supposed to spare.

## 2026-09-04 — the planner's 1h bucket holds, and the loop was never the cost

**Sources differ from the shared Method above.** Three, one per cost centre: the lead session's own `<session-id>.jsonl`; the planner's `claude -p` transcript, which lands in the *same* `~/.claude/projects/<cwd>/` directory under its bridge-minted session id; and the Codex artifacts' own `codex-*-tokens` frontmatter. The middle one is the useful discovery — **the planner needs no added usage recording**, because a headless `claude -p` run writes a normal transcript with full `message.usage`, so `parseClaudeJson()` discarding the envelope's `usage` costs nothing.

**Subject.** A consumer repo, one `hyper-plan-loop` run: 7 Codex review rounds, planner span 53m50s, 42 deduped planner calls, 381 deduped lead calls.

**All six round boundaries hit the cache.** `cache_read` on the first call after each resume, against the prior round's ending cumulative prefix:

| gap | 8m57s | 5m57s | 4m24s | 4m34s | 3m06s | 2m39s |
|---|---|---|---|---|---|---|
| `cache_read` at resume | 203,074 | 251,335 | 280,252 | 313,590 | 325,705 | 346,560 |
| prior cumulative | 203,106 | 251,367 | 280,284 | 313,622 | 325,737 | 346,592 |

Every one is within 32 tokens of a total hit. All 355,402 written tokens landed in `ephemeral_1h`; `ephemeral_5m` was 0 on all 42 calls.

**What the bucket is actually worth — smaller than it looks on a fast loop.** Only **2 of the 6** gaps exceed five minutes, so the 5-minute counterfactual re-creates 454,409 tokens at 1.25x (568,011) where the 1h run read them at 0.1x (45,441), while paying a 266,551 premium writing everything at 2x instead of 1.25x. Net **−256,019 base-input units, ~10% of planner spend**. Had all six boundaries exceeded five minutes — the profile of the 469s and 1393s boundaries in the 2026-08-17 entry — the same run saves **1,712,042, ~68%**. The worst case, a loop whose every boundary lands inside five minutes, is the 2x write premium alone: 266,551, under 2% of the run's Claude-side total.

**Three suspected cost drivers, all exonerated.** *Plan re-reads:* the lead never read the plan file in full — 6 partial touches, 2,956 chars — and took each round's findings from the backgrounded bridge's captured stdout, 19,074 chars for all 7 rounds. **~6,300 tokens for the entire loop.** *Plan size:* 44,691 bytes, mid-pack; the immediately preceding series converged in 4 rounds on a **larger** 49,177-byte plan while spending *more* uncached per round (342k vs 225k). *Round count:* findings went 9→5→4→3→2→1→0, monotonic, no oscillation; rounds 5–7 together were 3.6% of the series' uncached spend and round 6 still caught a real race.

**Where it did go.** In base-input-equivalents the lead session is 12.84M against the planner's 2.52M, and 81% of the lead is `cache_read` — 381 turns against a context that grew to 518k and compacted exactly once, at the very end. Two `hyper-code-review` passes and a `hyper-research` ran ahead of the loop in the same uncompacted 4h50m context: **408,905 paid input and 72.8M `cache_read` before the loop's first call**, against the loop's own 55,538. Codex is separately priced: 17.9M input at 91.2% cached, **1,574,163 uncached**, one round (a transport-verification round) carrying 18% of that alone. Second-largest planner line item is self-inflicted: 4 full-file `Write` calls totalling 144,001 chars, ~25% of planner output, where `Edit` would have done.

**Gotcha for a re-run.** The lead transcript is being appended to while you read it; snapshot the file first or two passes will disagree.

## 2026-09-06 — agent frontmatter buys the 1h bucket; the planner bridge was not needed

**Question.** Claude Code 2.1.248 added `experimental.cacheTtl` to subagent frontmatter. Does a native subagent carrying it actually write `ephemeral_1h`, or only the main thread and `claude -p` (the 2026-09-04 entry) can?

**Method differs from the shared one above.** Two throwaway project agents under `.claude/agents/`, identical but for the field: same `model: fable`, same `tools:` list as the real planner. Each dispatched from its own `claude -p` session, sequentially, and read back from `~/.claude/projects/<cwd>/<session>/subagents/agent-*.jsonl`. Claude Code 2.1.261.

| arm | `ephemeral_5m` | `ephemeral_1h` | `cache_read` |
|---|---|---|---|
| no `cacheTtl` | 13,226 | 0 | 2,604 |
| `experimental.cacheTtl: 1h` | 0 | 13,217 | 2,604 |

Single-variable: same model, same tools, same read floor, and the 9-token prefix difference is the distinguishing marker text described next.

**Two traps that cost a first attempt.** *Identical prefixes collapse the A/B.* The first run spawned both arms in parallel from bodies that differed only in frontmatter; the second arm read the first's just-written prefix (`cache_read` 15,662 = 2,604 + 13,058) and wrote **0/0**, which reads as a clean negative. Give each arm a textually distinct system prompt and run them sequentially. *Agents are not hot-reloaded.* A `.claude/agents/*.md` added mid-session is invisible to the running session's `Agent` tool — `Agent type '…' not found`. Spawn from a fresh `claude -p` instead. This failure mode is loud, which is why both arms were new files rather than an edit to the installed `planner`: an edited definition could have silently kept serving the old frontmatter and produced a false negative.

**Settled:** `agents/planner.md` carries the field and `scripts/planner-bridge.mjs` is retired — the bridge existed only to move the planner into the 1h bucket, and three lines of frontmatter do it. Overage is not a differentiator: `isUsingOverage` forces 5m on a `claude -p` session too. Scope is unchanged from the 2026-08-17 verdict — the field is set on the planner alone, because 1h loses wherever the cache is not read back across a slow boundary.

## 2026-09-06 — `codex doctor` never resolves the default; the catalog rule does

**Question.** Can a run's effective model be read from a documented Codex surface *before* the spawn, or does it need the session rollout file deferred in [decisions.md](decisions.md) as too version-fragile?

**Method differs from the shared one above.** Not the transcript corpus but direct CLI probes on codex-cli 0.153.4, with a throwaway empty `CODEX_HOME` standing in for a machine whose `config.toml` names no model.

| probe, empty `CODEX_HOME` | result |
|---|---|
| `codex doctor --json` | `checks["config.load"]` status `ok`, `details.model` `"<default>"` — the literal placeholder, never a resolved name |
| flagless `codex exec` under the same home | 401 on auth, but the rollout is still written: `turn_context.payload.model` = `gpt-6-astra` |
| `codex debug models` | `gpt-6-astra` at `priority` 1, `visibility: "list"`; `gpt-reserve` at 3 is `hide` |

So the catalog rule (lowest `priority` whose `visibility` is `list`) reproduces what the spawn actually used, and doctor alone cannot. Cost of the pair: doctor **~1s** (1.11s under the empty home, 0.86s under the real one), the catalog **under 0.1s** under either — it answers the same list from a cold empty home that writes no `models_cache.json`, so a warm cache is not what makes it fast.

**A pinned config would have been caught by doctor alone.** This machine's reviews flipped `gpt-5.6-sol` (09:48 rollout) → `gpt-6-astra` (11:31), which looks like default drift and is not: `~/.codex/config.toml.bak` carries `model = "gpt-5.6-sol"` where the live `config.toml` now carries `model = "gpt-6-astra"`, and the 10:12 session's rollout carries both values — a pin changed mid-session. Doctor reports a pinned model directly; the catalog step exists for the unpinned case, which this was not.

**Settled:** `codex-model-effective` is resolved from the doctor → catalog pair; the rollout path stays unused. The smoke script asserts both surfaces still have the shape the rule reads, since a Codex-side change would otherwise silently stop the recording.
## 2026-09-08 — changing effort mid-thread costs the whole resume cache

**Question.** `--resume auto` gates on `codex-model-effective` because a model change breaks the prompt cache. Does a reasoning-effort change break it too — is the ungated effort path a real cost hole or a theoretical one?

**Method.** Direct codex-cli 0.153.4 spawns mirroring the bridge's argv (`codex exec --json -c model_reasoning_effort=<v> --sandbox read-only -`; resume as `codex exec resume --json -c model_reasoning_effort=<v> -c sandbox_mode=read-only <tid> -`). Two structurally identical threads, one-word prompts, turn 2 differing only in effort. Numbers are `turn.completed.usage`.

| run | input | cached | cache% |
|---|---:|---:|---:|
| A fresh (low) | 16,666 | 12,160 | 73.0% |
| B fresh (low) | 16,667 | 12,160 | 73.0% |
| A resume, low → low | 16,698 | 16,512 | **98.9%** |
| B resume, low → high | 16,699 | 12,160 | **72.8%** |
| B resume, high → high | 16,732 | 16,512 | **98.7%** |

The changed-effort turn lands on exactly the fresh-run figure: the thread's own history stops being cached and only the shared instruction prefix survives. Uncached input goes 186 → 4,539 (24x) on a 16.7k thread. The last row is the control that rules out "high effort simply caches worse" — the next turn, effort unchanged, recovers to 98.7%. B also ran *after* A, so the treatment had the warmer cache of the two and still missed.

**Not a prompt-text effect.** `codex debug prompt-input -c model_reasoning_effort=low|high` renders byte-identical input lists (only message ids and `create_time` differ), so the miss comes from the request-side parameter, not from effort-dependent prompt content. The surviving 12,160 (= 128x95, as 16,512 = 128x129) is the 128-token-block prefix both efforts share.

**Scale.** What is lost is everything after that shared prefix, so it grows with the thread. This repo's 2026-09-07 code review recorded 610,477 input / 590,080 cached; an effort change on that round would have left ~12k cached rather than ~590k.

**Settled: the hole is real, the probe is missing.** An effective-effort resume gate is justified on the same ground as the model gate, and effort is the easier of the two to change by accident — one `~/.codex/config.toml` line. It is not built because no *pre-spawn* surface reports the effective effort, which is what the resume decision needs. `codex doctor --json` `checks["config.load"].details` carries `model` and `model provider` but no effort key (verified on a machine with `model_reasoning_effort = "high"` set), and `debug prompt-input` is identical across efforts as above. Two surfaces do report it, both too late: `codex exec`'s human-readable startup banner prints a `reasoning effort:` line beside `model:` — but only without `--json`, which drops the banner entirely (`thread.started` carries `thread_id` alone, stderr is empty) — and the rollout's `turn_context.effort` records it per turn afterwards (verified: thread B's file reads `low`, `high`, `high`, matching the runs above). Recording it would mean the bridge parsing `~/.codex/config.toml` itself plus profile layering (`-p`) and env overrides — exactly the surface the model path was designed to avoid. Deferred pending an upstream field; see [decisions.md](decisions.md).

## 2026-09-20 — Codex forks itself mid-review, and the bridge never sees the bill

**Question.** Codex review spend on the `iki` repo felt disproportionate. Where does it actually go?

**Method.** Two sources. (a) Bridge artifact frontmatter across `.hyperclaude/{code-reviews,plan-reviews,research}/` in `iki` and this repo — `codex-input-tokens`, `codex-cached-input-tokens`, `codex-output-tokens`. (b) The codex rollout corpus, `~/.codex/sessions/<Y>/<M>/<D>/rollout-*.jsonl`: `session_meta.payload.cwd` for the project, `source.subagent.thread_spawn.parent_thread_id` to tell a forked child session from a root one, and the last `token_count` record's `payload.info.total_token_usage` for the session total.

| repo | runs (artifacts) | avg input/run | worst run |
|---|---:|---:|---:|
| iki | 41 | 2.28M | 12.73M |
| hyperclaude | 61 | 1.42M | 5.89M |

The artifact numbers understate it, because a review session can spawn children. September 2026 rollouts, by cwd:

| project | root sessions | forked children | input |
|---|---:|---:|---:|
| iki | 19 | **21** | 48.2M root + **29.6M forked** = 77.8M |
| charivo | 23 | 0 | 61.2M |
| hyperclaude | 10 | 0 | 13.9M |

**What the forks are.** `~/.codex/AGENTS.md` was a verbatim copy of the user's Claude Code `CLAUDE.md` — including *"## 6. Delegate What Pays … fork when the work needs what you already know"*, a rule written for Claude Code's `Agent` tool. Codex reads that `AGENTS.md` on every bridge spawn and obeys it (mechanism: the 2026-09-22 entry below). In the 2026-09-19 `vs-cdc364c` review (thread `01a0bbe5`), it issued three `spawn_agent` calls with `fork_turns: "all"` — `/root/fresh_review` 5.07M, `/root/fix_round_review` 2.16M, `/root/fit_fix_review` 3.58M. The artifact recorded the root session's 12.73M; the true cost was **23.5M**, a 46% under-report. `fork_turns: "all"` is the multiplier: the child re-bills the parent's whole accumulated context.

**Two compounding effects, not fixed here.** That one slice took three `--resume` rounds costing 5.5M → 10.0M → 12.7M recorded — resume re-sends the prior transcript every turn *and* the turn count grows, so per-round cost rises super-linearly and a fresh round can be the cheaper one (weigh against the convergence benefit in [decisions.md](decisions.md)). And the worst run hit compaction mid-review: per-turn context climbed 16k → 215k over ~80 `exec` calls, reset to 47k, climbed again to 91k. `iki`'s `auto-rig.ts` is 3,774 lines with a 5,112-line test file, and the reviewer re-reads them; the same review in this repo spawns nothing.

**Every fork parent was a bridge session.** All ten September fork parents outside `iki` were bridge reviews too — `worship-trace` (code-review x4, plan-review x2), `issueage` (code-review, plan-review), `cimulity` (code-review, plan-review). Classifying a parent means searching **all** its user messages for the prompt signature: the first is a `<recommended_plugins>` prelude, so a `head -1` lookup reports a false negative on every session.

**Skipping the global `AGENTS.md` per-spawn is not possible.** On codex-cli 0.154.0 (probed with `codex debug prompt-input "hi"`, which renders the model input without a turn, plus one tiny real `exec` for the exec-only flag): `-c project_doc_max_bytes=0` drops the *project* `AGENTS.md` and keeps the global one; `exec --ignore-user-config` skips `config.toml` (effort fell from `high` to unset) but still injects the global file; the binary's config key list has no `include_agents_md`-style switch. A `CODEX_HOME` redirect would skip it but also moves `auth.json` and the sessions store that `--resume` looks threads up in.

**Settled wrongly — see 2026-09-22.** v1.17.1 shipped `-c features.multi_agent=false` because `codex -c features.multi_agent=false doctor --json` accepted the key. Acceptance was all that was checked; the override changed nothing, and v1.17.2 removed it.

## 2026-09-22 — the sub-agent tools come from the model catalog, and are fixed per thread

**Question.** A `zeikar.github.io` code review run under v1.17.1 still forked: 532,143 input recorded for the root, plus an unrecorded `/root/review_print` child at 289,004 — 35% of ~821k. Why didn't `features.multi_agent=false` stop it, and what would?

**Method.** codex-cli 0.154.0, bridge-shaped argv. `codex debug prompt-input "hi"` renders the model input without a turn and `codex features list` shows effective flag state. Behavioral probes are one-shot `codex exec` runs whose prompt explicitly asks for a `spawn_agent` call — the strictest case, a direct user request — read back from the rollout (`spawn_agent` calls; `turn_context.payload.multi_agent_version`). Tool availability was cross-checked by asking the model to list its tools.

| override | result |
|---|---|
| `features.multi_agent=false` (v1.17.1) | spawns; `features list` shows `multi_agent` and `multi_agent_v2` both false, prompt input byte-identical |
| `features.multi_agent_v2=false` | spawns; prompt input byte-identical |
| `agents.max_depth=0`, `agents.max_threads=1` | spawns (`max_threads=0` is rejected: must be at least 1) |
| `developer_instructions="…work alone…"` | spawns 2/2 — it lands as a developer message (`AGENTS.md` is a user message) yet loses to the explicit request; against `AGENTS.md`'s indirect nudge, untested |
| the `codex debug models` catalog with every `multi_agent_version` nulled, passed as `-c model_catalog_json="<path>"` | **no spawn, 2/2** — 27 tools → 21, all six collaboration tools gone; model and effort unchanged |

**Where the tools come from.** Each catalog entry carries `multi_agent_version` — `v2` for `gpt-6-astra`, `gpt-5.6-sol` and `gpt-5.6-terra`, `v1` for `gpt-5.6-luna`. That, not the feature flag, puts `spawn_agent`, `send_message`, `followup_task`, `wait_agent`, `interrupt_agent` and `list_agents` in front of the model. Nulled alone the thread records `v1` (still no collaboration tools); with `features.multi_agent=false` as well, `disabled`.

**It is fixed when the thread is created.** A v2 thread resumed with the patched catalog stays `v2` and spawns; a thread created with the patched catalog stays off even when resumed without it. A bridge-side patch would therefore also need a resume gate for every thread begun before it.

**Why Codex spawned at all.** Its v2 base instructions read: *"Do not spawn sub-agents unless the user or applicable AGENTS.md/skill instructions explicitly ask for sub-agents, delegation, or parallel agent work."* The global `AGENTS.md`'s "Delegate What Pays" section is that explicit ask.

**Settled: fix the trigger, not the tool list.** The patched catalog is the only hard lever found, but it costs a probe per run, a resume gate for pre-patch threads, and a dependency on an internal field a codex update could rename without error. Removing the delegation rule from the `AGENTS.md` Codex reads restores Codex's own default; the bridge carries no sub-agent override. Method gotcha: check that an override *changes behavior*, not that codex *accepts* it.

## 2026-09-28 — live usage vs rollout snapshot; pace vs absolute

**Question.** The reviewer seat needs Codex's current usage. Which source is live, which reading decides, and how is the read pinned read-only?

**Method differs from the shared one above.** Direct probes: a short-lived `codex app-server` sent JSON-RPC `initialize` + `account/rateLimits/read` (no model turn), compared against a local rollout's `token_count.rate_limits` (`~/.codex/sessions/**/rollout-*.jsonl`); `config/read` on the same server for the effective sandbox and approval. codex-cli 0.154.0, then 0.156.1.

**Rollout snapshot vs live.** A two-day-old rollout showed the weekly window at **67%** while the live RPC read **81%** — a rollout reflects only this machine's last Codex turn.

**Pace vs absolute.** One reading, Plus plan:

| window | used | elapsed | pace | decision |
|---|---:|---:|---:|---|
| 5h | 38% | 38% | 1.00 | codex |
| weekly | 81% | 65% | **1.25** | claude |

A first-window-only rule would have seated Codex against the binding window.

**Probe shape.** The rate-limits reply arrived in **0.8 s** on 0.154.0 and **0.64 s** on 0.156.1. `app-server` accepts root `-s`/`-a` but ignores them — `config/read` returned sandbox and approval both null for `-s workspace-write -a on-request app-server`, sandbox `workspace-write` for `-c sandbox_mode=workspace-write app-server`, and `read-only` / `never` for `-c sandbox_mode=read-only -c approval_policy=never app-server`.

**Settled:** read usage live over the RPC, never from a rollout; decide on pace across every reported window, not the first window's absolute figure; pin the probe with `-c` overrides, since root `-s`/`-a` never reach `app-server`. At under a second with no model turn, one probe per run costs nothing measurable.

## 2026-12-09 — gpt-6.2-sol needs more review rounds than gpt-6.1-sol

Plan chains: mean **4.32** rounds on 6.2-sol (n=26) against **3.31** on 6.1-sol (n=89), permutation p=0.003. `vs-main` code chains: 3.21 against 2.37, p=0.005. A 6.2 plan chain hit the 10-review cap. Rejected levers (edge-rule, stop on a "send back to design" verdict, recurring-blocker rule) did not hold up when all findings were classified rather than read from headlines, so the plugin is unchanged. Before comparing across dates, take the model from the rollout's `turn_context.payload.model`, and exclude `# (codex failed)` artifacts, which parse as zero findings.
