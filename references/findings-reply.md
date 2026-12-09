# Structured findings reply — shared reference

The worker reply contract and its validation for the loops whose worker edits files in place and answers with a per-finding map: `hyper-implement-loop` (the `fixer`) and `hyper-docs-loop` (the `documenter`). Read at Step 0 beside `loop-protocol.md`. The loop's own `failure-protocol.md` names the worker and the two reports this file escalates to: its **reply-contract failure** and its **format, iter N** report.

## Reply shape

For every cited finding, its own `finding:` / `status:` / `files-changed:` / `verification:` / `notes:` block, delivered as the worker's FINAL TEXT. There is no output file: the worker edits in place. The lead avoids reading full source or doc bodies on the normal path, but may run scoped `git status` / `git diff --stat` / targeted file reads for validation and failure reporting.

## Schema gate (accept rule)

The accept condition for every worker reply — the first fix round's spawn `<result>`, any corrective redo, and every later round's `<result>`. A reply **fails** if any of the following are true:

- It has no per-finding block (the structured-schema fields are entirely absent).
- It is missing a block for any cited finding.
- Any `status:` value is not exactly `fixed` or `not-applicable` (no synonyms, no extra words).
- A `notes:` field is omitted when `status: not-applicable` (the reason is required; an empty or missing `notes:` fails the gate).

Small extra prose (a one-line summary, a brief comment before or after the blocks) is tolerated and does not fail the gate. A diff dump, patch block, or verbatim source-body echo fails the gate **even when all required schema fields are present** — the worker's "No diff dump" rule is enforced here. The gate checks the reply structure only; the lead performs no filesystem existence check here.

On any gate failure, send ONE corrective:

```
SendMessage({
  to: "<agent_id>",
  summary: "Reply contract: structured schema only",
  message: "<re-state: for every cited finding emit finding:/status:/files-changed:/verification:/notes: fields on their own lines; status must be exactly 'fixed' or 'not-applicable'; notes: is required when status: not-applicable; no diff dump, no patch block, no source-body echo; a small prose summary is tolerated but must not replace the schema>"
})
```

If the next reply still fails the gate → STOP with the loop's **reply-contract failure** report.

## Fix-validation redo pipeline

Every worker reply passes, in order: (1) **schema gate** → (2) **semantic finding-map check**. A corrective redo re-enters the pipeline from the schema gate — never "just the finding-map check". The budget is per stage: exactly ONE corrective redo each, then STOP.

A reply is judged by these two stages alone, whether or not it changed any files — a worker that changes nothing is bounded by the loop's cap and the next re-review, not by a git-state check.

**Semantic finding-map check (stage 2):** the lead reads the reply in context and verifies that every cited blocking finding maps to `status: fixed` OR `status: not-applicable` with a non-empty `notes:` reason. If one or more findings are unmet (status missing, or `fixed` but the lead judges the explanation impossible, or the required `notes:` for `not-applicable` is absent or empty): send ONE corrective `SendMessage` to `agent_id`, re-issuing only the unmet findings and instructing the worker to address them. Its reply re-enters the full pipeline: schema gate → semantic finding-map check. If the redo still fails the semantic check → STOP with the loop's **format, iter N** report, surfacing the unmet findings for manual triage. The loop does not auto-restore — the tree is left as the worker last touched it.

**Invalid-finding path:** a finding the worker returns as `not-applicable` with a non-empty `notes:` reason is treated as **addressed** for gate purposes and does not block the loop. The next re-review is the arbiter: if the reviewer drops the finding the loop continues normally; if the reviewer re-raises it, it re-enters the normal loop and counts toward the cap.
