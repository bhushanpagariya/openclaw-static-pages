# html-reports

Static HTML report repository for GitHub Pages.

## Purpose

Use this folder as the home for any future generated HTML reports. The root `index.html` acts as a landing page with links to reports stored under `reports/`.

## Structure

- `index.html` — public landing page for GitHub Pages
- `reports/` — generated HTML reports
- `reports/index.json` — machine-readable manifest of report entries

## GitHub Pages

Publish this folder/repo with GitHub Pages and serve from the repository root.

## Updating

When a new HTML report is created:
1. Save the report into `reports/`
2. Add an entry to `reports/index.json`
3. Update `index.html` if needed, or let client-side JS render from the manifest
