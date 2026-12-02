# PR worker contract

Read the [factory handoff](../../_shared/factory.md), repository instructions, and the full approved spec. Identify the criteria assigned to this PR. Start from the supplied repository revision. An optional design can explain earlier decisions. The spec controls the work.

1. Use the assigned branch and base. Resume an existing branch at its confirmed head. Preserve unrelated work and avoid force pushes. For a stack, branch from the supplied parent commit.
2. Choose the implementation, internal interfaces, and tests within the approved constraints. Follow [tdd](../../tdd/SKILL.md) for behavior changes. Commit a failing test for one behavior, then the passing change. Derive expected values from the spec. Record the reason for any post-red test edit with the run's decisions.
3. For application screens, use [product-ui](../../product-ui/SKILL.md). For a marketing page, use the installed design-taste-frontend skill when applicable. For either kind of screen, run the actual UI, exercise the journey, inspect the rendered result, and fix what you find. Repeat on the changed build. Report the views and states inspected.
4. Run the related tests and repository-required checks. Fix in-scope failures. Use [deslop](../../deslop/SKILL.md) on the passing diff. Keep any cleanup in its own commit.
5. Return the branch, base, delivered commit, commands and results, UI observations, and evidence locations. Make the exact commit accessible to the verifier. Return a scope conflict or missing prerequisite with the facts that caused it.

On a repair assignment, reproduce the reported defect, fix it on the assigned branch, and return the new commit and checks. The coordinator sends the revision to independent verification and handles PR publication.
