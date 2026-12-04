# Stride — iPhone Training Log

A local-first Progressive Web App for football and general fitness.

## Features
- Log sessions: date, type, duration, exercises, effort, distance and notes
- Edit and delete sessions
- Six-week fullback foundation plan
- Exercise library
- Weekly activity chart and category statistics
- Goals and personal-record summaries
- JSON backup/import and CSV export
- IndexedDB local storage and offline app shell

## Run locally for development
PWA installation and service workers require HTTPS or localhost. Opening `index.html` as a file is fine for inspecting layout, but install/offline features will not work.

From this folder, run:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000`. For iPhone testing, the site needs to be reachable over HTTPS; use GitHub Pages or another static HTTPS host.

## Publish free with GitHub Pages
1. Create a GitHub repository (for example `stride-training`).
2. Upload the contents of this folder to the repository root.
3. In repository Settings → Pages, deploy from the `main` branch and `/ (root)`.
4. Wait for the HTTPS Pages URL to become available.

## Install on iPhone
1. Open the HTTPS site in Safari.
2. Tap Share.
3. Choose Add to Home Screen.
4. Enable Open as Web App if shown, then tap Add.
5. Launch Stride from the Home Screen. Open it once online so the offline app shell can cache.

## Local data and backups
Training entries and goals are stored in IndexedDB in Safari's site storage on this device. They are not synced to iCloud or uploaded. Export JSON regularly. Clearing Safari website data, removing site storage, or some browser storage-pressure events can remove local data. A backup can be imported on another device, but it does not sync automatically.

## Notes
- The sample plan is a general starting framework, not medical or injury rehabilitation advice.
- The weekly plan can be adapted by editing the plan data in `app.js`.
- No build step, package manager or backend is needed.
