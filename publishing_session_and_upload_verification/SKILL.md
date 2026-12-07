# Publishing Session and Upload Verification

## Check the session before any work

- Open the exact surface the job needs before starting its real work, such as the account home, the Studio channel page or the Page view.

- Treat a sign in page, a signed out header or a missing account surface as a lapsed session, not as a finished result.

- Treat a surface that loads signed in but shows a different brand account or channel as a wrong account state, not as a sign in failure, because the repair steps differ.

- Start every job that shares a Chrome profile with an identity check, even when the previous job ended on the right account, because a job for another brand may have flipped the identity since then.

## Repair the session in the profile the job drives

- Try the routes in order and stop at the first one that holds: the existing session in the managed browser, the saved login for that site, then the user own browser through the tunnel when that profile is the signed in one.

- Switch to the intended Google account using the account switcher inside the same browser profile and the same debug window the job itself drives, and do not count a switch made in a different profile or window.

- Complete a challenge the user has already authorized when the flow offers one inside the same sign in attempt.

- Stop at any step that needs the user device, a code sent to the user or the user own approval, and name that step as the blocker instead of retrying around it.

- Keep credential values out of the report, the job state and any notes, and say only which route was tried and what the flow asked for next.

## Verify the account before publishing

- Reload the surface the job needs after any repair or switch, and confirm it loads as the exact intended account and channel before uploading, posting or mirroring anything.

- Abort a run only after a switch attempt inside the correct profile has failed or hit a user only step, and never upload to the account that happens to be active.

- Carry the verified account name and the time it was verified into the run report, so the next run knows the identity was proven rather than assumed.

- Stage the media and text for any item that could not be published, list it as owed with its intended channel, and never present a job that stopped at a sign in page as a quiet run, a partial success or a done run.

## Prepare the media file at the driver boundary

- Resolve every media path to an absolute path before the driver connects to the browser, because a browser resolves a relative path against its own working directory and not against the job folder.

- Check the resolved file exists and is larger than a trivial size before connecting, and refuse a missing or tiny file at that point instead of letting the platform dialog report it as too small.

- Carry that same absolute path through staging, hashing and the publish call, and recheck it whenever a file is restaged or remuxed so a fresh copy is not silently replaced by an identical older one.

## Prove the upload before the commit click

- Arm a watch on the upload and network traffic before pressing Share, Post or the equivalent commit control, so the evidence gathering starts before the action it must judge.

- Wait for positive upload completion proof before or at the commit step, such as finished upload requests and a successful configure or create response from the platform.

- Treat a composer or dialog closing as no proof on its own, because a share can close the composer while nothing was created on the server when the background upload never completed.

- Keep the tab open and keep watching for the full proof window when no upload traffic appears, and name that outcome share-upload-not-seen instead of guessing a cause from the closed dialog.

## Recover a stalled background upload by reloading the page

- Treat a background tab that shows no upload progress, no console errors and no pending network as stalled on visibility, not as a failed upload, because a hidden tab pauses the animation frames the page needs to advance.

- Check `document.visibilityState` in the next evaluate and record a hidden value beside the vantage, so the stall is diagnosed as a visibility stall before any recovery is tried.

- Reload the page as a fresh document in the same background tab and watch again for upload traffic, because a fresh document renders regardless of visibility.

- Check the platform, including drafts, before re-attempting after a reload, so a reload never duplicates a post that already landed.

- Restage the media from its absolute path and re-attempt the upload once after the reload when no upload traffic appeared, and record the outcome as UNKNOWN with its named stage if no upload traffic appears again instead of looping retries.

- Never raise, focus or bring the window to the front to unstick an upload, because the browser window manners keep every tab in the background and never raise a Chrome window on the user machines.

- Treat a raised window that works as diagnosis only, because it proves the stall was visibility related and does not make raising the recovery method.

## Classify every driver outcome the same way

- Record exactly one outcome for every social driver run: PUBLISHED with platform proof, FAILED with a named stage, or UNKNOWN when the commit was pressed but no creation proof was seen.

- Never report PUBLISHED from a closed dialog, a driver exit code or the absence of an error, and never upgrade UNKNOWN because a retry would be convenient.

- Let an UNKNOWN outcome block every dependent step, including mirrors to other platforms, state files advancing and the item being marked done, until its real state is settled.

- Verify absence before any repost after an UNKNOWN outcome, by checking the platform itself in a separate view and matching the item by its caption or title, because a grid or profile view alone can lag or miss a recent post.

- Record a permalink only when the post it points to matches the caption or title of the item just published, because a driver can return the link of an earlier post that happens to be prominent in the same view.

- Run a driver in dry run mode where it offers one, stopping one step before the commit click, whenever a path, staging or proof change needs testing without risking a duplicate post.

## Upload and verify in YouTube Studio

- Use the file chooser route for driver driven Studio uploads in this setup, and do not fall back to direct input into the file field, which stalled at the Checks step for the full timeout while the chooser route landed its upload.

- Carry the exact approved title, description and media file into the upload, and change nothing about them mid upload.

- Treat a missing or null URL in the driver output as no evidence either way, because this driver has returned no URL for uploads that were live, and record that outcome as UNKNOWN pending the Studio census below, not as PUBLISHED, so it blocks dependent steps like any other UNKNOWN until the census settles it.

- Check the video state in YouTube Studio, in its content list and drafts, searching by the exact title, and record one of four states for each upload: live with its URL, saved as a draft, still processing, or verified absent after a Studio search.

- Treat the public Shorts grid and the channel page as lagging views that can hide a live video, and never use their silence, a driver timeout or a null URL as proof of absence or as grounds to re-upload.

- Treat an upload stuck at the Checks step or on a processing screen past its timeout as wedged, check Studio including drafts before doing anything else, stop instead of looping retries, and leave a wedged draft in place when its delete control cannot be driven.

- Report the vantage on every verdict, naming Studio as checked and any surface that was not used as evidence.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [YouTube Studio](https://studio.youtube.com/) for the channel identity check and for the only verification that settles an upload state. Carry the intended channel name and the exact title in, and read back the channel shown and the content list entry, its draft state and its live URL.

## Alternatives for better results

- Clear a batch of owed uploads for one brand after a single verified switch instead of switching identity again for each item.

- Verify a batch of mirrors in one Studio census pass instead of checking each public page separately, so one lagging surface cannot send you re-uploading several live videos.

- Add a lightweight session check ahead of a session dependent job heavy work when the platform supports one, so a lapsed session surfaces early instead of after the run budget is spent.
