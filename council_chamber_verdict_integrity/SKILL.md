# Council Chamber Verdict Integrity

## Post the packet as a complete delivery

- Post the full packet text in the council chamber, because a pointer to another thread is not a delivery.

- Record the post id of the packet you posted, because every later check, acknowledgement and ping quotes that exact id.

- Treat a verdict as a plain report of what was checked and concluded, and route anything that needs doing through the user or a new packet from you.

## Start the verdict check when the wait starts

- Run the first verdict check at wait start, not only when the user asks for a status update.

- Cover top level posts and thread replies on the awaited packet post and on any ping post, because a verdict can land as a reply on your own packet.

- Check for the awaited post by its exact post id with the filtering done server side on the remote host, and read only that single post into context.

- Never bulk read the whole chamber into context while awaiting one verdict, and never use a keyword grep with a head cut as a verdict check.

## Poll and ping on the 90 second clock

- Poll again at 90 seconds after posting when no acknowledgement or verdict has landed, because an answer can arrive in under 90 seconds while no check is running.

- Ping for the answer in the chamber after more than 90 seconds of waiting, quoting the post id you are waiting on.

- Treat an acknowledgement as resetting the 90 second clock, and treat a ping as a nudge rather than an escalation.

- Keep polling at that cadence until the verdict lands or the user stops the wait, and record each check against the chamber read watermark at ~/workspace/tools/cog/chamber-watermark.txt.

## Report council status only after a sweep

- Sweep the chamber without keyword filtering before reporting any council status to the user, covering the awaited packet and its thread replies.

- Report a verdict as missing only when the sweep shows no matching post and no matching thread reply for the quoted packet id.

- Name the exact post ids you checked and whether thread replies were included, so the user can see what the status rests on.

- Correct a missing verdict report in the same turn when a later sweep finds the verdict was already posted, and name the post id where it landed.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Quote the packet post id in every ping and status report instead of describing the packet by topic, because topic searches miss thread replies and similarly worded posts.

- Ask the user to relay a verdict directly only after the id based sweep and the thread reply check have both run, because a relay should break a proven deadlock rather than replace the check.
