# Localhost Apps Building

Repo-first BuildingHub package for Localhost Apps.

Preview web apps from discovered ports without leaving the current session.

This package mirrors the reviewed BuildingHub manifest for `localhost-apps`. Installing the building contributes setup guidance, Agent Town placement metadata, and agent-facing capability notes only. It does not grant credentials, run service actions, or install executable code from this repository.

## What It Connects

- Localhost Apps is mirrored from the Vibe Research building catalog as manifest-only setup metadata.
- Tool surface: `VIBE_RESEARCH_PLAYWRIGHT_COMMAND`
- Tool surface: `VIBE_RESEARCH_BROWSER_FALLBACK_COMMAND`
- Tool surface: `vr-playwright`
- Endpoint: none declared
- Capability: `VIBE_RESEARCH_PLAYWRIGHT_COMMAND`
- Capability: `VIBE_RESEARCH_BROWSER_FALLBACK_COMMAND`
- Capability: `vr-playwright`

## Setup Expectations

1. Enable the dock: Installed sessions show discovered local app ports.
2. Open a preview: Pick a detected port to inspect the running app.

## Safety Notes

- Keep secrets, tokens, private keys, account IDs, local-only data, transcripts, screenshots, and private user content out of this package repository and the BuildingHub catalog.
- Treat this repository as declarative metadata. Executable helpers belong in separately reviewed integrations.
- No secret setup variables are declared in this manifest.

## Source Files

- `buildinghub/building.json` is the source manifest submitted to BuildingHub.
- `assets/thumbnail.svg` is the catalog thumbnail.
- `docs/review-notes.md` records the review checklist for this version.


