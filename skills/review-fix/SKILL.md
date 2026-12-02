---
name: review-fix
description: Check PR review findings, repair verified defects within approved scope, and resolve review threads. Use after pr-review or when asked to address review comments.
disable-model-invocation: true
---

# Review-fix

Check each finding against the PR head and the approved spec. Fix defects within that scope. Return proposed changes to the contract to the human.

## 1. Gather findings

Read the supplied spec, decisions, latest review round for this PR if available, and its unresolved review threads. Use the [factory handoff](../_shared/factory.md) for artifact locations. Fetch all pages when reading review threads. For a standalone review without an approved spec, use the caller's authorized fix scope and clarify any unresolved product decision.

## 2. Decide which fixes to make

Reproduce the issue or identify a concrete contradiction in the code. Cite the evidence when rejecting a finding. A recorded decision explains intent but cannot override an approved requirement.

Give verified in-scope defects to the builder without another approval. If a proposed remedy would change scope, return it to [investigate](../investigate/SKILL.md) for approval of the complete revised spec. Leave the affected thread open. Record verdicts in the selected review round when one exists.

## 3. Repair and verify

Follow [tdd](../tdd/SKILL.md) for behavior fixes. Keep each finding's changes separate from other fixes. Run the related tests and [deslop](../deslop/SKILL.md). Keep cleanup in a separate commit. Preserve prior red, green, and cleanup commits.

Use the [execute verification and repair loop](../execute/SKILL.md) on the new head. Have a fresh verifier repeat the reported steps on the repaired build and check the approved criteria. Update the PR evidence to match the delivered revision.

## 4. Close the review round

When authorized to manage PR threads, reply to each fixed finding with the fix and commit link after verification passes. Resolve rejected findings with their evidence. Leave unresolved decisions and blocked checks open. For findings recorded only in a round file, append the outcomes there. Return the fixed revision, results, and open items.
