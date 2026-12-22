# OPD Picker Performance Tracker

A mobile-first, local-first Progressive Web App prototype for recording Walmart-reported picker performance.

## What it records
- Associate name and performance date
- Each individual pick walk's final completion percentage
- Number of walks (counted from the entered walk rows)
- Walmart-reported final daily average percentage (entered as-is; never recalculated)

## Reports
- Daily department snapshot and highest daily-average ranking
- Most-improved ranking using each associate's earlier and more recent recorded days
- Individual associate history and walk breakdown
- Date-range report with daily average, walk count, goal days, and trend
- CSV report export and full JSON backup/restore

## Run locally
For a quick local preview, open `index.html` in a modern browser. For installable PWA/offline caching, serve the folder over localhost or HTTPS (service workers do not run from `file://`). For example, in VS Code use the Live Server extension and open the local URL.

## Data and privacy
Data is stored in the browser's localStorage on the device. It is not synced between devices and is not encrypted by this prototype. Export JSON backups regularly. Do not enter sensitive personal information; use only the minimum associate identifiers needed and follow your employer's policies for employee performance data.

## Important calculation note
The app preserves Walmart's final daily average exactly as entered. It does not infer that the simple or weighted average of walk percentages is the official daily figure.
