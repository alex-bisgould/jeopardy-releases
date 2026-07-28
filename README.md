# Jeopardy — releases

Download page and release artifacts for the Jeopardy host app.

**[Download for macOS →](https://alex-bisgould.github.io/jeopardy-releases/)**

This repository holds only the landing page (`index.html`, served by GitHub
Pages) and the packaged `.dmg` attached to each release. The application source
lives in a separate private repository.

## What the .dmg contains

The app is a native macOS shell around a small local Python server, so the
download is a **folder**, not a bare `.app` — `Jeopardy.app` starts the game
from the files next to it and won't run on its own. Drag the whole folder to
Applications and keep it intact.

It ships the shared question bank and no personal data: no player roster, no
photos, no saved games and no play history. Clue images are left out to keep
the download small.

## Publishing a new version

From the app repository:

```bash
./scripts/build-app.sh          # compile JeopardyApp.swift into Jeopardy.app
./scripts/make-dmg.sh           # stage, smoke-test and package dist/Jeopardy.dmg
gh release create v2.1 dist/Jeopardy.dmg \
  --repo alex-bisgould/jeopardy-releases \
  --title "Jeopardy 2.1" --notes "..."
```

The asset must stay named `Jeopardy.dmg` — the download button links to
`releases/latest/download/Jeopardy.dmg`, which always resolves to the newest
release.

## Note on signing

The app is ad-hoc signed, not notarized, so macOS quarantines it on download.
The landing page explains the one-time `xattr -dr com.apple.quarantine` step.
Removing that friction needs a paid Apple Developer account.
