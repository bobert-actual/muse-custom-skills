# Verify Background Work Status

## Name the proof before the work starts

- Write down the exact artifact, log line or output change that will prove success before launching background, scheduled or long running work.

- Record where that proof will live, such as a file path, a log file or an output directory, and keep the path with the work item.

- Launch long running work as a tracked background run or under a supervisor that reports its terminal result, and never detach it with nohup and walk away.

## Check the artifact, not the report

- Check the artifact itself with `muse.read` or a directory listing before repeating any claim that work was delivered or completed.

- Confirm the artifact exists, is non empty, carries a timestamp from the claimed run and contains the expected content on a spot check.

- Treat a scheduler success state, a worker self report and the absence of an error as no proof on their own, because a run can report success while writing nothing.

- Report missing proof as not delivered, name what was searched and do not reconstruct or rerun the work until partial side effects have been ruled out.

## Check the process is advancing, not merely present

- Read the tail of the process log before reporting it running, and look for the last real progress line and its timestamp.

- Check that an output file, a ledger or a progress marker has advanced since the last check, and treat a static output as a stalled or dead process until proven otherwise.

- Treat an active unit state or a live process entry as no proof on their own, because a dead dependency can leave a process reported running for days.

- Investigate a process whose log shows a missing dependency or a repeated error, and report the cause found in the log instead of the state the launcher claimed.

## Report status with its evidence and time

- State exactly what was checked, such as the artifact read, the log tail or the output timestamp, beside every delivered, running or complete claim.

- Carry a last verified timestamp on every status given about background work, and label unchecked work as unchecked rather than running.

- Separate staged, built, running and verified into distinct labels, and never upgrade a label without the check that earns it.

- Name the vantages or checks that were not done, so the user can tell what a status claim does not settle.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Set an active check cadence for work that will run for hours, sized to the cost of discovering a silent death late.

- Keep one durable status note per long job with its proof path, its last verified time and its terminal result, so any later chat can recheck it without trusting memory.
