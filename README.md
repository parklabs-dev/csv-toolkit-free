# Park Labs CSV Toolkit (free)

Split, merge and preview CSV files **100% offline**. Your files never leave your computer: everything runs inside your browser, with no uploads, no network calls and no analytics.

The free edition is a single file, `csv-toolkit.html`. Pro ($9, a separate download) adds more split modes, merging files with different headers, duplicate removal, comparing two files, cleaning, bank-export conversion and a command-line version.

## What the free version does

- **Open CSV files** by drag and drop or the file picker (several at once).
- **Preview** the first 100 rows, with row and column counts.
- **Auto-detects the delimiter** (comma, semicolon, tab or pipe) and handles **UTF-8 files with or without a BOM**.
- **Split by row count**: choose how many data rows go in each part. The header row is repeated in every part, and all parts download together as one ZIP file.
- **Merge** several CSV files that have identical headers (same column names in the same order), in the order listed.
- **Warnings** for rows with a different number of columns than the header ("ragged" rows) and for files that do not look like valid UTF-8.

Quoted fields (commas, quotes and line breaks inside quotes) are handled correctly. Files are read in slices, so large files are parsed piece by piece instead of all at once.

## How to use

1. Download `csv-toolkit.html`.
2. Double-click it to open it in your browser. No installation and no internet connection needed.
3. Drop your CSV files onto the page.
4. Click a file name to preview it.
5. **Split:** pick the file, enter "Rows per part", then click **Split and download ZIP**.
6. **Merge:** add two or more files with the same headers, then click **Merge and download CSV**.

Output files use the same delimiter as the input, and keep a UTF-8 BOM if the input had one (this helps Excel show accented and non-Latin text correctly). Line endings in output files are CRLF.

### Browser support

Tested in Chrome; should work in modern browsers. The page includes a Content Security Policy that blocks network connections.

### Limits

- The whole result (all split parts or the merged file) is held in memory before download, so the practical limit depends on your browser and available RAM.
- The free version reads UTF-8 text. Files in other encodings (for example Windows-1252) may show replacement characters; a warning is shown when this is detected. The Pro **Clean** tool converts Windows-1252 and UTF-16 files to UTF-8.
- Header matching for free merges is exact, including case and order.

## Free vs Pro

| Feature | Free | Pro ($9) |
|---|---|---|
| Preview first rows, row/column counts, ragged-row warning | Yes | Yes |
| Split by row count (ZIP) | Yes | Yes |
| Merge files with identical headers | Yes | Yes |
| Split by file size, by column value, by date (day/month/year), or into N equal parts | Pro | Yes |
| Merge files with different headers (column mapping, all columns kept) | Pro | Yes |
| Remove duplicate rows (whole row or key columns, keep first or last) | Pro | Yes |
| Compare (diff) two CSV files by key: added, removed, changed | Pro | Yes |
| Clean: trim spaces, convert encoding to UTF-8, normalize line endings, remove empty rows | Pro | Yes |
| Bank CSV export to budget tracker rows | Pro | Yes |
| Command-line version (Node.js) | Pro | Yes |

In the free version, each Pro feature is shown with a **Pro** button that opens the Pro checkout: https://parklabs-checkout-mainnet.ops-checkout.workers.dev

**Get Pro ($9):** https://parklabs-checkout-mainnet.ops-checkout.workers.dev

## CSV Toolkit Pro

Pro is a separate single-file download, `csv-toolkit-pro.html`, plus the command-line edition `csv-toolkit-cli.js` (needs Node.js 18 or newer). Pro is licensed to the buyer for personal use. No sharing, redistribution or resale.

Command-line examples:

```
node csv-toolkit-cli.js split big.csv --rows 100000
node csv-toolkit-cli.js split big.csv --size 10MB --zip parts.zip
node csv-toolkit-cli.js split sales.csv --column region
node csv-toolkit-cli.js split sales.csv --date order_date --by month
node csv-toolkit-cli.js split big.csv --parts 4
node csv-toolkit-cli.js merge jan.csv feb.csv --map "feb.csv:full_name=name"
node csv-toolkit-cli.js dedupe customers.csv --keys email --keep last
node csv-toolkit-cli.js diff old.csv new.csv --key id
node csv-toolkit-cli.js clean export.csv --lf
node csv-toolkit-cli.js bank statement.csv
```

## Privacy

100% offline: your files are read and processed locally in your browser (or by Node.js for the command-line edition). The toolkit makes no network requests, uploads nothing, and includes no analytics or tracking. You can confirm this in your browser's developer tools (Network tab), or by disconnecting from the internet before use.

## Support

Open an issue in the public GitHub repository for bug reports or questions about the free or Pro edition. Please do not include personal or sensitive CSV data in issue reports.


## License

The MIT License applies to the free version only. See [LICENSE](LICENSE). The Pro edition is licensed to the buyer for personal use, with no sharing, redistribution or resale; see `release-pro/LICENSE-Pro.txt` in the Pro download. The third-party components keep their own MIT licenses.

## Credits and third-party licenses

- [Papa Parse](https://www.papaparse.com/) 5.7.2, MIT License, Copyright (c) 2015 Matthew Holt. Used for CSV parsing and writing. License text: [vendor/LICENSE-papaparse.txt](vendor/LICENSE-papaparse.txt).
- [JSZip](https://stuk.github.io/jszip/) 3.10.2, dual-licensed MIT or GPL-3.0-or-later; used here under the MIT License. Used to build ZIP downloads. License text: [vendor/LICENSE-jszip.txt](vendor/LICENSE-jszip.txt).

Both libraries are vendored unmodified in `vendor/`.
