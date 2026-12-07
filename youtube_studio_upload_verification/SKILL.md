# Verify YouTube Studio Uploads

## Choose the upload route

- Confirm the signed in channel is the exact channel the post belongs to before uploading, and abort the mirror if the check shows a different or personal channel.

- Use the file chooser route for driver driven Studio uploads in this setup, and do not fall back to direct input into the file field.

- Treat the direct input fallback as a known wedge route here, because it stalled at the Checks step for the full timeout on two uploads while the chooser route landed its upload.

- Carry the exact approved title, description and media file into the upload, and change nothing about them mid upload.

## Read the driver result correctly

- Treat a missing or null URL in the driver output as no evidence either way, because this driver has returned no URL for uploads that were live.

- Label that state published but unverified in the run report, and never report it as failed, missing or live until Studio itself is checked.

- Never re-upload on the strength of a null URL, a driver timeout or an empty public grid, because the first attempt may already be live.

## Verify in Studio itself

- Check the video state in YouTube Studio, in its content list and drafts, searching by the exact title, because Studio is the reliable record for this workflow.

- Treat the public Shorts grid and the channel page as lagging views that can hide a live video, and never use their silence as proof of absence.

- Record one of four states from Studio for each upload, live with its URL, saved as a draft, still processing, or verified absent after a Studio search.

- Reconcile a whole series in Studio before uploading any supposedly missing item, so a census of gaps rests on the one record that does not lag.

## Handle a wedged upload

- Treat an upload stuck at the Checks step or on a processing will begin shortly screen past its timeout as wedged, then check Studio for the item, including drafts, before doing anything else.

- Stop after a wedge instead of looping retries, and report the wedge with the last Studio state you actually observed.

- Leave a wedged draft in place and report it when its delete control cannot be driven, rather than forcing a second upload beside it.

- Report the vantage on every verdict, naming Studio as checked and any surface, such as the public grid, that was not used as evidence.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [YouTube Studio](https://studio.youtube.com/) for uploading the video and for the only verification that settles its state. Carry the exact title and media file in, and read back the content list entry, its draft state and its live URL.

## Alternatives for better results

- Verify a batch of mirrors in one Studio census pass instead of checking each public page separately, so one lagging surface cannot send you re-uploading several live videos.

- Keep a per series ledger of Studio verified URLs as you go, so later runs reconcile against settled facts instead of re-deriving them from driver output.
