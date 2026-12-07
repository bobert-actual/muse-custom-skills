# Diagnose Live Systems by the Decisive Record

## Name and quote the decisive record before any diagnosis

- Name the primary record that decides the question before you state any diagnosis or prescribe any remedy, such as a registry value, a storage listing, terminal output, a live API answer, an engine log or a served config file.

- Quote the deciding lines from that record in your working plan, with the source path or endpoint beside each quote, so a later reader can check the claim without trusting your memory.

- Tag every claim by how it was established, using VERIFIED for a quoted primary record, INFERRED for a reasoned step from a verified fact, and RECALLED for memory with no record behind it.

- State no remedy that touches auth, accounts or deletions from a theory step, and give the user no action wording for such a step until its decisive record is quoted.

- Treat a config declaration as a claim, not as proof of served behavior, and read the server side evidence that shows what is actually served before you claim a window, an engine or a fence state.

## Read terminal results and hold on ambiguity

- Read a process result from its terminal output only, and treat a mid run snapshot as progress, never as a verdict.

- State every result as expected against observed, including booleans, so the comparison is visible in the report.

- Write a parser or check against a captured real sample of the output it parses, and include a negative control that shows what a non match looks like.

- Hold on an ambiguous parse result, with no rollback, no action and no verdict, and let automated recovery fire only on a definite failure.

## Launch from the tool's own recipe and run remote work as a file

- Take launch parameters from the tool's own help or source before launching any tool or harness, never from notes or memory paraphrase.

- Run a smoke pass first, then save the exact working invocation as a recipe file for reuse.

- Send anything beyond a short read only probe to a remote host as a script file run under an explicit interpreter, and never send a heredoc over SSH.

- Confirm the login shell of the remote host before you write the script, because fish and zsh do not share bash syntax.

## Run the tripwire before asking the user to act

- Run a two minute self check against the gate, the terminal read, the launch recipe, the script file rule and the parser rule before you send any message that asks the user to act on a live system.

- Wait for a council read or a decisive record when any tripwire item fails, and do not send the message until the failing item is settled.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Re-read the decisive record after any reboot, reinstall or config change before reusing an earlier verdict, because the record that decided it may have changed.

- Prefer a live API answer or a log line over a dashboard summary when both exist, because the summary can lag the thing it describes.

- Keep one durable incident note per live system fault with the decisive record quoted, so the next run starts from the record instead of re-deriving it.
