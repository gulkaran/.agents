---
name: factory
description: Take a feature idea through investigation, spec approval, implementation, and independent verification to a pull request ready for human review. Use when asked to deliver a change through factory.
---

# Factory

Carry the work through the following steps in the current conversation. Keep the original request, constraints, and artifact locations with the task.

1. Read [sharpen](../sharpen/SKILL.md). Apply it to the idea and pass the rewritten prompt and original request directly to [investigate](../investigate/SKILL.md). The user can answer questions here. They never need to relay a prompt.
2. Follow investigate through research, experiments, and the user's approval of the complete spec. If the user already supplied and approved the exact spec, use it. A sharpened prompt alone carries no approval.
3. Give [execute](../execute/SKILL.md) the approved version using the [worker handoff](../_shared/factory.md). Execute owns building, [independent verification](../verify/SKILL.md), and repair. Use [product-ui](../product-ui/SKILL.md) for application screens. The user can request [design](../design/SKILL.md) for more implementation detail.
4. If delivery requires different behavior, explain what must change and why. Return to investigate for approval of the revised complete spec before building the change. Keep routine implementation decisions and fixes with the builder.
5. Hand back the ready PR, verified head, checks, evidence, and any limits. Honor an explicit draft request. If an acceptance criterion remains failed or unverified, report it and keep the PR in draft. The human owns merge and deployment.
