# GAMEASSETS

<!-- visual:start -->
<p align="center">
  <img src="assets/readme/card.svg" alt="GAMEASSETS — GAME ASSESTS COLLECTION" width="100%">
</p>
<!-- visual:end -->

A working asset library for the games and apps I build: third-party kits collected
from around the web, and my own art, arranged so that any single file can be found
in under a minute and its licence is never a guess.

Every folder carries the licence that actually applies to the files inside it.
Nothing here is relicensed on someone else's behalf.

- **[INDEX.md](INDEX.md)** — every kit in **both** repositories on one page, with a "start from what you need" table.
- **[CATALOG.md](CATALOG.md)** — every collection, its licence, file count and size.
- **[by-type/](by-type/README.md)** — the same files indexed by type instead of by collection.
- **[catalog.json](catalog.json)** — the whole catalogue as JSON, for scripts.
- **[LICENSING.md](LICENSING.md)** — what you may and may not do, in plain words.

## Layout

```
kits/<slug>/          third-party kits — original licence kept verbatim as LICENSE
  ASSET.md            what it is, where it came from, what licence, how to use it
  LICENSE             the kit's own licence file, untouched
  manifest.json       every file with its size and SHA-256
  files/              the assets themselves

own/<slug>/           art I made — PolyForm Noncommercial 1.0.0
  ASSET.md            same format as a kit
  manifest.json       every file, plus the repo it was harvested from
  files/              the assets

by-type/              flat index: images.md, audio.md, models.md, …
tools/                ingest.py, build_catalog.py
docs/                 using-assets.md, intake.md, exclusions.md
```

One collection, one folder, one licence. That is the whole rule. A kit folder is a
unit you can copy into a project on its own — take `kits/kenney-platformer/` and
you have taken its licence with it.

## Finding an asset

By collection — open [CATALOG.md](CATALOG.md), pick the kit that matches the
game's look, then read its `ASSET.md`.

By type — open [by-type/](by-type/README.md). Every image, sound, model and font
in the repository is listed there with the folder it lives in.

By name — `grep -r "sword" by-type/*.md`, or use `catalog.json`:

```bash
jq -r '.entries[] | select(.tags | index("sprites")) | "\(.path)\t\(.licence)"' catalog.json
```

## Licences at a glance

| Where | Licence | Commercial use |
|---|---|---|
| `kits/…` | whatever the kit shipped with — mostly CC0 | usually yes, check the folder's `LICENSE` |
| `own/…` | PolyForm Noncommercial 1.0.0 | no — ask me |

CC0 needs no attribution. Credit is still welcome. PolyForm Noncommercial is not
a free-for-all: read [LICENSING.md](LICENSING.md) before you ship anything from
`own/`.

## Using an asset in a game

[docs/using-assets.md](docs/using-assets.md) covers the practical side: which
formats the common engines take, how to slice a sprite sheet, how to keep a
credits screen that satisfies every licence in one place, and how to keep a
project's copy in sync with this library.

## Adding to the library

[docs/intake.md](docs/intake.md) is the procedure. In short:

```bash
python tools/ingest.py ~/Downloads/kenney-platformer.7z.001 \
  --slug kenney-platformer --name "Kenney Platformer Pack" \
  --source https://kenney.nl/assets/platformer-pack --licence CC0-1.0 \
  --author "Kenney" --tags 2d,platformer,sprites
```

That extracts the kit, keeps its own licence file, writes the documentation and
rebuilds the catalogue. Multi-volume `.7z.001/.002/…` sets are checked for
completeness before anything is unpacked.

## What is deliberately not here

Screenshots, app icons, generated badges, vendored third-party art and the media
thumbnails from other repos were scanned and left out. The reasons are recorded
in [docs/exclusions.md](docs/exclusions.md) so that nothing was dropped silently
and the same call does not have to be made twice.