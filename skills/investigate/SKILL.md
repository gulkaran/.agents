---
name: investigate
description: Research a feature or bug, test open questions, and prepare one complete specification for approval.
disable-model-invocation: true
---

# Investigate

Start with the user's request or the brief supplied by factory. Produce a spec
that a builder can implement and an independent verifier can check. Keep
production code untouched during investigation.

## 1. Gather evidence

Use the [artifact and worker handoff](../_shared/factory.md). Delegate independent
questions in parallel when workers are available. Give each worker the brief,
repository revision, relevant instructions, and a distinct question and output
location. If delegation is unavailable, do the research directly.

- Ask a codebase researcher to trace current behavior through the affected
  callers, persisted data, and external contracts. For a bug, reproduce one
  failure and distinguish its cause from remaining hypotheses.
- When the answer depends on an external system, give a web researcher the
  project's dependency versions. Follow [research](../research/SKILL.md) to
  check official docs, source, or specifications. Cite the relevant URLs.
- Check the findings against their sources. Cite code at the investigated
  revision and resolve conflicting claims before relying on them.

## 2. Test questions that evidence can settle

For each material question the research leaves open, define the observation
that would distinguish the choices. Run the smallest experiment that produces
it. Use a temporary checkout or scratch directory, disposable data, and the
relevant dependency versions. Keep the experiment out of the application PR.

Record the question, steps, observed result, limits, and recommendation. If
the environment prevents a test, explain what remains unknown and how that
affects the proposed scope. Reuse existing evidence when it settles the choice.

## 3. Resolve product decisions

Ask only about remaining choices that affect what the user receives. Group
independent questions and explain the consequence of each option. For example,
a retry experiment can show whether input survives a network error. The user
can decide how long to retain a draft after leaving the page.

Use the answers to update the spec. Recheck affected assumptions. Leave
implementation choices within those constraints to the builder.

## 4. Approve the complete spec

Present the full spec or a copy the user can read. Include the problem and
current behavior, agreed outcome, scope and exclusions, approach, constraints,
and material trade-offs. Give each observable acceptance criterion a stable ID.
Describe how to check it at the application's entry point. Include relevant
failure cases, behavior to preserve, evidence, and known limits.

Ask once for approval of this complete version. Answers to product questions
alone do not grant approval. If the user requests changes, revise the full spec
and present that version. Honor an explicit approval already given for the exact
spec. A later scope change requires approval of the revised spec.

Keep the approved text and its version together using the shared handoff. With
Accio, use `accio path investigation` for the spec and commit the topic after
approval. Return the exact spec and approval reference to factory or to the
standalone caller. Design is available when the user asks for a technical plan.
