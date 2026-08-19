# pickle-arcade-clips

Static hosting for the **Dub Club** preset scene clips used by
[Pickle Arcade](https://github.com/nicgardiner/pickle-arcade).

This repo exists **only** to serve files. It holds no application code and is
deliberately kept separate from the launcher repo so nothing here can affect
the app's builds, releases, or its Pages site.

## How it is used

Dub Club ships a manifest (`_dev/Voiceover/src/presets-manifest.js` in the
launcher repo) listing each preset scene. Each entry carries a `file`, a
`bytes` count and a `sha256`. When a player installs a preset, the game
fetches `baseUrl + file`, checks the size and digest, and only then writes the
scene into their library.

`baseUrl` points here:

```
https://nicgardiner.github.io/pickle-arcade-clips/clips/
```

GitHub Pages serves these with `Access-Control-Allow-Origin: *`, which is
required: the launcher runs games from a `file://` origin, so every request
arrives as `Origin: null` and would otherwise fail CORS.

## Rules for adding clips

1. Drop the `.webm` into `clips/`. Never rename, re-encode or re-save an
   existing file — the manifest pins its `sha256`, and any change to the bytes
   makes every future install fail its integrity check.
2. To replace a clip's content, add a **new** file with a bumped version
   suffix (`-v2.webm`) and point the manifest entry at it. Preset ids are
   permanent; the filename is the thing that versions.
3. Update `bytes` and `sha256` in the launcher's manifest to match:
   `sha256sum clips/your-clip-v1.webm`

## Contents

Pre-cut clips for the eleven built-in Dub Club preset scenes. These are short
excerpts used as dubbing targets in a personal, non-commercial hobby project.
