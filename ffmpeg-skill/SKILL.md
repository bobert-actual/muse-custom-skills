# ffmpeg-skill — typed local FFmpeg tools for house video work

Adopted 2026-11-22 at the owner's order, after a full read audit (CLEAN with noted items) and a passing sandbox trial. Upstream: github.com/kajisho5/ffmpeg-skill (MIT). This skill is the house wrapper; the upstream repo's own SKILL.md, references/ and docs/contract.md are the deep reference.

## Tool home and invocation

- Tool home: `~/workspace/tools/ffmpeg-skill/` (audited clone; do not re-clone or update it without a fresh audit pass on the diff).
- Run any tool as: `python3 ~/workspace/tools/ffmpeg-skill/scripts/<tool>.py [flags] <input>`
- Needs only system python3 (stdlib only) + FFmpeg 6.1+ on PATH. No API keys, no network — the core contains zero network libraries (verified in the audit).
- An MCP server exists at `~/workspace/tools/ffmpeg-skill/mcp/server.py` (stdio, stdlib only; 12 core tools advertised by default, all 42 callable). Not wired into anything yet; the CLI route is the house default.
- Do NOT use the npm route (`bin/install.js`) — it can offer to install FFmpeg via a package manager. We run the Python directly.

## The workflow (always in this order)

1. **probe** the input first (`probe.py --json`) — duration, fps/VFR suspicion, resolution, codecs, color/HDR signaling, stream census. Richer than raw ffprobe; trust it over assumptions.
2. **plan** with `--dry-run` on any writing tool when the edit is non-trivial — it writes nothing and shows the command/plan.
3. **edit** with the specific tool (below). Prefer `--json` so the result is machine-readable: the tools report mode, precision, measured duration error, and re-encode reasons honestly — read that report, don't just check the file exists.
4. **check / verify** the output (`check.py`, `verify.py`) before calling the edit done. `verify.py` runs a delivery-check battery (probe-back, color/HDR handling, loudness applicability, stream sanity). An edit that hasn't been verified is not finished — this matches the house verification standard.

## Tool roster (42)

- Measure/inspect: `probe`, `check`, `verify`, `report`, `scenes`, `cropdetect`, `silence`, `loudness`, `sync`, `multicam`, `waveform`, `metadata`
- Cut/join: `cut` (stream-copy preferred, `--accurate` for frame-exact, `--smart` for keyframe-aware), `join`, `insert`, `sequence`, `freeze`, `reverse`, `loop`
- Reframe/fit: `fit`, `crop`, `pad`, `straighten`, `sphere`, `background`
- Picture: `color`, `look`, `deinterlace`, `denoise`, `stabilize`, `graphics`, `grid`, `overlay`, `redact`, `broll`
- Audio: `audio`, `loudness`
- Captions: `caption` (authoring/burn-in from existing text — see the transcription caution below)
- Deliver/batch: `export`, `proxy`, `batch`, `render`, `speedramp`

Per-tool flags: `<tool>.py --help`. The machine-readable contract (tool schemas + this machine's FFmpeg capability census): `python3 ~/workspace/tools/ffmpeg-skill/scripts/_contract.py --json --tool <name>`; human reference in upstream `docs/contract.md`.

## House rules for its use

- **No-jitter rule (the owner, 2026-11-17):** these tools are deterministic editors — that is why they were adopted. Never use them (or anything) to add camera shake, jitter, stutter, glitch-flicker or zoompan-style synthetic motion to Magos/Narration video. Motion QA on outputs still applies.
- **Verify before reporting:** any clip produced for the owner gets a `verify.py` (or at minimum `probe.py`) read-back, and the report to the owner states the measured facts (duration delta, precision, checks failed = 0), not "done".
- **Transcription is opt-in only:** `caption.py --transcribe` / `silence.py --transcribe` shell out to a speech engine the operator installed (whisper.cpp / faster-whisper / parakeet class) which may download its own model. Do not use the transcribe paths without the owner's word; caption authoring from existing text is fine.
- **Trial record:** 2026-11-22, Lupus motion study — probe matched ground truth exactly; `cut --accurate 2–5s` produced a frame-exact 3.000 s clip (duration delta 0.0); `verify` battery 11 checks, 0 failed. Trial artifacts live in `~/workspace/tools/ffmpeg-skill/trial-out/`.
- **Audit notes (2026-11-22):** env reads are exactly the documented set (FFMPEG_SKILL_* switches, PARAKEET_* model paths, PATH/PATHEXT/WINDIR); deletions are limited to its own temp files, partial outputs and lock files; no eval/exec/shell=True anywhere in the core. The repo also carries the author's own dev skills under `.claude/skills/` — not part of the tool, ignore them.
