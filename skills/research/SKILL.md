---
name: research
description: Answer a research question from primary sources and save a cited note at the supplied location or in the local Accio topic.
---

# Research

Resolve the destination using the [artifact handoff](../_shared/factory.md).
For an Accio topic, run `accio path research --name <subject>.md`. Reuse the
matching note when continuing a question.

Delegate the research to a background worker when available. If you are that
worker, do the research yourself. Pass the question, relevant versions,
repository revision, source constraints, and resolved output location. When
workers have separate filesystems, return the note to the coordinator for
storage.

Check each claim against the source that owns it, such as the project's code,
official documentation, specifications, or first-party APIs. Cite the evidence
and distinguish findings from assumptions and unanswered questions.

Return the cited note and its location. The coordinator reviews it before
committing it with `accio commit -m "add research on <subject>"` when using
Accio. A research note informs the spec and grants no approval.
