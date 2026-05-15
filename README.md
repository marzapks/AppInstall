# Hold It Down — Installable PWA Package

This package turns your uploaded Hold It Down HTML app into an installable browser-based app for GitHub Pages.

## Files

- `index.html` — your app with the PWA install layer added
- `manifest.webmanifest` — install metadata
- `sw.js` — service worker for installability/offline app shell caching
- `icons/` — blue circle app icons

## Upload to GitHub Pages

1. Create or open your GitHub repository.
2. Upload **all files and folders from this package** into the root of the repository.
3. Go to **Settings → Pages**.
4. Choose **Deploy from a branch**.
5. Select `main` and `/root`.
6. Open the GitHub Pages link on your phone.

## Install on iPhone

1. Open the GitHub Pages link in Safari.
2. Tap the Share button.
3. Tap **Add to Home Screen**.
4. The app should install using the blue circle icon.

## Install on Android

1. Open the GitHub Pages link in Chrome.
2. Tap the in-app **INSTALL APP** button or Chrome menu.
3. Choose **Install app** or **Add to Home screen**.

## Permission note

This can make the web app installable and native-like from the browser, but phone browsers still require camera, microphone, motion, Bluetooth, location, and notification permissions to be granted by the user after a tap. A PWA cannot silently pre-approve those permissions at install time.
