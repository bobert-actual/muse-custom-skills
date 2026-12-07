# Watch Coverage Integrity

## Enumerate the coverage before scanning

- List every source, feed, page and listing set the watch claims to cover before the first scan runs, and store that list with the watch state.

- Count the expected total wherever a source exposes one, such as a saved listings count, a result count or a page count, and record the count next to the source name.

- Page, scroll or cursor through each source until the collected count matches the expected total or the source itself reports exhaustion, and never treat a first page as the whole set.

- Keep the per run state small and per hunt, with hot indexes the worker actually rereads, instead of one monolith state file that grows until runs die reading it.

## Prove each source is alive

- Run a cheap canary check against each source at the start of the run, using a query or item known to exist, and record pass or fail per source.

- Open a circuit breaker on a source that fails its canary, skip it for that run, and carry it in the report as blind rather than scanning it hopefully.

- Treat a scan that returns zero items from every source as a failure state to investigate, not as a quiet result, and check the enumeration path itself before reporting nothing found.

- Smoke test the enumeration counts after any change to a source, a path, a mount or an account, and compare the counts against the last healthy run.

## Gate stale and duplicate results

- Stamp every candidate with when the source says it was listed or changed, and never present an index only entry or an entry older than the watch freshness limit as new.

- Apply the deterministic fit gates, such as distance, price ceiling and required features, before any subjective or servitor deal check runs on a candidate.

- Record each reported item under a stable dedupe key in an append only key file, and check new candidates against the full key history before alerting.

- Deliver one alert per item per event across all delivery surfaces, and hold repeat deliveries of the same item in the same window as a defect to fix, not as emphasis.

## Report the coverage with the finds

- Open every report with a coverage manifest that names each source as covered, blind or index only for that run.

- State plainly when a run is blind on a source, and never describe a blind or partial run as quiet, complete or no change.

- Report the counts that prove coverage, such as expected total, collected total, candidates gated out and new items delivered, beside the finds themselves.

- Log the manifest and counts to a durable coverage log with `muse.write` or the watch own state files, so the next run and any later audit can compare coverage across runs.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Split a growing watch into per hunt jobs with a separate periodic maintenance job that runs the canaries, audits coverage and prunes state, instead of enlarging one job body.

- Run a baseline pass after any rebuild and confirm dedupe holds, so no already known item is re-reported as new, before trusting the first real alert.
