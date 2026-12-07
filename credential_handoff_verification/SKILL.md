# Verify Credentials Before Handoff

## Authenticate before you hand it over

- Test the exact credential you are about to deliver against the live service, from the same value and the same file the user will use, before telling the user it works.

- Treat a deploying chat summary, a setup note or an earlier token check as a claim to verify, never as proof that the credential in hand still authenticates.

- Accept only a real authentication result as proof, such as a successful login or a token endpoint returning success for that service.

- Reset or regenerate the credential and retest when the live check fails, and hand over only the value that just passed.

## Name the kind of credential

- State plainly whether the value is a login password, an API token or another secret, because the kinds are not interchangeable at a login form.

- Store each kind in its own clearly named place, and never let a token and a password for the same service share one ambiguous credential file.

- Keep the value itself out of chat summaries, job state and memory notes, and record only where it is stored and when it was last verified.

## Stop a failure from becoming a lockout

- Count your own failed authentication attempts, because repeated failures against a rate limited login can lock the account even for the correct credential.

- Check the service lockout or failed login counters first when the user reports a correct looking credential being refused, before blaming a stale file or the user copy.

- Clear the failed login counters through the service own mechanism when a lockout is confirmed, then have the user retry once with the verified value.

## Deliver and clean up

- Deliver one verified credential per service, and delete superseded bootstrap copies once the user has set their own and yours has passed its live check.

- Report the handoff with its vantage, naming the live check you ran, the time it passed and any surface you did not test.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Have the user set their own password during a guided first login whenever the service allows it, so no generated bootstrap credential needs a handoff at all.

- Verify a batch of service credentials in one pass right after a deployment, while the deploying context is fresh, instead of discovering a dead one when the user first needs it.
