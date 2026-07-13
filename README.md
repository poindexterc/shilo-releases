# shilo-releases

Hosts the Sparkle auto-update feed for the Shilo macOS app.

- **appcast.xml** is served by GitHub Pages at the app's stable feed URL:
  <https://poindexterc.github.io/shilo-releases/appcast.xml>
- **Update binaries** (the `.zip` and Sparkle `.delta` files) are **not** in git —
  each version is a [GitHub Release](https://github.com/poindexterc/shilo-releases/releases)
  (tag `v<version>`) with the binaries attached as assets. Each appcast item's
  enclosure URLs point at that release's assets.

Everything here is generated and published by `apple/scripts/release-macos.sh` in
the main Shilo repo (Sparkle's `generate_appcast` + `gh release`). Don't edit
`appcast.xml` by hand. Past versions' zips are cached locally in a git-ignored
`.archives/` dir so deltas can be computed against them.
