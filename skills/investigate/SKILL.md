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

Start 3 to 5 research workers before choosing an approach or asking the user
to make a product decision. Start with three. Add a fourth or fifth when
there is a distinct question to answer. Use either role more than once:

- [codebase-research](agents/codebase-research.toml) traces behavior in the repository.
- [web-research](agents/web-research.toml) checks external claims against primary sources.

Use GPT-6 Luna (`gpt-6-luna`) with medium reasoning for every worker. If the
runtime takes a prompt instead of a named role, pass the role's instructions
and set its model and effort explicitly.

Use the [worker handoff](../_shared/factory.md). Give each worker one question
and a short "don't go there" list naming the other workers' topics. For example,
one worker can trace the write path, another can check retry tests, and a third
can check the database's documented concurrency guarantees.

Assign each worker its own Markdown file. For an Accio topic, resolve each path
with `accio path research --name <question-slug>.md`. With another artifact
location, use its `research/` directory. If workers have separate filesystems,
collect their notes and save them at the assigned paths.

Run workers in parallel as capacity allows. Read all assigned notes and check
the evidence before proceeding. Retry a failed assignment. If the required
workers or model remain unavailable, report the blocker before making decisions.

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
