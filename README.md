# JsApp2

Modernized inventory console that lets you capture products, compare selling and buying prices, and export the resulting table to Excel or CSV.

## Features
- Tailwind-powered responsive UI with minimalist, semi-light palette.
- Dual workflow for adding products manually or selecting from a quick list.
- Dynamic table with inline editing, per-row profit/loss calculation, and running totals.
- LocalStorage persistence plus export actions for Excel (`tableToXl.js`) and CSV.

## Tech Stack
- HTML5 + Vanilla JavaScript (`rev.js`, `total.js`, `tableToXl.js`)
- Tailwind CSS via CDN + small custom CSS overrides (`style.css`)

## Getting Started
1. Open `index.html` in your browser (serve locally if you prefer to avoid file:// restrictions).
2. Add products using the form, or pick one from the dropdown.
3. Use **Export as Excel** or **Export as CSV** to download the table.

## Development Notes
- All logic relies on element IDs; keep them intact when adjusting markup.
- Row numbers are injected via `data-index` on `.pname` cells—see `rev.js`.
- Tailwind CDN is configured in the `<head>`; customize the palette there if you need new shades.
