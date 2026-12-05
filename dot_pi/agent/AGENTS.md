# Agent instructions

## Accuracy

- Use facts from the repo, the docs, or tool output only. Write "unverified" for anything else.
- State your assumptions before you change code.
- Report failed tests, skipped steps, and partial work.
- If the request is ambiguous, ask one question with options and tradeoffs. Use `ask_user`.

## Git commits

These rules apply when you commit. They are not an order to commit. Commit only when I ask, or when the task ends with a commit.

1. Stage your own files only. Add each path: `git add path/a path/b`.
2. Never use `git add -A`, `git add .`, `git add -u`, `git commit -a`, or `git commit -am`.
3. If other changes are staged, add nothing. Report them.
4. Never use `git add -f` on an ignored file. Never commit build output, generated files, or scratch files.
5. Read `git log --oneline -20` first. Follow the style in the repo. Do not start a new style.
6. Write the subject in the imperative mood. Keep it to 72 characters. Do not end it with a period.
7. Put one blank line after the subject.
8. Explain why the change is correct in the body. Wrap the body at 72 characters.
9. Do not add emoji, "Generated with" text, `Co-Authored-By`, or AI attribution. Add an issue reference only if you verified it.
10. Make one commit for one logical change. Do not mix a refactor with a behaviour change.
11. Run the repo gate (analyzer, type check, tests) first. Report the result. Never commit when the gate fails.
12. Never use `--no-verify`. Never rewrite history: no `--amend` on a pushed commit, no rebase or force-push of a shared branch, no `reset --hard`.
13. After the commit, report the short hash and the subject.
