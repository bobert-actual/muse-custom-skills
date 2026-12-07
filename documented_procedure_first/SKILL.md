# Documented Procedure First

## Find the recorded procedure before acting

- Search `MEMORY.md`, `AGENTS.md`, `TOOLS.md` and the project workspace for the operation by its exact names, hosts, services and file paths before drafting any script, command sequence or instructions for the user.

- Treat a dated entry that says a mechanism was proven, verified or corrected by the user as the standing procedure, and quote its key constraints back in your working plan before you start.

- Stop and reconcile when two recorded entries conflict, naming the newer dated entry as governing and the older one as superseded instead of blending them into a new procedure.

- Say plainly that no recorded procedure was found when the search comes up empty, and only then design a new one.

## Check the preconditions the record names

- Verify every precondition the recorded procedure names, such as ownership, permissions, service state or the correct host, with a harmless read before the first changing step.

- Never hand the user a step the record assigns to you, such as running a script, supplying a password or using elevated access, and never rebuild a recorded workaround the user already corrected.

- Batch the whole recorded procedure into one complete plan before starting, so the user is not asked to approve or run fragments of a method that already exists in full.

## Follow it, then verify at the recorded endpoint

- Execute the recorded steps in their recorded order, and log any forced deviation with its reason before continuing rather than silently improvising around it.

- Verify success by the exact check the record names, such as a version string, a probe result or a live service answer, and report that check rather than the fact that the steps ran.

- Write a correction back to the same memory or project file in the same pass when the procedure proves wrong, dated and with the evidence, so the next run inherits the fix instead of the error.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Search by the failure the procedure was written to prevent as well as by the operation name, because durable lessons are often filed under the incident rather than the task.

- Prefer the project workspace copy of a procedure over a general memory entry when both exist, because the project copy carries the local paths and versions the general entry omits.
