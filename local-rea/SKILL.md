# Reverse Engineer Anything with REA

## What REA covers

- Reach for REA when the user asks how a binary, app or website works under the hood, or when a pipeline needs to understand a target it does not have source for.

- Analyze native binaries for pseudocode, assembly, strings and calls.

- Analyze JavaScript and Electron apps for modules, imports and IPC, and inspect .NET assemblies and Android APKs.

- Analyze websites for page structure, scripts and network observations, and read saved HAR or mitmproxy captures and firmware.

- Expect findings back with evidence, and report the limitations REA itself states rather than overclaiming what a decompilation proves.

## Check the install before relying on it

- Run `bin/rea doctor` from this skill folder before the first REA use in a session and before reporting any engine ready.

- Treat the durable install at `~/.local/share/rea/hopper` as the real Hopper 6.4.2 demo, because the `bin/rea` wrapper already defaults `HOPPER_LAUNCHER_PATH` to `~/.local/share/rea/hopper/bin/Hopper`.

- Treat `/opt/hopper` as only a pointer to that durable tree, and never install Hopper or REA dependencies solely under `/opt`, because a VM replacement wipes `/opt` and that wipe already cost one Hopper install.

- Date every readiness claim, because the 2026-10-10 note that all doctor checks passed predates the wipe and the reinstall. RESTORED AND VERIFIED 2026-10-28: the Qt6/X runtime lives in user space at `~/workspace/tools/hopper/qt-root` (official noble .debs, SHA256-verified against the Packages index and extracted, never apt-installed; .debs, indexes and `fetch-qt-debs.sh` kept alongside for rebuilds), both `bin/rea` wrappers export `LD_LIBRARY_PATH` + `QT_PLUGIN_PATH` for it, `rea doctor` passes hopper/hopper-version/hopper-demo-runtime, and `rea analyze /bin/ls` completed through the Hopper provider. Note: the X11 demo adapter loads `libXtst.so.6` via ctypes from that same tree — its absence is what a launch failure with exit 79 / "missing_library" means.

- Verify a dependency on disk yourself before repeating any background report that claims it was installed, and say the Hopper provider is unready rather than REA broken when doctor disagrees.

- Fall back to static analysis when Hopper is unready, because the JavaScript, .NET, website and capture routes need no extra engine.

## Run an analysis

- Run `bin/rea --help` for the full command list, `bin/rea analyze-javascript-application /path/to/app --json` for an app and `bin/rea analyze-web-bundle https://example.com --json` for a site.

- Run analysis locally and expect nothing to be uploaded by REA itself.

- Point live browser commands at a local debug Chrome on the VM, because REA does not pick up the Tailscale tunnel proxy and a tunnelled Chrome endpoint was not reachable from REA when verified on 2026-10-10.

- Explain any meaningful side effect before a runtime capture, because captures run the target with the user's permissions.

- Analyze only targets the user has a right to inspect, such as their own files, public sites and licensed tools, and ask when that is in doubt.

## Where it fits our pipelines

- Diagnose a blocked watch or scrape with the static website tooling, such as `export-web-scripts` on saved pages or HAR capture analysis, and keep request rates ordinary.

- Use HAR and mitmproxy capture analysis and Android APK inspection for OSINT dashboard work when a radio related app API or behavior needs understanding.

- Use it for home lab binaries, firmware and Electron apps the user wants pulled apart.

- Keep REA out of the Magos and Narration content pipelines, the community post jobs and the Chatterley weekly job, because reverse engineering has no recurring role there.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [REA on GitHub](https://github.com/morluto/rea) for the upstream documentation, releases and provider notes to check before trusting a local version claim.

## Alternatives for better results

- Try the Chrome tunnel and CDP route first for live website work, and use REA static tooling to explain what the live route cannot reach.

- Consider Ghidra or IDA only as an optional second engine, because neither is configured here and neither is needed while Hopper passes doctor.
