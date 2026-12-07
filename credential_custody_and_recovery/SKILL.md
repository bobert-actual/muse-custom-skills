# Keep Agent-Held Credentials Usable After a Host Fails

## Classify the credential first

- State whether the credential is re-mintable through the service own flow or irreplaceable without the lost host, and record that answer beside the credential before you store it.

- Treat a credential that lives only in a signed-in browser profile as host-bound access, not as a portable credential, and do not apply the second-copy rule to it.

- Treat Mattermost bot tokens as sole-sited by the owner order, and do not copy them to a second host.

- Treat any other credential the owner ordered sole-sited the same way, and record the order beside the credential instead of copying it.

## Keep a second copy for irreplaceable file tokens

- Store an irreplaceable file-stored token in two places on two different hosts, and call a token stored in only one place unfinished work.

- Place the second copy as a file inside the tree the remote host nightly restic backup already copies to the laptop-host, so the existing encrypted restic repository on the laptop-host holds it.

- Check that the file sits inside that backed-up tree and that the laptop-host restic repository holds it, before you call the token stored, and create the missing copy in the same turn when only one exists.

- Do not require a second copy as prevention for a re-mintable token, and record its re-mint path instead.

- Recover the second copy by a restic restore from the laptop-host repository using the same backup credentials the remote host backup already uses, and test the restored value live against that service before using it for real work.

- Keep the value itself out of chat, job state, memory notes and run reports.

## Recover from a lost sole copy

- Treat a credential with no second copy and no recorded re-mint path as lost while its host is down, and say so plainly instead of retrying the dead host.

- Re-mint a re-mintable value through the service own flow, and test the new value live against that service before using it for real work.

- Restore an irreplaceable value from the laptop-host restic repository, and test the restored value live before using it for real work.

- Record the new value location and the new expiry in the same turn, and store a second copy only when the classification calls for one.

- List the work that depended on the lost credential as owed with its intended destination, and never present it as done while the credential is missing.

## Retire copies cleanly

- Delete superseded copies once the current value is stored as its classification requires, so an old value cannot be picked up by mistake.

- Keep exactly one restic-backed backup of the current irreplaceable value, and treat an extra backup copy outside the restic repository as clutter to remove.

- Delete every copy, including the restic-backed backup, when the user asks to forget a credential.

- Record the expiry date beside each location, and renew the credential before it lapses instead of after a job fails on it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer the service secure connection flow when one exists, so no file copy of the credential is needed at all.

- Prefer a long-lived token with a recorded expiry over a short-lived one that must be re-minted under pressure.

- Write the recovery path beside the location record, so a later agent follows it instead of re-deriving it.
