# Fasting Tracker

A personal intermittent fasting tracker that installs on an iPhone from Safari and works offline.

## Install on iPhone

1. Open the GitHub Pages address for this repo in **Safari**.
2. Tap **Share**, then **Add to Home Screen**.
3. Open it from the new icon. It runs full screen and works with no signal.

## Where your data lives

Everything is saved on the phone, in the app's own storage. Nothing is sent anywhere.
Use **Settings → Back up (JSON)** now and then, and **Import** to restore a backup or move data from the Claude version of the tracker.

## Reminders

Schedule → **Phone reminders** → **Get calendar file** makes an `.ics` file with alerts for the next 7 days. Open it and choose **Add All**. When your schedule changes, delete the old "Fasting:" events and make a new file.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (HTML, CSS, JS in one file) |
| `manifest.webmanifest` | Home Screen name, icon and full-screen mode |
| `sw.js` | Offline cache. Bump `VERSION` when you change any file |
| `icons/` | App icons |
| `.github/workflows/pages.yml` | Publishes the repo to GitHub Pages on every push to `main` |

## Body stages

The "What my body is doing" panel explains each stage of a fast in plain language. Each stage is checked against at least two peer-reviewed human studies or reviews. The app doesn't show the references, but they're kept, with quotes from each paper, in `docs/research-notes.json`.
