# Nyumba Planner updates

Installed copies of Nyumba Planner check this folder about every 6 hours.

- `latest.json` – the newest version. Copies older than `version` show "Update now".
  Fields: `version`, `date`, `installer` (download address), `sha256` (of the installer), `notes` (list).
- `prices.json` – an optional new Zambian price list. Copies offer "Use new prices"; users' own supplier prices are always kept.
  Format: `{"date":"2027-03-01","title":"Zambian prices, March 2027","items":{"cement":[low,likely,high], ...}}`
  using the item keys from the app's price book (cement, sand, b6h, ibr04c, ...), prices in kwacha per buying unit, Lusaka.
- `views/` – 360-degree room views published from the app (needs GitHub Pages on: Settings › Pages › Deploy from branch `main`).

## Publishing a new version

1. Put `Nyumba-Planner-Setup-<version>.exe` in this folder (under 100 MB).
2. Edit `latest.json`: `version`, `date`, `installer`, `sha256`, `notes`.
3. Commit.
