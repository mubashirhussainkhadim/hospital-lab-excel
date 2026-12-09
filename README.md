# Hospital Lab Manager (Excel)

A free laboratory management system that lives in one Excel file: pathology and diagnostic lab software for a small lab, with patient report format, billing, QC and reagent inventory. No macros, no install, no internet, no account.

Register patients, book tests and take payment, print receipts, enter results with automatic flags, print patient reports, track quality control, reagents and expenses, and see the day's figures on a dashboard.

Made with small Pakistani labs in mind: prices in PKR, Healthcare Commission and NTN fields, Sehat Card / Zakat / panel categories, JazzCash and Easypaisa payment modes, an Urdu line on report and receipt headings, and your own logo.

## Screenshots

Printed from the demo file (the lab name and logo are placeholders you replace).

| Patient report | Receipt |
|---|---|
| ![Patient report with flags](screenshots/report.png) | ![Receipt with payment and balance](screenshots/receipt.png) |

## Put your lab's name and logo on it

1. **Settings:** type your lab name, address, phone, tagline and registration number. They print on every report and receipt.
2. **Report** and **Receipt** sheets: right-click the round "YOUR LOGO HERE" picture, choose **Change Picture** and pick your logo (PNG or JPG, square works best). Do it once on each sheet. `logo-placeholder.png` is the picture it ships with.

## Two files

| File | Use |
|---|---|
| `Hospital_Lab_System.xlsx` | Empty. Use this for real patients. |
| `Hospital_Lab_DEMO.xlsx` | The same workbook with sample patients, orders and results so you can see how it works. |

## What is inside (21 sheets)

- **Daily work:** Dashboard, Patients, Orders, Receipt, Worksheet, Results, Report, Pending, CriticalLog, History
- **Management:** Reports (daily closing, monthly figures), QC with a Levey-Jennings chart, Reagents (stock and expiry), Expenses
- **Setup:** Settings, Tests (137 tests with prices), Parameters (408 parameters with reference ranges), Guide, VendorFeatures

Highlights: male/female reference ranges, critical value alerts and a log of who was informed, previous-result (delta) check, provisional vs final report until a pathologist signs off, panel discounts, outstanding balances, turnaround time and pending list, QC rules 1-2s / 1-3s / 2-2s.

## Quick start

1. Open `Hospital_Lab_System.xlsx` in Microsoft Excel 2010 or newer (Windows or Mac).
2. **Settings:** enter your lab name, address, pathologist, doctors, staff.
3. **Tests:** set your prices.
4. **Parameters:** your pathologist must check every unit, reference range and critical limit. The ranges shipped are a starting point, not medical advice.
5. Enter a few dummy patients as a trial run, print a report and a receipt, then clear the dummy rows.

The **Guide** sheet inside the file explains the daily routine step by step.

## Known limits (also written in the file)

- One user at a time. No logins or audit trail. Excel cannot enforce them, so keep daily backups.
- No machine (analyser) interface, no automatic SMS or email, no barcode printing.
- Capacity per file: 3000 patients, 3000 test lines, 8000 result rows. Start a new file when full.
- Never sort Orders or Results (use the filter arrows). Paste values only.
- Cells in the QC chart data that show `#N/A` are on purpose: they stop the chart drawing zeros for empty days.
- Tested by recalculating the workbook outside Excel with dummy data (flags, critical log, billing, report states, dashboard); it has not been validated by a laboratory. Do not report real patients before a pathologist has approved the reference ranges.

## Licence

MIT. Free to use, change and share.
