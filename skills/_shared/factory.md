# Artifacts and worker handoffs

Choose storage in this order:

1. Use the artifact locations the caller supplies.
2. For a configured local Accio vault, select the matching topic or start one with `accio topic use <slug>`. Resolve paths with `accio path` and save topic changes with `accio commit`.
3. Otherwise create a writable run directory outside the application checkout.

Tell the caller where the artifacts live. Transfer files when workers have separate filesystems. A path on the coordinator's machine only works for workers that can read it.

Before delegation, identify the application repository and full commit SHA. Give each worker its task, that revision, applicable repository instructions, and the relevant skills and referenced files. Supply their contents or accessible copies pinned to the same skills revision. Include the evidence destination and how to return results. Resolve skill links relative to the installed bundle. If a worker cannot read a required input, provide it before relying on the result.

Once the user approves the complete spec, save those exact contents with the approval in the run record. Identify that version with a content digest or an immutable artifact reference. Give builders and verifiers the same approved text and version. A changed spec needs its own version and approval. For repairs and verification, pass the delivered head SHA. Before publication, match it to the PR head.
