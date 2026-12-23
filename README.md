# Figgybank card data

`catalog.json` is the card terms data the Figgybank app downloads on launch: cards, earn rates, reward currencies, merchants and redemption deals. Built from the app repo with `tools/build_catalog.py`.

The app switches to this file only when its `version` is newer than the copy it already has, so bump `FiggyKit/Sources/FiggyKit/Resources/version.json` in the app repo before rebuilding. Terms are best-effort estimates from public issuer information; each card carries `confidence` and `lastVerified`.

## Website

`index.html` and `privacy/` are the app's public help page and privacy policy, served from the top folder of main by GitHub Pages at https://atayates.github.io/figgy-bank-data/. The policy text comes from the app's `legal.json`, so change it there first and rebuild the pages rather than editing them here.
