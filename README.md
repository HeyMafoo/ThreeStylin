# Pair trainer

Spaced-repetition trainer for blindfold cubing letter pairs (edges and corners). FSRS schedules every pair; a cube picture shows the buffer and both targets. One HTML file, no build step, no dependencies, no network calls. Works offline.

## Run it

- **Offline, no server:** double-click `index.html`. Everything works except the "install" and service-worker bits.
- **GitHub Pages:** push these files to a repo, then *Settings → Pages → Deploy from a branch → `main` / `(root)`*. Your app will be at `https://<user>.github.io/<repo>/`.
- **Install on a phone:** open the Pages URL once while online, then *Share → Add to Home Screen* (iOS Safari) or *menu → Install app* (Android Chrome). After that it opens and runs with no connection.

## Your data

Everything is stored in the browser's `localStorage` on that device. The browser tab, the installed app and a file opened from disk each have **separate** storage, and so do different browsers and devices. Use **History → Export** (JSON) and **History → Import** to back up or move your progress.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `sw.js` | Service worker: caches the app for offline use and refreshes it in the background |
| `manifest.webmanifest` | Install metadata (name, icons, colours) |
| `icons/` | App icons (any, maskable, Apple touch, SVG favicon) |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |

## Updating

Edit `index.html` and push. Visitors get the new version the **second** time they open the app (the cached copy is shown instantly, the new one is fetched behind it). If you add or rename files, add them to `CORE` in `sw.js` and bump `CACHE` (e.g. `pair-trainer-v2`).
