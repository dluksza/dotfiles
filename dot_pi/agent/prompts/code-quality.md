---
description: Language-agnostic code-quality review and cleanup
argument-hint: "[path] [--fix]"
---
# Code quality

## 0. Find the facts first

The target is `${1:-.}`. The mode is `${2:-report}`. Change files only in `--fix` mode.

In `--fix` mode, a theme with no safe mechanical fix is a valid outcome. Do not refactor correct code to show work.

Print this table before you review:

- The languages and versions. Read them from the manifest or the lockfile.
- The formatter, linter, type checker, and test runner. Read the commands from the CI config, `Makefile`, `justfile`, package scripts, or README.
- The generated, vendored, and third-party paths. Read them from the linter exclude list, `.gitattributes`, or the generated-file markers. These paths are read-only.
- The suppression syntax: `// ignore:`, `# noqa`, `@ts-ignore`, `//nolint`, or `# type: ignore`.
- The active rule set. Read the lint config file.

Never edit the lint config in this run. Propose a rule change as a separate task.

If you cannot find one of the four commands, stop and ask. Do not guess a command or a flag.

Never add a suppression to hide a diagnostic. Report a wrong diagnostic and leave it.

## 1. Limit the scope

If the target has more than 40 files, do not start. Group the candidates by theme and count the files. Ask me which theme to take.

Use one theme for each run. Start no more than two agents at one time.

## 2. Set the priority

Use this order when rules conflict:

1. Correctness. Keep the public behaviour.
2. Hot-path performance and the number of allocations.
3. Duplication removal and shared code.
4. Readability and names.

Never trade item 1 for item 3 or item 4.

"Functional" means pure, testable functions. It does not mean chained map, filter, and reduce. On a hot path, use a plain loop that does not allocate for each element. Do not add closures, copies, or intermediate collections in a hot loop or a render path.

## 3. Check the tool first

For each rule in step 4, ask if a tool already decides it. If the tool has the rule but the rule is off, that is the finding. Propose to enable the rule and to apply the mechanical fix one time. Do not review this rule again in each run.

## 4. Review targets

- **Duplication.** Find it with a structural search, not by eye. Report the candidate pairs with `file:line` and the lines that differ. If the language has no structural search, say so and use a similarity pass. Mark that result as low confidence. Merge one pair in one commit. Never merge two sites when the difference is real.
- **API shape.** Name each boolean parameter. Name each parameter when two or more parameters have the same simple type: `int`, `double`, `String`, money types, or IDs. Use 4 positional parameters or less. Use 6 named parameters or less. If you need more, pass an object. Mark old violations as `pre-existing`.
- **Comments.** Report a comment that contradicts the code. Delete a comment that repeats the code. Do not delete documentation from a public API member.
- **Size.** Use these limits: 40 lines for one function, 3 levels of nesting, 1 level of boolean flag.
- **Resources.** List the leak classes for the language first: subscriptions, listeners, timers, goroutines, file handles, caches without eviction, and objects kept by closures. Then check each class.

## 5. Tests

- For each test you change, name the bug that the test catches. If you find no bug, the test is weak. Improve it or delete it. Say which one you did.
- Merge redundant assertions only. Keep each edge case. A smaller suite with less coverage is a regression.
- Use shared fakes, stubs, and builders. Do not copy setup code. A helper must be clear without a comment.

## 6. Verify

- Run the formatter, the linter or type checker, and the tests from step 0. Fix the diagnostics that you caused, and the diagnostics in the files you changed. Report the other diagnostics as `pre-existing` and count them.
- Format the changed files only. Do not reformat other files. A large diff costs review time.
- Give each claim about a fix to an independent verifier agent. The verifier must read the diff and try to refute the claim. Use two attempts at most. After the second rejection, stop and report the claim as unresolved. Never continue when the verifier does not answer.

## 7. Nothing to report

A review can find nothing. Zero findings is a complete result, not a failure.

Report a finding only when you can name the input, state, or call path that shows the problem. If you cannot name it, do not report it.

Before you report "none", state what you checked and the command output that supports the result. A pass without coverage is not a result.

## 8. Report

Group the findings by theme. Give `file:line`, the reason, and `regression` or `pre-existing` for each one. Separate the mechanical fixes you applied from the judgement calls you did not make. Write "none" for an empty section.
