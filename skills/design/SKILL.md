---
name: design
description: Plan the technical changes and PRs for an approved spec when the user requests a design.
disable-model-invocation: true
---

# Design

Use this optional skill when the user asks for a technical plan. Explain how to
implement the approved spec and save the plan in `design.md`. Make no
production code changes.

## 1. Check the chosen approach

Read the supplied spec and its approval using the
[artifact handoff](../_shared/factory.md). With Accio, use `accio path investigation`.
Return unresolved product scope to investigation.

Inspect the affected code, persisted data, callers, and external contracts.
Establish how the system works today and where the changes belong. Use the
codebase's own names, cite paths and lines, and label proposed names as new.

## 2. Test the riskiest assumption

Use existing evidence first. If a material assumption remains untested, test it
in a temporary workspace. When delegating, give the worker the question,
pass and fail criteria, and the shared handoff. Keep its code out of production.

Record what the spike tested, the result, and its limits in the artifact
location. With Accio, use `accio path feasibility --name <assumption>.md`.
Cite that file from `design.md`. A pass proves only the tested capability.

If the spike rules out an implementation, choose another within the spec.
If it invalidates the approved scope or constraints, return the evidence to
investigation for a revised spec.

## 3. Work out the implementation

Settle the consequential decisions before execution and leave ordinary coding
details to the implementer. Use a schema or short pseudocode when it clarifies
a mechanism, never a line-by-line script.

- **Changes.** Explain each substantial change, why it is necessary, and how
  it meets the approved requirements. Include enough existing behavior for a
  reader who does not know the system.
- **Mechanics.** Describe transaction boundaries, APIs, workers, jobs,
  dependencies, permissions, failure handling, and recovery where relevant, and
  how the pieces interact.
- **Storage.** Name the tables and fields, their purpose, types or allowed
  values, readers, and writers. Explain relevant defaults, constraints, and
  indexes, and why existing storage cannot meet the need.
- **Existing data.** Separate schema migrations from changes to existing
  records. Establish from evidence which records need a backfill and why the
  forward fix alone does not cover them. Explain interrupted-work recovery and
  material deployment consequences.
- **Verification.** Plan checks against the acceptance criteria, including
  failure cases and migration checks. State what each check establishes and
  what stays unverified.
- **PR stack.** Plan the fewest coherent PRs, the first based on
  the target branch and each later PR on its predecessor. Separate a migration
  only for a concrete review, compatibility, or deployment reason. A separate
  PR does not itself require a separate deployment.

Stay within the approved approach and scope. If the design needs a new
capability or changes a requirement, bring it to the user before continuing
dependent work.

## 4. Present the design

Present the design in chat, in this order. Write short sentences, name the
actor, and explain a technical term when it first matters. Use ASD-STE100 Simplified
Technical English.

1. **Spike result.** Give one line stating what the spike tested and whether
   it passed, or why no spike was needed. Add a limit when omitting it would
   misrepresent the result. A pass is not a separate approval checkpoint, so
   do not pause for one.
2. **Implementation.** For each feature or substantial area of change, explain
   how it works and why it exists. When it helps, walk from the trigger to the
   result and show where the changes occur, in prose or numbered steps, not a
   Mermaid diagram. Every migration, backfill, worker, and other substantial
   addition belongs here.
3. **PR list.** Give a short ordered list mapping the changes above to the
   PR plan. Introduce nothing new. Leave dependency, verification, and
   rollout detail to `design.md` unless it affects a decision the user must
   make now.

The [example report](references/example-report.md) shows this order for a
notification outbox design. The user must be able to understand the proposed
implementation and its material trade-offs from the chat alone. Resolve open
technical choices within the spec. Seek design signoff only if the user requested it.

## 5. Write the handoff

Write `design.md` as supporting material for the builder. Record the
decisions from step 3 in full, with code references and the existing behavior
they depend on. Also include:

- Links from each change to the spec's acceptance criteria.
- The PR plan with stable IDs, scope, dependencies, target and parent branches,
  and the reason for each boundary. Map each PR to the explained changes and
  give each its verification.
- Feasibility results with rerun details, limits, remaining risks, and accepted
  trade-offs. Mark which decisions the user confirmed and which are inferences.

Record the reasons for technical decisions. If a decision changes scope,
return to investigation for approval of the revised spec.

Use the caller's artifact location. With Accio, use `accio path design` and
commit with `accio commit -m "add design"`. Return the design with its spec
reference to the caller.

## When not to use

Use `investigate` for an unsettled approach, `execute` for implementation, or
`to-tickets` to publish tracker issues when requested.
