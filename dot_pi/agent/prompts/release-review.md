---
description: Review all commits since the latest release tag
argument-hint: "[base-tag]"
---
# Release review

## 1. Find the baseline first

The baseline is `${1:-latest release tag}`.

If I give no tag, find it with `git describe --tags --abbrev=0`. If that command fails, run `git tag --sort=-v:refname | head -1`.

Print the tag, its commit, and the output of `git log --oneline TAG..HEAD | wc -l`.

Stop and report when the tag is missing or the range is empty. Run `git fetch --tags` first for a shallow clone. Do not use a guessed baseline.

The range must have 25 commits or less. `git diff --stat TAG..HEAD` must have 3000 lines or less. If the range is larger, show the stat and wait for my answer.

## 2. Review each commit

Start one background agent for each commit. Give it `git show` and the commit message.

The agent must answer one question: does the code do what the message claims?

Report these defects with `file:line`:

- the message does not match the behaviour
- a default changed
- an error path lost its handling
- dead code
- a test is missing or was removed
- an API, schema, or migration changed without a note

## 3. Review across commits

Start three background agents:

1. Find regressions and behaviour changes against the baseline.
2. Find resource leaks: listeners, timers, subscriptions, caches, unbounded growth, and handles that an error path does not close.
3. Find performance changes: hot paths, new I/O, O(n²) loops, removed caching, and blocking calls.

Each agent must give the mechanism, the trigger path, `file:line`, and its confidence.

Write "unverified" when the agent did not read the full path. Do not guess.

## 4. Nothing to report

A review can find nothing. Zero findings is a complete result, not a failure.

Report a finding only when you can name the input, state, or call path that shows the problem. If you cannot name it, do not report it.

Before you report "none", state what you checked and the command output that supports the result. A pass without coverage is not a result.

Do not report a cosmetic issue as a defect to fill the severity list.

## 5. Report

- List the findings by severity. Mark each one `regression`, `pre-existing`, or `cosmetic`.
- Add a table of behaviour changes: what the user sees before and after.
- Give a production readiness number from 0 to 100. List the blockers.
- Write the changelog for users only. Use these groups: Breaking, Added, Changed, Fixed, Internal. Add a commit reference to each line.
- Write "none" for an empty section. Do not add filler.
