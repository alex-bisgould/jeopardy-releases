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

From the app repository (full details in its `RELEASING.md`):

```bash
./scripts/build-app.sh              # only needed after JeopardyApp.swift changes
./scripts/make-dmg.sh --version 2.2 # stage, smoke-test, sign, notarize, staple
gh release create v2.2 dist/Jeopardy.dmg \
  --repo alex-bisgould/jeopardy-releases \
  --title "Jeopardy 2.2" --notes "..."
```

The asset must stay named `Jeopardy.dmg` — the download button links to
`releases/latest/download/Jeopardy.dmg`, which always resolves to the newest
release.

## Signing

Releases are signed with a Developer ID certificate, notarized by Apple, and
stapled (both the app and the dmg), so they open with no Gatekeeper warnings
and no Terminal steps. The build script refuses to package anything Gatekeeper
does not report as `Notarized Developer ID`.
