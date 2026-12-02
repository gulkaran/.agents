---
name: pr-review
description: Review a PR for bugs, risk, missing tests, performance, and complexity. Use for "review this PR" or "review my PR". A blind code review precedes checking your PR against its approved spec. Pass --stateless to write no files. Changes no code.
disable-model-invocation: true
---

# PR review

Review correctness, security, scale, tests, performance, and unnecessary code.
Keep the initial reviewer unaware of the design so it evaluates the code
independently. Analysis only; never edit code or tests.

## 1. Scope the PR

- Target: the PR number, URL, or branch the human names. Otherwise match the
  current branch to its open PR. If several PRs
  remain possible, ask which to review.
- Record base, head, and whether uncommitted changes are included, so every
  finding has an unambiguous range.
- Decide whose PR it is. Yours: run steps 2, 3, and 4. A coworker's: steps 2
  and 4.

```sh
gh pr view <n> --json author --jq .author.login
gh api user --jq .login
```

- `--stateless`: write no files and run no `accio` command that writes. On
  your PR, use any supplied spec in step 3 even when there is no topic.

## 2. Blind review

Launch one fresh subagent with the diff range, PR
description, and `references/blind-review.md`. That reference defines its
inspection and report. Give it no topic documents.

## 3. Context pass (your PR only)

Read the exact approved spec and any decisions supplied by the caller. For
a local topic, resolve them with Accio. Use a separate design if the caller
included one. Report any missing context and check what is available.

1. **Annotate each blind finding** as `stands` or `conflicts with a decision`,
   citing the entry. A finding that argues against a recorded human choice is
   still reported; the human decides whether the choice holds. A decision
   never covers a defect separate from the trade-off it accepted.
2. **Check the spec.** Code that violates an acceptance criterion, an
   agreed constraint, or a recorded decision is a finding; cite the line it
   violates.
3. **Check test integrity.** Use the branch's commit history to identify red
   and green cycles. Compare each behavior's test with its red version. Later
   tests introduced in their own red cycles are expected. Changed earlier
   tests need justification in the decision record. Missing history is a gap,
   never a claimed pass.
4. **Check cleanup separation.** Verify deslop ran on this PR's changes and
   that cleanup commits follow committed implementation. Any requested
   simplification must have its own commits. A deslop no-op needs no commit.

Deviations the executing agent recorded are claims to verify, not permission.
Every fix you propose is a code change, a deletion, or a question for the
human. A missing record, capture, or document is a gap to report, never a
finding to close by creating one.

## 4. Report

Read [technical-writing](../technical-writing/SKILL.md) immediately before reporting.
Use the format in `references/blind-review.md`, with step 3 annotations on
their findings.

- Your PR without `--stateless`: write a new round in the supplied review directory,
  or use `accio path review --next` for an Accio topic. Record base and head, findings with annotations,
  verification, and what you could not check. One reviewed revision per file. Keep the original findings and tested revision in each round. Append repair outcomes separately. For an Accio topic, commit with
  `accio commit -m "add review round"`. Recommend `review-fix` for actionable
  findings.
- A coworker's PR, or any PR with `--stateless`: report in chat. Post nothing
  to GitHub unless asked.

## When not to use

- Reviewing a stack of PRs together: `stack-review`.
- Fixing findings: `review-fix`.
- Simplifying working code without a review: `code-simplification`.
