# shilo-releases

Hosts the Sparkle auto-update feed for the Shilo macOS app, served via GitHub Pages at
<https://poindexterc.github.io/shilo-releases/appcast.xml>.

Do not edit `appcast.xml` by hand — it (and the update archives) are generated and pushed
by `apple/scripts/release-macos.sh` in the main Shilo repo, which runs Sparkle's
`generate_appcast` to sign each release with the EdDSA key.
