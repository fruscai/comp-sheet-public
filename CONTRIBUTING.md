# Contributing to Comp Sheet

Open `index.html` and `comp-sheet.html` separately. Enter the same fictional sale twice, change one adjustment rate and compare the resulting amounts. Report the input numbers and the expected difference. Omit addresses and client records. The shell check compares the two files byte for byte.

From the repository root, run the following check in a POSIX shell.

```sh
test -s index.html && cmp index.html comp-sheet.html
```

## What to include in a change

For a rate change, include the original rate, new rate and one independently computed expected adjustment. Verify both entry pages.

Include the revision you tested and the first failing step. See [setup and troubleshooting](README.md) and [security guidance](SECURITY.md).
