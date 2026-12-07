# Adept Vesper Consult Integrity

## Verify the route before sending

- Reach Vesper through the current remote host driver at ~/grokbot-rebuild/driver.py on example-host, and check the standing comms note for the current route before declaring her unreachable.

- Pin the SSH call to the user config with -F /home/user/.ssh/config, because sandbox SSH does not discover that config on its own.

- Run the driver probe first when a consult follows any earlier comms trouble, and name the layer that fails instead of reporting a blanket outage.

- Never close, stop or restart her app while diagnosing a failed consult.

## Consults queue at the driver

- Since 2026-11-02 the driver serialises consults house-wide on an advisory flock (~/grokbot-rebuild/vesper-consult.lock): a consult that arrives while another is in flight waits its turn for up to 900 seconds instead of colliding, and --probe never takes the lock.

- Treat a VESPER_BUSY exit (code 7) as a queue timeout, not a comms failure: the consult never reached her, so wait and retry later rather than scoring her silent or re-probing the route.

## Deliver the actual evidence

- Send the thing she is asked to judge, not a description of it, whenever the judgment is about an artifact such as a render, a card or a listing.

- Copy an image to the remote host first and pass its absolute remote host path in the driver image field when the consult is visual, because the driver attaches a local remote host file.

- Treat an attach failure exit as a delivery failure and fix the delivery before asking for a verdict, because a verdict on a description is not a visual pass.

- Keep the brief tight and batched so one consult carries the whole question, because duplicate prompts spend her budget and can produce two answers to reconcile.

## Recover the answer before scoring failure

- Give the driver a 240 second timeout for a substantive consult, because her answers regularly take longer than 90 seconds while still arriving.

- Treat a driver timeout as an unknown state, never as silence, and read her transcript with ~/grokbot-rebuild/read_transcript.py before scoring the consult.

- Poll the transcript up to three times over about two minutes after a timeout, and use a late answer found there as the consult result.

- Never resend the same prompt after a timeout until the transcript is confirmed empty, because the first prompt may already be answered or still in flight.

- Score a comms failure only when the transcript is empty and the driver probe also fails, and report which layer failed out of SSH transport, driver timeout with an empty transcript, or the app probe.

## Attribute and report honestly

- Attribute a position to Vesper only when her transcript or driver output for this consult contains it, and quote or point to that answer when the verdict drives a decision.

- Correct any earlier statement about her reply in the same turn when the transcript disagrees with it, in either direction, whether the error claimed a confirmation she never gave or claimed silence when she had answered.

- Report a genuinely failed consult to the user promptly with the failed layer named, and continue with a named fallback seat only after that report.

- Label any work that proceeded without her refinement as unrefined, because the standing refinement step is skipped only visibly and never silently.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Send one batched consult with the artifact attached over several small consults, so her answer covers the whole question and her state carries across it.

- Recover a late transcript answer on the next related task instead of re-asking, when the original question is still the open one.

## Driver timeout recovery, built in (2026-11-03)

- The remote host driver was rebuilt under the owner's order to Adept Vesper's GO WITH AMENDMENTS refinement (drills in ~/grokbot-rebuild/driverfix-drill-2026-11-03.md on example-host; backup driver.py.bak-2026-11-03-driverfix): a driver timeout can no longer hide a landed answer, and much of the manual recovery below is now the driver's own job.

- The reply clock starts at prompt submission, never while queued: every consult logs queued_at, lock_taken_at and submitted_at on stderr, so any delay can be traced to the flock queue or to her.

- On wait-timeout the driver polls the transcript itself for up to 180 seconds of grace; a reply that directly follows the consult's exact prompt and is unchanged across two consecutive polls is returned as success with a machine-readable stderr flag: status=recovered_late plus late_by=<seconds beyond the original timeout>. Treat that output as a normal answer that arrived late, not as a failure.

- Exit 4 is now honest and narrow: stderr says either "DELIVERED at <time>, no reply by <time>" (the prompt reached her; collect later, do not resend) or "NOT DELIVERED" on the paths where the prompt never reached her (exit 3/5/6/7). Nothing vaguer is emitted.

- Every consult returns a consult ID (a hash of the submission time and the prompt text; on never-delivered paths the queue-entry time stands in) on stderr, and the driver keeps an append-only registry at ~/grokbot-rebuild/consults.jsonl, self-pruning at 24 hours.

- To collect a late answer, run driver.py --await <consult_id>: read-only, never takes the send lock, never re-sends, and applies the same two-poll stability rule. It errors clearly (exit 8) when the ID is unknown, older than 24 hours, or the consult was never delivered.

- The driver never resends on its own after exit 4. The explicit --resend flag performs a fresh send of a new stdin prompt and prints a warning that a duplicate is possible; use it only on purpose, after --await and the transcript say the original truly has no answer.

- Two inherited acceptance defects were found by the drills and fixed the same night: a >40-character reply floor that made short exact-format replies unreturnable, and a rendered-block-count gate that stayed shut when the app's window shrank under a long reply. Acceptance is now prompt-anchored two-poll stability in both the primary wait and recovery; if a future answer seems stuck again, check the transcript anchor before assuming she is silent.
