# Argv grammar — hyper-code-review

Detailed parsing rules for `$ARGUMENTS` in `/hyperclaude:hyper-code-review`. Loaded only when the parser logic itself is in question — the SKILL body keeps a compact summary plus the dispatch table.

## Pre-normalization

If the first whitespace-delimited token equals `uncommitted` case-insensitively, lowercase that single token to `uncommitted` first. No other tokens are normalized.

## Regex (case-sensitive — no `/i` flag)

```
/^(?:(uncommitted|[0-9a-f]{7,40}|vs\s+[A-Za-z0-9._/][A-Za-z0-9._/-]*))?(?:\s*(--resume)(?:\s+(?!-)(\S+))?)?\s*$/
```

- **Group 1** — optional target. After pre-normalization, `Uncommitted` / `UNCOMMITTED` / `uncommitted` all match. The hex SHA range is `[0-9a-f]` (lowercase only), so `ABC1234` is rejected at the skill layer. The `vs <ref>` ref starts with `[A-Za-z0-9._/]` then continues with `[A-Za-z0-9._/-]*` — leading `-` forbidden (e.g. `vs -foo` rejected).
- **Group 2** — literal `--resume` token (truthy when present, undefined when absent).
- **Group 3** — optional resume artifact path. Negative lookahead `(?!-)` forbids leading `-` (e.g. `--resume -bad` rejected at the skill layer).
- Bare `--resume` (Group 2 truthy, Group 3 undefined) maps to bridge argv `--resume auto`.
- Default target (Group 1 absent) → `--base main`. The dispatch table passes it explicitly; it is also the bridge's own `parseArgs` default.

## Rejected input

Order is fixed — target first, then `--resume` — so `--resume vs main` and `vs --resume` are rejected. Anything failing the regex after pre-normalization: explain why and ask the user to clarify, then stop.

## Resume semantics

See `${CLAUDE_PLUGIN_ROOT}/references/bridge-review-calls.md` for the shared `--resume` semantics (explicit vs `auto` fallback, the `template-version` precondition). Code-review-specific detail:

- Identity check (fresh vs resumed): same `cwd`, same target (base-ref NAME match for `--base`, exact SHA match for `--commit`, symmetric absence of both for `--uncommitted`), prior thread present, prior status ∈ {fresh, resumed}.
