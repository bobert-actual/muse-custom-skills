# Verify a Handoff on the User Path

## Map the user path before verifying

- Write down the exact path the user will take, from their device or app through every relay, proxy, login and service to the final action.

- Name the action that proves the path works, such as a click that navigates, a form submit that reaches its handler, a client that receives an address and loads a page, or a tile that shows a live frame.

- List the coupled pieces a restart or rebuild can silently drop, such as a sidecar proxy, a mount, a restream or a second service the visible page depends on.

## Exercise the action, not the container

- Perform the proving action itself in a running instance, and confirm the visible result changed as the user would expect.

- Treat a page loading, a file parsing, a service answering its own traffic and a data or syntax check passing as partial proof only, because none of them shows the user action works.

- Test through the same relay, door or network hop the user uses, with a real client role where the path serves clients, and not only from the host that runs the service.

- Use a harmless or intentionally invalid input for a state changing test, so the handler is exercised without creating a real record, booking or post.

## Recheck coupled pieces after any restart

- Recheck every coupled piece named in the map after a restart, reboot or rebuild of any one of them, and not only the piece that was restarted.

- Confirm each dependent view or action answers again, such as stills loading after their source service restarts, before reporting the stack healthy.

- Record any coupled piece that cannot be rechecked as untested, and keep the handoff open on that point.

## Report the vantage and the gaps

- State which vantages were exercised, which action was performed on each and what result was seen.

- Name every vantage and action that was not tested, in the same report that carries any working or verified claim.

- Label the work built, staged or partially verified until the user path action has been exercised, and do not upgrade the label on host side proof alone.

- Treat a user report that contradicts a verification as evidence about the user vantage, then reconcile the two paths instead of averaging them into a general claim that it works.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Reproduce the user path on the closest available replica when the user device itself cannot be driven, and say plainly how the replica differs from the real vantage.

- Ask the user for one targeted check at their screen only for the step no replica can cover, and name that single step instead of handing back a general request to test it.
