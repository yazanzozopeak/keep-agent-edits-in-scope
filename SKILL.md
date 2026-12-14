---
name: keep-agent-edits-in-scope
description: Bound and verify small Git repository fixes when unrelated files, pre-existing user edits, or an oversized agent diff could obscure the requested change. Use for narrow bug fixes, targeted edits, and scope reviews; not broad refactors.
---

# Keep agent edits in scope

## Before editing

1. Identify the expected behavior, proposed edit paths and targeted verification. Treat the path list as the task boundary; reading neighboring files for context does not authorize editing them.
2. From the repository root, record a baseline with `git status --porcelain=v1 -uall`, `git diff --name-status`, and `git diff --cached --name-status`. For an already-modified target, capture both its worktree and staged hunks before touching it: run `git diff --no-ext-diff --no-textconv -U0 -- path/to/target` and the same command with `--cached`. Keep those baselines local to the task, never stage or send them. A path-level status does not show whether the original edit survived. If a task edit overlaps a user hunk and cannot be separated safely, stop at that file and explain the overlap. Do not stash, reset, checkout, or discard their work to get a clean baseline.

For any pre-existing untracked target (`??` in `git status --porcelain=v1 -uall -- path/to/target`), ordinary Git diffs provide no content baseline. Do not edit it without explicit authorization for that file. If authorized, take a local read-only byte hash (or secure temporary copy if a hunk-level comparison is necessary) before changes and verify the authorized result against that baseline. Do not stage it just to make a diff. Treat other untracked files as user-owned; leave them untouched.

## During the fix

- Prefer the smallest behavior change that satisfies the request. Do not propagate formatting, regenerate artifacts, change tests to make assertions weaker, or upgrade dependencies as cleanup.
- Where reproducible and practical, run a targeted regression that fails for the expected reason before the fix and passes afterward. An already-passing regression is not evidence of a fix. Report if the before-run was not possible.
- If a new write path turns out to be essential, explain what breaks without it and obtain scope approval before editing it. Continue independent in-scope work where possible.

## Before calling it done

- Check both unstaged and staged changes and untracked paths again. Inspect the final hunks, not just the list of names. If a file was already dirty, compare staged and unstaged hunks with their own baselines; compare changed content, not hunk line numbers, which can shift after unrelated insertions. Verify adjacent user edits in the actual file when hunks coalesce. Do not attribute the whole diff to this task. If unrelated changes appeared after the baseline and ownership is unclear, leave them intact and flag them.
- Run the targeted test and report its actual outcome. A passing test is not permission to ship an out-of-scope diff. Label tests as passed, failed, or not run, and distinguish a confirmed behavior fix from a static inspection.
- Report the task-owned files, pre-existing or unrelated changes left intact, the test command and outcome, and any necessary scope exception. Do not commit, push, or revert as part of this skill unless the user separately authorized that operation.
