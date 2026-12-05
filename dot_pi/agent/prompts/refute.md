---
description: Adversarially verify the claims made above against the whole application
argument-hint: "[focus]"
---
# Refute the claims above

## 1. List the claims first

List each factual claim in this conversation that still matters. Include claims about behaviour, fixes, callers, performance, memory, and test coverage. Number them.

Do not list an edit that the diff already shows.

Print the list. Then print `Verifying N of M`. M is the number of claims you found.

If a claim is too vague to test, mark it `UNTESTABLE` and say what makes it testable. Never drop a claim without a note.

## 2. Split the claims by method

- **Command claims.** A command can decide these: analyzer, lint, type check, test, build, LSP reference search, or `git log -S`. Run the command. Do not send this claim to an agent.
- **Judgement claims.** These claims need an agent: "this is the only path that...", "this cannot leak", "the callers are not affected".

## 3. Run the adversarial pass

Start one agent for each judgement claim. Run the agents in parallel. Use two agents at one time if the model server is slow.

Give the agent the claim, the file paths, the symbol names, and the code. Do not give the agent your reasons for the claim. The agent has no context and must not copy your view.

Brief for the agent:

> Try to refute this claim in the context of the whole application. Do not limit your work to the named file. Trace the callers and callees with LSP references, not with text search. Check the application invariants: startup order, shutdown order, error paths, retries, concurrency, persistence, migrations, config defaults, and feature flags. Look for the second caller, the other entry point, the error path that skips cleanup, and the assumption that holds in the test but not in production. Use the verdict REFUTED when you cannot establish the claim. Report the verdict, the evidence as `file:line`, the observation that would falsify the claim, and what you could not check.

Use these verdicts: `HOLDS`, `REFUTED`, `UNVERIFIED`. `UNVERIFIED` is a correct answer. Never change `UNVERIFIED` to `HOLDS`.

For an expensive claim (money, auth, data loss, hot-path performance), use two agents. If they disagree, use `UNVERIFIED`.

Never run a suite that spends real money or uses a live account. In dart-bot, `mise run test-live` is not permitted. Report such a claim as `UNVERIFIED`.

## 4. Nothing to refute

If every claim holds, say that in one line. A clean pass is a valid result.

Report `REFUTED` only with the observation that breaks the claim. Keep the default: use `REFUTED` when you cannot establish a claim.

## 5. Report

Make a table: claim number, verdict, one-line evidence, and what you checked.

- **Refuted.** Withdraw the claim and state the correct behaviour. If the claim was about a fix, say that the fix is wrong and name the real defect. Never delete the claim from the summary without a note.
- **Unverified.** Name the claim, the reason, and what you need to check it.
- **Scope.** List the parts of the application that you did not trace.
