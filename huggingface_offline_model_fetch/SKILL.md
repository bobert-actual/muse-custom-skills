# Fetch Hugging Face Models Without an Approval Flood

## Prepare the fetch

- Set `HF_HUB_DISABLE_XET=1` in the environment before any command that can download from Hugging Face, including imports that load a model by name.

- Download the model once in a single contained prefetch step, such as the library snapshot or model load call run on its own, and wait for it to finish before starting the real task.

- Check the local cache size and file completeness after the prefetch, and treat a tiny partial download as a failed fetch rather than a usable model.

- Record the model id, the cache location and the downloaded size in the task notes so a later run can reuse the cache instead of fetching again.

## Run offline

- Set `HF_HUB_OFFLINE=1` for the actual run once the prefetch has completed, so the run reads only the local cache and opens no new downloads.

- Run the task against the cached model and confirm it produces real output before reporting success.

- Keep the Xet disabled setting on any retry, resume or follow up run that touches the same model.

## When a download is blocked

- Stop and report the block after the first failed chunk or approval refusal, and never loop the download so each retry restarts the file and triggers another round of approval prompts.

- Report what landed, what is missing and which single setting or approval would unblock the fetch, then wait for the user.

- Honor a stop order on a flooding download immediately in the chat that owns the work, and do not route around it through another chat or a background retry.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer a model that is already fully cached when the task allows a choice, and verify the cache before promising an offline run.

- Fetch during the setup phase of a task rather than mid run, so a blocked or slow download never stalls work that is already underway.
