# Weight loss plan

A single-page web app built from the first two sheets of my *Personal Weight-Loss Plan* spreadsheet.

- **Profile & goals**: edit personal stats and targets. BMI, body fat % (US Navy neck/waist formula), body composition, calorie deficit, steps per day, walk distance and duration, required months and end date are calculated with the same formulas as the spreadsheet.
- **Tracking**: log weigh-ins with neck and belly measurements, edit or delete entries, see the latest values and a chart of weight and body fat against the target weight.

## Files

- `index.html`: the whole app (HTML, CSS and plain JavaScript, no build step)
- `favicon.svg`: the app icon

## Notes

- Opens behind a password screen. No personal data is stored in this repo; the app starts empty.
- An optional `seed.js` (ignored by git) can set `window.SEED_DATA` with starting data.
- Edits are saved in the browser's local storage, so they stay on the device where they're made. Use **Copy backup**, then paste it into **Load pasted backup** (or **Import backup** from a file) to move data between devices.
- To run it, open `index.html` in a browser or serve the folder with any static host (for example GitHub Pages).
