# Muse custom skills (monorepo)

A collection of reusable agent skills, one folder per skill, each with a
`SKILL.md` (and usually a `skill.yaml`). They cover build discipline, council /
consult integrity, publishing verification, credential custody, live-system
diagnosis, media tooling and more.

This is a monorepo by design: one repo, one folder per skill.

## Notes

- `diagram-design/` is **not vendored here** — it is an upstream project;
  see `diagram-design/UPSTREAM.md` for the link and the pinned commit.
- Examples in the skills have been genericized: hostnames, paths and channel
  IDs in the text are placeholders for the reader's own environment.

## License

MIT — see `LICENSE`.
