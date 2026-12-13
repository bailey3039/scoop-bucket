# scoop-bucket

[Scoop](https://scoop.sh/) bucket for CSV Cleaner Lite (free, up to 50 rows):
clean messy CSV files locally — trim whitespace, drop empty rows, remove
duplicate rows, and lowercase email columns. No uploads.

## Install

```powershell
scoop bucket add bailey3039 https://github.com/bailey3039/scoop-bucket
scoop install csv-cleaner
csv-cleaner messy.csv -o cleaned.csv
```

## Free lite vs full toolkit

This bucket installs the free lite CLI (single-file cleaner, 50-row limit).

The full CSV Cleaner Toolkit ($19) adds the browser tool suite
(delimiter conversion, column extract/reorder, merge/split, find-replace,
and more): https://payhip.com/b/QKy7D?utm_campaign=scoop_bucket

Also available via winget (PR in review), Homebrew
(`brew tap bailey3039/tap && brew install csv-cleaner`),
PyPI (`pip install csv-cleaner-lite`), and crates.io
(`cargo install csv-cleaner-lite`).

Bundle: InvoiceSheet + CSV Cleaner Toolkit $39 https://bailey3039.gumroad.com/l/pfjeif?utm_source=github&utm_medium=referral&utm_campaign=bundle_cross_sell

## InvoiceSheet Lite

Convert a folder of supplier invoice PDFs into one clean Excel workbook
locally (free lite tier, up to 10 PDF files per run). No uploads.

```powershell
scoop bucket add bailey3039 https://github.com/bailey3039/scoop-bucket
scoop install invoicesheet-lite
invoicesheet-lite .\my-invoices -o invoices.xlsx
```

Requires Python (installed automatically as a Scoop dependency); the
manifest installs the `pypdf` and `openpyxl` libraries into the app folder.

Full InvoiceSheet ($29 one-time): https://payhip.com/b/RpDMK?utm_campaign=scoop_bucket
