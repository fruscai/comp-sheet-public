# Comp Sheet

[Contributing](CONTRIBUTING.md) · [Security and privacy](SECURITY.md) · [Source history](https://github.com/fruscai/comp-sheet-public/commits/main/)

A standalone browser tool for organizing a subject property, comparable sales, and adjustable comparison rates. It is a local worksheet, not an appraisal or an automated valuation service.

## Getting started

Download the repository or clone it:

```sh
git clone https://github.com/fruscai/comp-sheet-public.git
cd comp-sheet-public
```

Open `index.html` in a modern browser. Alternatively, with Python 3 installed, serve the folder locally:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Visit http://127.0.0.1:8000/ in the browser. Press Ctrl+C in the terminal to stop the local server. No build step or package installation is required by the current HTML source.

## First run

1. Use **Load example** to inspect the worksheet without entering real property data.
2. Enter or import the subject property and comparable sales using the respective **Import CSV** buttons; add a comparable manually if needed.
3. Adjust the rates and review the displayed results. Confirm inputs and calculations before using them for any decision.
4. Use **Print**, **Save**, or the rate import/export controls as needed. Browser-copy controls use local browser storage; clearing the browser's site data can remove that saved copy. Do not rely on it as your only backup.

## Repository layout and limitations

- `index.html` and `comp-sheet.html` are identical standalone HTML/CSS/JavaScript files at the inspected revision.
- No automated test suite or packaged release is included. The local Python server returned HTTP 200 for both HTML entry points from a fresh checkout; the embedded JavaScript passed `node --check`. Interactive calculations, CSV import and browser storage have not been independently verified.
- Report reproducible issues with sanitized example inputs rather than real addresses or client records.

## License

See [LICENSE](LICENSE) for the existing MIT license.

## Checking a worksheet change

[index.html](index.html) and [comp-sheet.html](comp-sheet.html) each contain the page, styles and calculation code. The save and restore functions use browser storage. Printing uses the browser print dialog.

Serve the folder as described below. Open both filenames at the same host and port. Enter a fictional comparable, change one rate and compare the resulting adjustments. Run `cmp index.html comp-sheet.html` to catch a change made in only one copy. Matching files produce no output.

**Troubleshooting.** If a saved sheet appears missing, check the browser profile, hostname and port used when saving. Switching between a local file and an HTTP address changes the storage context. Keep a separate record before clearing browser data.

## Source status

**December 26, 2026.** Both entry files matched byte for byte and rendered in headless Chrome. These checks do not establish the accuracy of an adjustment rate.

No GitHub release was published as of this check. Use the source history above to identify the revision you tested.
