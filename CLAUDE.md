# CLAUDE.md — Tor

Read `AGENTS.md` first — it is the primary instruction file for this repo. This file only adds Claude Code notes specific to Tor.

## What this repo is

Qompass AI's Tor (The Onion Router) repo: reference and tooling material organised by component — `arti/` (the Rust Tor implementation), `torbrowser/`, `tor-bundle/`, `nyx/`, `torsocks/`, `tgr/`, and a `torrc/` directory for configuration — plus `docs/` (with `docs/directory.md`), `scripts/`, and `tests/`. The README links the Tor Project, its documentation, and Tor tutorials, under Apache-2.0.

## Working in Claude Code

- Keep components separate: material for `arti/` is not interchangeable with `torbrowser/` or the C-era tooling, and `torsocks/` / `nyx/` have their own upstream conventions. Edit inside the component you mean.
- `torrc/` is configuration, not prose — a changed option changes how Tor actually routes traffic. Be conservative there: change one option at a time, name its effect, and do not "tidy" a torrc into a different behaviour.
- The README quick-start pipes a remote script into `sh` and warns to read it first. In Claude Code sessions, read anything in `scripts/` fully before proposing it be run, and do not add new pipe-to-shell entry points.
- Anonymity is the subject matter: do not add examples, logging suggestions, or test fixtures that would deanonymise a user, expose a real onion address, or weaken a default the upstream project set for safety.
- `.ai/memory/current.md` records this as a mirror in the qompassai hygiene programme: not actively developed, synced periodically, no code pushes without the Owner's explicit direction. Licence Apache-2.0, `LICENSE` canonical except the filled copyright line.
