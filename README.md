# Charlevoix Marathon 2027 · Running HQ

A responsive, running-only training companion for the Charlevoix Marathon on Saturday, June 19, 2027. Built with React + Vite and designed for GitHub Pages.

## Included
- 24-week run calendar based on the supplied training tracker (running sessions only)
- Run logging: actual distance, duration, pace, heart rate, RPE, weather/surface and notes
- Dashboard, completion tracking and mileage analytics
- Weather lookup and three-day forecast via Open-Meteo (requires internet)
- Weather/surface condition journal
- Marathon pace calculator and race-day principles
- Running field guide distilled from the supplied 16-page PDF; strength content excluded
- Local browser storage, CSV run-log export, JSON backup and restore

## Run locally

```bash
npm install
npm run dev
```

## Deploy to GitHub Pages

1. Create a GitHub repository named `charlevoix-marathon-hq` (or change the `base` value in `vite.config.js` to match your repository name).
2. Upload/push the contents of this folder to the repository root.
3. In the repository, open **Settings → Pages** and choose **GitHub Actions** as the build/deployment source.
4. Add `	` (included) and push to the `main` branch.
5. After the workflow succeeds, the app will be available at `https://YOUR-USERNAME.github.io/charlevoix-marathon-hq/`.

## Privacy and data

Run logs are stored in `localStorage` in the browser on the device you use. They are not automatically synced across devices and are not sent to this GitHub repository. Use **Backup all data** regularly and keep the JSON backup somewhere safe. CSV export is available for spreadsheet analysis. Clearing browser site data can erase local records.

Weather lookup sends the location you type to Open-Meteo's public geocoding and forecast endpoints. Weather notes stay local in your browser.

## Training-plan note

The source workbook's week 24 weekly total includes a Sunday 26.2-mile entry. This app corrects race week: Tuesday 2 mi, Thursday 2 mi, Friday rest, Saturday June 19 race 26.2 mi; no Sunday long run. The source plan's mileage progression is ambitious relative to the stated starting baseline. Distances are targets/ceilings, not mandatory quotas. Repeat or reduce weeks when needed; do not stack missed runs. The app does not establish medical readiness or guarantee a finish time.

## Sources used

- `Charlevoix_Marathon_2027_Training_Workbook.pdf` (16 pages)
- `Charlevoix_Marathon_2027_Training_Tracker.xlsx`: `24-Week Plan`, `Run Log`, and `Checkpoints` sheets. `Strength & Recovery` intentionally excluded.
