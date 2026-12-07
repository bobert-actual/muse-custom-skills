# Servitor Council Poll Integrity

## Verify the packet before launching seats

- Write the full prompt packet to a durable file in the project or council workspace before launching any seat, and never launch from a temporary path or an inline string that can slip empty.

- Read the packet back and check its length and opening lines before the first launch, and treat an empty or truncated packet as a launch defect to fix before any seat runs.

- Confirm each launched seat received the same packet, by run output, driver log or a receipt check, within the first minute, and relaunch any seat that got an empty prompt before polling continues.

## Capture each answer to durable storage

- Write each seat answer to its own named file in durable workspace storage as soon as it arrives, and never hold the only copy in temporary files, terminal scrollback or chat context.

- Name each answer file with the seat and the poll round so a later synthesis can trace every claim to one seat and one run.

- Close any browser tab or driver session a seat used in a cleanup step that runs even when the seat errors, so orphaned sessions never slow the next poll.

## Verify receipts before synthesis

- Check each seat output for a real answer, and treat output that only echoes the prompt, shows a landing page or stops before the reply renders as no answer, then retry that seat once.

- Confirm a seat actually submitted its prompt before counting it silent, because a driver can fail to submit while looking idle.

- Build a receipt list before synthesizing that names the seats that answered, the seats that failed and the seats still pending, and synthesize only from the answered set.

## Attribute and report honestly

- Attribute every position in the synthesis to the seat whose durable answer file contains it, and recheck the byline against the files before reporting.

- Name missing seats plainly in the synthesis, and never invent, paraphrase or borrow an opinion for a seat that did not answer.

- Report a poll whose answers were lost or whose seats were mislaunched as a plumbing failure with the cause, then rerun it, instead of presenting partial results as a completed council.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Poll a smaller set of seats with verified receipts over a full roster with unverified launches when time is short, and say which seats were skipped.

- Keep one durable poll folder per question, with the packet, the per seat answers and the synthesis together, so a disputed attribution can be settled from the files instead of from memory.
