---
description: Dart/Flutter code-quality review and cleanup
argument-hint: "[path] [--fix]"
---
# Dart code quality

## 0. Read the config first

The target is `${1:-lib}`. The mode is `${2:-report}`. Change files only in `--fix` mode.

In `--fix` mode, a theme with no safe mechanical fix is a valid outcome. Do not refactor correct code to show work.

Read `pubspec.yaml` for the SDK version. Use that version. Do not use a remembered version.

Read `analysis_options.yaml` for the active rules. Never edit this file in this run.

Do not touch these paths: `*.g.dart`, `*.freezed.dart`, `*.mocks.dart`, `lib/generated/`, `lib/l10n/messages_*`, and the paths in `analyzer.exclude`.

Never add `// ignore:` or `// ignore_for_file:`. Fix the diagnostic or report it.

If the target has more than 40 files, do not start. Group the candidates by theme and ask me which theme to take. Use one theme for each run. Start no more than two agents at one time.

## 1. Set the priority

1. Correctness. Keep the public behaviour.
2. Hot-path performance and the number of allocations.
3. Duplication removal.
4. Readability and names.

Never trade item 1 for item 3 or item 4.

"Functional" means pure functions. It does not mean `.map().where().fold()`. On a hot path, use a plain loop. Do not add closures, `toList()` copies, or intermediate iterables in a `build` method.

## 2. Review targets

- **Duplication.** Use pi-lens ast-grep patterns to find function bodies that are almost the same. Report the pairs with `file:line` and the lines that differ. Merge one pair in one commit. Never merge two sites when the difference is real.
- **Parameters.** Name each boolean parameter. Name each parameter when two or more have the same simple type: `int`, `double`, `String`, or `Decimal`. Use 4 positional parameters or less and 6 named parameters or less. If you need more, pass an object. The repo sets `avoid_positional_boolean_parameters` to `ignore`. Mark old violations as `pre-existing`.
- **Comments.** Report a comment that contradicts the code. Delete a comment that repeats the code. Do not delete documentation from a public API member.
- **Size.** Use these limits: 40 lines for one function, 3 levels of nesting, 1 level of boolean flag.
- **Memory.** Check these classes: controllers without `dispose()`, `StreamSubscription`s, `ChangeNotifier`s, listeners that an error path does not remove, and caches without eviction.

## 3. Tests

- For each test you change, name the bug that the test catches. If you find no bug, improve the test or delete it. Say which one you did.
- Merge redundant assertions only. Keep each edge case. A smaller suite with less coverage is a regression.
- Use shared fakes, stubs, and builders. A helper must be clear without a comment.

## 4. Verify

- Run `flutter analyze`, or `dart analyze` for a pure Dart package. Fix the diagnostics that you caused, and the diagnostics in the files you changed. Report the other diagnostics as `pre-existing` and count them.
- Run `flutter test` after each change.
- Run `dart format` on the changed files only.
- Give each claim about a fix to an independent verifier agent. The verifier must read the diff and try to refute the claim. Use two attempts at most. After the second rejection, stop and report the claim as unresolved.

## 5. Nothing to report

A review can find nothing. Zero findings is a complete result, not a failure.

Report a finding only when you can name the input, state, or call path that shows the problem. If you cannot name it, do not report it.

Before you report "none", state what you checked and the command output that supports the result. A pass without coverage is not a result.

## 6. Report

Group the findings by theme. Give `file:line`, the reason, and `regression` or `pre-existing` for each one. Separate the mechanical fixes you applied from the judgement calls you did not make. Write "none" for an empty section.
