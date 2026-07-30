# Skyloop Apps — legal & support pages

Public, static pages served by GitHub Pages. **This repository is public on
purpose**: the App Store and Google Play both require a publicly reachable
Privacy Policy URL, and Pages needs a public repo on the free plan. The app
source code lives in separate private repositories.

```
mini-pos/    privacy, support, terms and an overview page
```

Plain HTML, no build step. `.nojekyll` makes Pages serve the files as-is.

## Adding another app

Copy `mini-pos/` to `<app-name>/`, rewrite the copy, and add a card to
`index.html`.

## Source of truth

`mini-pos/` is generated from `docs/` in the private `mini_pos_system` repo.
Edit it there and copy across, so the two cannot drift.
