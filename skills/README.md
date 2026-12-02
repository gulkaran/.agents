# Skills

Start with `/factory <idea>` to take a change to a PR ready for human review. Answer the open product questions and approve the complete spec in the same conversation.

## Workflow

```text
        ┌─────────────────────────────┐
        │       /factory <idea>       │
        └──────────────┬──────────────┘
                       │  runs /sharpen automatically
                       ▼
        ┌─────────────────────────────┐
  ┌────▶│         /investigate        │  Research, experiment, ask open questions
  │     └──────────────┬──────────────┘
  │                    │  You approve the complete spec
  │                    ▼
  │     ┌─────────────────────────────┐
  └─────│           /execute          │◀────┐
        └──────────────┬──────────────┘     │
                       │                    │
                       ▼                    │  Failed check
        ┌─────────────────────────────┐     │
        │           /deslop           │     │  Repair and retest
        └──────────────┬──────────────┘     │
                       │                    │
                       ▼                    │
        ┌─────────────────────────────┐     │
        │           /verify           │─────┘
        └──────────────┬──────────────┘
                       │  A fresh verifier confirms every criterion on this commit
                       ▼
        ┌─────────────────────────────┐
        │    Ready PR with evidence   │
        └──────────────┬──────────────┘
                       │
                       ▼
        ┌─────────────────────────────┐
        │         Human review        │  Findings go to /review-fix, then back through verification
        └──────────────┬──────────────┘
                       ▼
              Human merge and deploy
```

The left arrow returns a scope change to investigation for approval of the revised spec.

| Step | Outcome |
| --- | --- |
| [Factory](factory/SKILL.md) and [sharpen](sharpen/SKILL.md) | Sharpen the request and send it straight to investigation. |
| [Investigate](investigate/SKILL.md) | Run 3 to 5 research workers before making decisions. Test open questions and agree on observable acceptance criteria. |
| [Execute](execute/SKILL.md) | Build the approved spec. Use [product-ui](product-ui/SKILL.md) for app journeys and the installed taste skill for marketing pages. |
| [Verify](verify/SKILL.md) | A fresh verifier exercises the delivered revision. The builder fixes defects and the verifier checks the new head. |
| [Open the PR](opening-a-pr/SKILL.md) | Publish the verified head with evidence for a human to review. The human decides when to merge and deploy. |

[Design](design/SKILL.md) is available when you want a separate implementation plan. Workers can otherwise make implementation choices within the spec. A change to agreed behavior goes back for spec approval.

## Run locally or in the cloud

Use a checkout of this repository's `skills/` directory as the skill bundle. Keep its relative directory structure so workers can load shared instructions. You can link a local client's skills directory to this checkout or supply the relevant files to a remote worker. The marketing skill is a separate install named `design-taste-frontend`.

For named Codex agents, link the two [research role files](investigate/agents) into `~/.codex/agents/` or copy them into the target repository's `.codex/agents/`.

Pass an artifact directory to factory to keep the spec, research, and evidence together. Workers on other machines need accessible copies of their inputs and a way to return results. The [handoff instructions](_shared/factory.md) describe what travels with each task. The [verification protocol](_shared/verification.md) covers app profiles and evidence storage.

For a local vault, configure [Accio](../accio/README.md) with `accio vault set <path>` and select a topic with `accio topic use <slug>`. Resolve its files with `accio path <artifact>`. Accio commits topic files locally.

## Related skills

- [TDD](tdd/SKILL.md) guides implementation. [Deslop](deslop/SKILL.md) cleans the branch before handoff.
- [PR review](pr-review/SKILL.md) and [stack review](stack-review/SKILL.md) inspect a single PR or a stack. [Review fix](review-fix/SKILL.md) handles findings.
- [Create](create-verification-skill/SKILL.md) or [maintain](maintain-verification-skill/SKILL.md) a reusable verification profile for an app.
- [Skill style](_shared/skill-style.md) describes how to write skills for this repository.

- [code-simplification](code-simplification/SKILL.md) runs only when I ask, in
  its own commits.
- [research](research/SKILL.md), [prototype](prototype/SKILL.md), and
  [domain-modeling](domain-modeling/SKILL.md) answer focused questions.
- [grill-me](grill-me/SKILL.md) stress-tests a plan or idea.
- [how](how/SKILL.md), [why](why/SKILL.md), and [teach](teach/SKILL.md) explain
  how code works and why it was built that way.
- [wayfinder](wayfinder/SKILL.md), [to-spec](to-spec/SKILL.md), and
  [to-tickets](to-tickets/SKILL.md) plan work too large for one session.
- [technical-writing](technical-writing/SKILL.md),
  [unslop](unslop/SKILL.md), and [simple-english](simple-english/SKILL.md) set
  the writing style.
- [thermo-nuclear-code-quality-review](thermo-nuclear-code-quality-review/SKILL.md)
  is a strict maintainability review.
