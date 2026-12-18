---
name: eli5
description: Explain pull requests and local changes using the ELI5 MCP server.
---

## ELI5 MCP

Call `eli5.explain({initial})` for a review. The response contains `id` and `result`. The MCP server is `eli5` in Codex and `plugin:eli5:eli5` in Claude Code.

## Comparison

- PR: compare the merge base with the PR head. Use the PR description and linked requirements for requested intent.
- Local changes: `git diff HEAD` for tracked changes, `git diff --cached` for staged changes, or `git diff <base>...HEAD` for a branch.
- Compare the same input and conditions on both revisions, including callers, equivalent implementations, thresholds, precedence and exceptions.

## `initial`

| Field | Format |
| --- | --- |
| `requested` | 0–12 explicit requirements |
| `findings` | 1–36 objects with a unique `ref` (`R1`, `R2`, …), a paraphrased `fact` and optional `before` |
| `unresolved` | 0–8 open technical questions |
| `singlePass` | Optional boolean. `true` disables follow-up questions. |

`before` is the verified previous outcome when it differs from `fact`. Context and uncertain comparisons omit `before`. Each text field holds up to 1000 characters. MCP arguments fit in 16 KiB of compact UTF-8 JSON. Source paths, revisions and line numbers form a separate local map indexed by `ref`.

## Follow-up and result

For `result.checks`, call `eli5.answer({id, answers})` with 1–3 answers in the order received.

- `affected_callers`, `conditions`, `request_coverage`: each answer contains `fact` and a new `ref` or `null` for missing evidence.
- `excerpt`: `fact` quotes the code behind the checked observation, up to 1000 characters, with a new `ref` mapped to its location, or `null` when it can't be found.
- `previous_behavior`: include `forRef` matching the check and `behavior` set to `changed`, `unchanged` or `unverified`. A verified comparison uses a new `ref`. An unverified comparison uses `null`.

`eli5.recover({id})` returns the completed result on the same connection for 15 minutes.

Generate a [review UI](REVIEW.md) specific to this diff. Draw the behavior in the inline and full views, with controls only for meaningful inputs. Group the explanation by behavior with local source citations.
