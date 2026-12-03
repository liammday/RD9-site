# Adopt the shared process standard

**Date:** 2026-12-03

## Decision

RD9-site follows the shared process standard (the `process` skill in agent-tooling):

- A short `CLAUDE.md` holds what agents need in every session. `docs/INDEX.md` lists every doc.
- The iOS Safari layout guide moves from the repo root to `.claude/rules/ios-safari-layout.md`, so it loads when layout files are touched.
- `CLAUDE.md` and `docs/` are excluded from the Jekyll build, so they are not published on the live site.
- The GitHub wiki is retired (it only ever had the default Home page).
- Issues use the standard labels and `Later` as the only milestone, because the site deploys continuously.

## Why

Agents (Claude and earlier Codex) work in this repo but had no instructions, and the one guide sat at the root, where Jekyll served it publicly as a raw file at `/ios-safari-layout-rules.md`.

## What it replaces

- `ios-safari-layout-rules.md` at the repo root.
- GitHub's default labels and the `codex` label.
