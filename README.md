# Comp Sheet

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

## Contributing

Open `index.html` and `comp-sheet.html` separately. Enter the same fictional sale twice, change one adjustment rate and compare the resulting amounts. Report the input numbers and the expected difference. Omit addresses and client records. The shell check only verifies that both files are present.

From the repository root, run the following check in a POSIX shell.

```sh
test -s index.html && test -s comp-sheet.html
```
