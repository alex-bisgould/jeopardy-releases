# Jeopardy — releases

Download page and release artifacts for the Jeopardy host app.

**[Download for macOS →](https://alex-bisgould.github.io/jeopardy-releases/)**

This repository holds only the landing page (`index.html`, served by GitHub
Pages) and the packaged `.dmg` attached to each release. The application source
lives in a separate private repository.

## What the .dmg contains

Just **Jeopardy.app** — drag it to Applications and go. Everything the game
ships (the local Python server, pages, the official question bank) lives
inside the app; everything of yours (groups, players, photos, stats, history,
your own questions) lives in `~/Library/Application Support/Jeopardy`, so
replacing or updating the app never touches your data.

It ships the shared question bank and no personal data: no player roster, no
photos, no saved games and no play history. Clue images are left out to keep
the download small. (Releases up to 2.4 shipped a folder instead of a bare
app; those installs keep working and keep receiving one-click updates.)

From 2.3 on the app **updates itself**: it checks this repo's releases, shows
what's new, and installs the new version in place — the dmg is only ever
downloaded by hand once. If someone gave you a **group code** (like
`WYSDOM-XXXX-XXXX-XXXX`), redeem it inside the app during setup or under
Groups & Players → "Add group from code…" — it loads that group's players,
photos, stats and history. The `.jgroup` files on the `group-data` release
are encrypted; the code is the only key.

## Publishing a new version

From the app repository, one command (full details in its `RELEASING.md`):

```bash
./scripts/release.sh 2.4            # bump → build → notarize → publish → commit
```

It attaches **two assets**: `Jeopardy.dmg` (first installs; the download
button links `releases/latest/download/Jeopardy.dmg`) and
`Jeopardy-update.zip` (the in-app updater verifies its sha256 digest and
installs it in place). Both names are load-bearing — never rename them.
Group bundles are published separately with
`python3 scripts/share_group.py "<Group>" --publish`.

## Signing

Releases are signed with a Developer ID certificate, notarized by Apple, and
stapled (both the app and the dmg), so they open with no Gatekeeper warnings
and no Terminal steps. The build script refuses to package anything Gatekeeper
does not report as `Notarized Developer ID`.
