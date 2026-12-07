# Install Hermes Sub-Bots Without Locking Them Out

## Audit every path before locking anything

- Walk each path the bot must traverse at runtime, from the parent home directory down to the inbox, config and credential files, and record the owner, group and mode at every level.

- Treat a correct mode on the leaf directory as no proof when a parent directory blocks traversal, because a mode 700 home owned by another user strands a feeder inbox that looks correct in isolation.

- Place feeder inboxes and other cross user drop paths outside a private home directory, in a service owned location the writing user and the reading bot can both reach.

- Check whether any directory the runtime scans for live code, such as a plugins directory, also holds a backup copy, and move backups outside scanned directories before the first start.

## Lock files the runtime can still read

- Set credential and config files the bot reads at runtime to owner root, group set to the bot own group, and mode 640 before applying any immutable lock.

- Never lock a credential or config file at root and root with mode 600, because the bot then cannot read its own key or parse its own config while the gateway still reports itself running.

- Re-check ownership and mode after the runtime rewrites a config during startup, because a rewrite can tighten a file back to root only access and a lock applied afterwards freezes the broken state in place.

- Apply immutable locks only after a read test run as the bot own user succeeds against the exact files being locked.

- Re-run the installer idempotence check before a second install pass, and stop when a locked file from the first pass blocks the second instead of forcing the pass through.

## Prove the feeder end to end

- Send one harmless test packet through the real feeder after install and confirm the bot side count increases, rather than trusting the writer side exit code.

- Compare the packet count on both sides before switching a feeder path, and refuse the switch when the counts differ because a tick may be in flight.

- Confirm the feeder timer is still active after any path move, and trigger one run and check for a fresh heartbeat in the new inbox before calling the move done.

- Keep the old feeder tree untouched as a fallback until the new path has delivered live packets.

## Assert the posture after restart

- Restart the gateway and read its journal for config parse errors across at least one full poll interval, because a bot that cannot parse its config runs posture blind while looking active.

- Run a one shot probe as the bot and assert the exact declared toolset, the disabled toolsets, the model and the fallback setting against the install spec, naming any drift instead of accepting a live answer as proof.

- Confirm credential access with a harmless authenticated read from the bot own seat, and report the result without recording the credential value.

- Report the install as verified only when the journal is clean, the probe matches the spec and the feeder test packet has landed, and label anything short of that as staged or blocked with the failing check named.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Build the path, owner and mode audit into the installer itself so the next sub-bot inherits the checks instead of rediscovering them through failed probes.

- Grade a new sub-bot install with a short probe series that separates file access, config parsing, feeder delivery and toolset posture, so one failure never masks the next.
