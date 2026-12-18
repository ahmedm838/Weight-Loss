# Weight loss plan

A single-page web app built from the first two sheets of my *Personal Weight-Loss Plan* spreadsheet.

- **Profile & goals**: edit personal stats and targets. BMI, body fat % (US Navy neck/waist formula), body composition, calorie deficit, steps per day, walk distance and duration, required months and end date are calculated with the same formulas as the spreadsheet.
- **Tracking**: log weigh-ins with neck and belly measurements, edit or delete entries, see the latest values and a chart of weight and body fat against the target weight.

## Files

- `index.html`: the whole app (HTML, CSS and plain JavaScript, no build step)
- `favicon.svg`: the app icon
- `data.json`: the saved data

## Notes

- `data.json` holds the profile and all tracking entries. The app loads it from GitHub on every device.
- Adding, editing or deleting entries (and editing the profile) writes `data.json` back to this repo. Each device needs a GitHub fine-grained access key with **Contents: Read and write** on this repo only, pasted once in the app; it is kept on that device and never stored in the code.
- Opens behind a password screen (a light lock: the data is readable in this public repo).
