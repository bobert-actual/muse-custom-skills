# Repair a Web Session Before Scheduled Work

## Check the session first

- Open the exact surface the job needs before starting its real work, such as the account home, the Studio channel page or the Page view.

- Treat a sign in page, a signed out header or a missing account surface as a lapsed session, not as a finished result.

- Check which account the surface shows whenever it does load, because a live session for the wrong account does not count as ready.

## Attempt the sign in routes

- Try the routes in order and stop at the first one that holds: the existing session in the managed browser, the saved login for that site, then the user's own browser through the tunnel when that profile is the signed in one.

- Complete a challenge the user has already authorized when the flow offers one inside the same sign in attempt.

- Stop at any step that needs the user's device, a code sent to the user or the user's own approval, and name that step as the blocker instead of retrying around it.

- Keep credential values out of the report, the job state and any notes, and say only which route was tried and what the flow asked for next.

## Verify the repair

- Reload the surface the job needs and confirm it loads as the intended account or channel before any real work starts.

- Run the job only after that check passes, and carry the verified account name into the job's normal pre-publish or pre-action account check.

- Record when the session was verified and which route restored it, so the next run starts from that fact instead of retesting every route.

## Report a real blocker

- Report a session as blocked only after every available route has been tried or ruled out, and name the exact user only step that remains.

- Say what work is parked behind the blocker and what carries forward, so a parked queue is never mistaken for a completed run.

- Never present a job that stopped at a sign in page as a quiet run, a partial success or a done run.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Add a lightweight session check ahead of a session dependent job's heavy work when the platform supports one, so a lapsed session surfaces early instead of after the run's budget is spent.

- Prefer the route that already holds the sign in over reauthenticating a fresh browser profile, because a fresh profile is the route most likely to trigger a verification challenge.
