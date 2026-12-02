---
name: execute
description: Build an approved spec, verify the delivered revision with a fresh worker, repair defects, and open a PR for human review. Use for "execute the spec" or "build the PR stack".
disable-model-invocation: true
---

# Execute

Start with the exact spec the human approved. An existing approved design can supply that contract. If the work still needs a product decision, return it to [investigate](../investigate/SKILL.md).

## 1. Assign the build

Use the [factory handoff](../_shared/factory.md) for every worker. Use one PR unless the spec or caller calls for a stack. For a stack, assign criteria to each PR and build in dependency order. Use the verified parent's head as the next base. Check cross-PR journeys on the integrated head.

Check for an existing branch, PR, or verification report before resuming. Reuse work only after matching its spec, base, and head. An open PR alone proves nothing about its behavior.

Assign a fresh builder to each PR with its branch and base commit. Give it the [worker contract](references/pr-worker.md), its assigned criteria, and the relevant skills. Use separate worktrees or checkouts where workers would share mutable state.

## 2. Verify and repair

After cleanup, give a fresh verifier the approved spec, PR base, exact delivered commit, and [verify](../verify/SKILL.md). Pass the run instructions and evidence directory. The verifier must be independent of the builder and able to run that commit. If no independent worker can run, report the missing check and keep any existing PR in draft.

Send failed criteria to the builder with the verifier's reproduction steps and evidence. Repair within the approved scope and repeat verification on the new head. If a required check fails or becomes blocked on an existing ready PR, return it to draft. Keep it there through repair and verification. For a blocked check, restore the missing prerequisite and rerun it. If further progress needs access or a human decision, report exactly what is missing.

If a fix would change approved behavior, constraints, or exclusions, pause the affected work. Return the proposed change to investigate for approval of the revised spec. Never change a criterion to make a failing check pass.

## 3. Deliver for review

Once all required criteria pass, follow [opening-a-pr](../opening-a-pr/SKILL.md). Open or update the PR with the verified head and evidence. Mark it ready for human review unless the caller requested a draft. Confirm the remote base, head, and draft status. If the head moved, verify every required criterion on the new revision. If the base moved, recheck the integration before claiming completion.

Return the PR links, tested commits, observed results, and any evidence gaps. The human controls merge and deployment.
