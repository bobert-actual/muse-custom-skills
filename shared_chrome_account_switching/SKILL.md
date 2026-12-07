# Switch Accounts in a Shared Chrome Profile

## Recognise a wrong account state

- Treat a surface that loads signed in but shows a different brand account or channel as a wrong account state, not as a sign in failure.

- Expect this state whenever two brand accounts share one Chrome profile, because the active identity in that profile follows whichever account was used last.

- Start every job that shares the profile with an identity check, even when the previous job ended on the right account, because a job for the other brand may have flipped the identity since then.

## Switch inside the same profile

- Switch to the intended Google account using the account switcher inside the same browser profile and the same debug window the job itself drives.

- Do not count a switch made in a different Chrome profile or a different browser window, because the profile the job drives keeps its old active identity.

- Reload the surface the job needs after switching, such as the Studio channel page, and wait for it to load under the new identity before judging the result.

- Stop at any step that needs the user, such as a code or a device approval, and name that step as the blocker instead of retrying around it.

## Verify before any work

- Confirm the reloaded surface shows the exact intended account and channel before uploading, posting or mirroring anything.

- Abort the run only after a switch attempt inside the correct profile has failed or hit a user only step, and never upload to the account that happens to be active.

- Carry the verified account name into the run report, so the next run knows the identity was proven rather than assumed.

## Stage and report what is owed

- Stage the media and text for any item that could not be published, and list it as an owed mirror with its intended channel.

- Report which profile was driven, which account was found active, whether a switch was attempted and what the reload showed.

- Never describe a wrong account abort as a sign in failure, because the repair for a signed out session and the repair for a flipped identity are different steps.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [YouTube Studio](https://studio.youtube.com/) for the channel identity check that settles which brand account is active. Carry the intended channel name into the check and read back the channel the reloaded Studio page actually shows.

## Alternatives for better results

- Clear a batch of owed uploads for one brand after a single verified switch instead of switching identity again for each item.

- Apply the same switch first gate to every job family that shares the profile in the same pass, so a fix written into one set of jobs does not leave its sibling jobs aborting on the old behaviour.
