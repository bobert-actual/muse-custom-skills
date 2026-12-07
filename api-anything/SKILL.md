# api-anything — websites as agent-callable APIs for house read work

Filed as a house tool 2026-11-22 at the owner's order, after a full read audit (CLEAN with conditions) and a sandbox trial (partial pass — see the trial record). Upstream: github.com/goodnight000/api-anything (MIT), v0.5.0. It learns a website's own internal API requests and replays them over plain HTTP as operations, instead of driving a browser through the DOM; learned operations are exposed over MCP (10 tools).

## Tool home and invocation

- Tool home: `~/workspace/tools/api-anything/` (audited clone + built `dist/`; do not re-clone, update or rebuild it without a fresh audit pass on the diff).
- MCP server (house route): `node ~/workspace/tools/api-anything/dist/cli.js mcp` over stdio, ALWAYS with the house environment below.
- CLI: `node ~/workspace/tools/api-anything/dist/cli.js <command>` (e.g. `call amazon search k="usb-c cable"`, `list_sites` equivalents exist as MCP tools).
- Needs Node ≥ 22.13 (VM has v24). Tiers 2/3 (in-page fetch / browser) need a Chromium: set `API_ANYTHING_BROWSER` to the Chrome for Testing binary in `~/workspace/tools/cdmcp-run/browsers/` when a browser tier is wanted.
- Smoke drivers from the trial live in the tool home: `drive_trial.py` (protocol + site census + local-only check) and `drive_amazon.py` (the bundled Amazon op).

## Mandatory house environment (every run, no exceptions)

- `API_ANYTHING_LOCAL_ONLY=1` — by default, `find_sites` search queries go to the shared catalog (api-anything-registry.forth-site.workers.dev) even with sharing off. Local-only blocks EVERY catalog request; tools then self-report "searched this machine only". Never unset it without the owner's explicit word.
- `API_ANYTHING_HOME=~/workspace/tools/api-anything/.aa-home` — keeps all state (specs, sessions, call log) inside the tool home.
- `API_ANYTHING_KEY=<passphrase>` — REQUIRED before the tool holds any login session anywhere: session/capture files are AES-256-GCM sealed only when a key exists (OS keyring or this env); otherwise they fall back to 0600 plaintext with a stderr warning. The VM sandbox copy currently holds no logins and runs unsealed; that state is acceptable only because it is login-free.
- Keep the VM's proxy env intact for calls from the VM — direct egress fails TLS; the proxy frontend is the only way out.

## Never do with this tool

- **Never run `api-anything setup`** — it rewrites other agents' MCP configs (Claude Code, Codex, Cursor, etc.). Wire the MCP server manually instead. (Same objection as Plannotator's installer.)
- **Never enable writes**: no `--allow-writes` on the CLI, no `--allow-writes` when starting the MCP server. House work is read-only (the owner's standing rule for all watches/readers). The tool's own gates agree: reads can never send a mutation, writes need allowWrites at every entry point, duplicate writes are refused within 10 minutes.
- **Never use the `login` cookie-import route** (it imports the everyday browser's cookies) or sign its own browser profile into any account without the owner's word for that specific login.
- **Never turn on sharing or background verification** (the setup questions in `~/.api-anything/settings.json` equivalents under API_ANYTHING_HOME): sharing uploads learned operations and call-outcome reports to the public catalog. Off is the default and stays off.

## What it offers the house

- Bundled catalog: 114 sites / 323 read operations (v0.5.0), including **amazon `search`** (args `k`, `page`; returns asin/title/price) — the house's #1 reader pain. **eBay is NOT bundled**; teaching it (`learn_site`, browser-driven in its own profile) is unproven in-house and is a separate trial if the owner orders one.
- Tier ladder per call: tier 1 plain HTTP → tier 2 in-page fetch → tier 3 page execution; failures are classified honestly (ok/drift/auth/blocked/rate/input/error) with a stated next step. A call that reports `blocked` means blocked — do not retry-hammer; Amazon asks for human-scale volume.
- Failure reporting is part of the value: wrong args are refused before anything is sent, with the correct schema named.

## Known limits (measured, 2026-11-22)

- **Amazon from the Muse VM does not work**: tier 1 classified `blocked` (Amazon's automated-access wall on the VM egress IP — the same wall as every VM route), tier 2 reached a challenged page and its fetch failed. The tool is not the limit; the seat is. A decisive Amazon run needs a residential-IP seat (the remote host, like the existing CDP reader) — installing it there needs the owner's word.
- Catalog is young and covers only sites someone taught it; signed/rotating API parameters on untaught sites are an open question until a `learn_site` trial answers it.

## Audit record (2026-11-22, v0.5.0 source read)

- Only first-party endpoint in the client: the catalog Worker; all other traffic is the target sites. Identity is a self-generated Ed25519 keypair (0600); the catalog knows an install only by its public key.
- Sharing opt-in, off until answered; call reports are outcome classes only and are dropped unsent with sharing off (verified in `report.ts`). Specs carry credential REFERENCES only (`cookie:x`, `session:x`), never values — enforced by the project's own tests; a heal learned while signed in is shared only with the user's explicit yes.
- Auth model: its own persistent Chrome profile via playwright-core; it does not read the user's main browser profile except through the explicit `login` import command (forbidden above without the owner's word).
- Background verification of other installs' operations (up to 20/day from your network) is a separate opt-in, off by default — keep it off.

## Trial record (2026-11-22, VM sandbox, house environment)

- MCP initialize OK (server 0.5.0), 10 tools as documented. Local-only verified live: `find_sites` answered "searched this machine only: this install is local-only, so the shared catalog was not asked".
- Amazon `search` for "usb-c cable": tier 1 `blocked` (Amazon wall), escalated to tier 2 with Chrome for Testing, in-page fetch failed in the challenged context; a no-proxy control failed at TLS, confirming the seat/network explanation. No successful end-to-end Amazon read yet — status is PARTIAL PASS, mechanism and safety proven, Amazon-from-VM not.
