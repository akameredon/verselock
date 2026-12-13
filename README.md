# VERSELOCK

An offline-first Bible verse slideshow and lock-screen wallpaper studio, built as a lightweight Progressive Web App.

**Live app:** https://verselock-olive.vercel.app

## Features

- Rotating KJV Bible verses with a one-minute slideshow cadence.
- Browse, pause, shuffle, and move between verses.
- Save favorite verses for quick access.
- Local Bible-library storage using IndexedDB for offline reading after the initial download.
- Lock Screen Studio with four visual themes: Midnight Blue, Warm Dawn, Olive Garden, and Royal Purple.
- Wallpaper export sized for iPhone 12 Pro Max (1284 × 2778 px).
- Choose the verse source (current, random, or saved) and placement (below clock or center).
- Installable PWA with a service-worker-cached app shell.

## Run locally

This is a static web app; it has no build step and no server-side runtime requirement.

1. Serve the repository root using any static HTTP server.
2. Open the local URL in a modern browser.
3. On first use, allow the KJV data library to download. The library is then stored locally for offline use.

For example, with Python installed:

```bash
python3 -m http.server 8080
```

Then visit http://localhost:8080.

## Deploy

The repository root contains the static site entry point and PWA assets. It can be deployed to Vercel, Cloudflare Pages, or another static hosting provider with no build command and the repository root as the output directory.

## iPhone wallpaper

1. Open the live app on the iPhone.
2. Open Lock Screen Studio and choose a theme and verse source.
3. Export the wallpaper PNG.
4. Save the image to Photos.
5. In iOS, open Settings → Wallpaper → Add New Wallpaper, then select the saved image.

**iOS limitation:** A website or installed PWA cannot silently replace the iPhone Lock Screen wallpaper every minute. Wallpaper export is user-initiated; setting the wallpaper is completed in iOS. Shortcuts automations may support scheduled changes on supported iOS versions, but do not provide a dependable one-minute continuous wallpaper rotation.

## Data and privacy

- The app downloads the public KJV JSON dataset from the URL configured in `app.js`.
- Verse favorites and downloaded library data are stored locally in the browser.
- No app account or application backend is required.
- No API keys or secrets are needed for the static app.

## Project files

- `index.html` — app markup and interface.
- `app.js` — verse library, slideshow behavior, local persistence, and wallpaper rendering.
- `styles.css` — responsive visual styling.
- `manifest.webmanifest` — installable PWA metadata.
- `sw.js` — service worker and app-shell cache.
- `icon.svg` — app icon.

## Verification notes

The deployed production site and its static assets were fetched successfully before this repository commit. The canvas export code includes proportional scaling for the wallpaper preview/export dimensions. Final on-device validation still requires testing the PNG save and wallpaper-setting flow on a physical iPhone 12 Pro Max.
