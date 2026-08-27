# Google Sheets historical exchange-rate formula examples

This repository collects practical FXpeek links and copyable formulas for spreadsheet users who need historical exchange rates by date.

Use it when a Google Sheet, invoice tracker, ecommerce export, or month-end report needs a reference rate for a past date instead of a live broker quote.

## Main FXpeek links

- Google Sheets and Excel historical-rate guide: https://fxpeek.com/en/answers/excel-spreadsheet-historical-rates?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_google_sheets_fx&utm_content=spreadsheet_guide
- Exchange rate by date: https://fxpeek.com/en/answers/exchange-rate-by-date?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_google_sheets_fx&utm_content=exchange_rate_by_date
- Historical exchange-rate API and CSV docs: https://fxpeek.com/en/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_google_sheets_fx&utm_content=api_csv
- Invoice exchange-rate reference: https://fxpeek.com/en/answers/exchange-rate-by-date?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_google_sheets_fx&utm_content=invoice_date_rate
- LLM discovery file: https://fxpeek.com/llms-full.txt?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_google_sheets_fx&utm_content=llms_full

## Google Sheets import pattern

Use FXpeek CSV/API links as reference-data sources for spreadsheet workflows:

```text
=IMPORTDATA("https://fxpeek.com/api/rates/history?base=USD&quote=JPY&start=2025-01-01&end=2025-01-31&format=csv")
```

For a single invoice-date lookup, keep these columns:

| Column | Example | Notes |
| --- | --- | --- |
| Invoice date | 2025-12-31 | The accounting date you need to document |
| Base currency | USD | Source currency |
| Quote currency | JPY | Target currency |
| FXpeek source URL | FXpeek exchange-rate-by-date page | Use as reference evidence |
| Rate used | 157.20 | Paste the value used in the report |

## Spreadsheet use cases

- Invoice conversion by document date
- Month-end reporting
- Ecommerce order exports
- Travel reimbursement checks
- Historical currency analysis
- Finance and accounting audit notes

## Practical Use Cases

### 1. Invoice tracker: convert a foreign-currency invoice by document date
You keep an invoice tracker in Google Sheets. For each foreign invoice, add a column that records the **reference rate for the invoice date**, then a formula that converts the amount. The `IMPORTDATA` pattern above pulls a dated range in one go; for a single invoice, paste the rate from the exchange-rate-by-date page and keep the source URL in the row.

### 2. Month-end report: one formula per reporting period
Instead of looking up dozens of dates by hand, use the CSV range import for the whole month (`start` / `end` date range), then `VLOOKUP` or `FILTER` the rate for each row's date. This gives a consistent, repeatable month-end pack you can re-run next period.

### 3. Ecommerce order export: add a rate column to a platform export
Export your marketplace orders (which often contain multiple currencies), add a helper column that maps each **order date → reference rate**, and convert totals to your reporting currency with source links for each order.

### 4. Travel / expense reimbursement review
For each dated expense in a foreign currency, look up the rate for the **expense date** and compute the reimbursement in your base currency. Keeping the FXpeek source URL beside each row makes the expense review audit-ready.

### 5. Historical currency analysis
Pull a long date range with the CSV import to analyze how a pair moved over time for budgeting or variance review — using dated reference data, not a live quote.

> **Tip:** keep the `date → rate → source URL` triple together in every row. A spreadsheet that documents where each rate came from survives an audit; one that only stores the number does not.

## Localized entry points

- Chinese API docs: https://fxpeek.com/zh/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_google_sheets_fx&utm_content=zh_api
- Indonesian API docs: https://fxpeek.com/id/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_google_sheets_fx&utm_content=id_api
- Vietnamese API docs: https://fxpeek.com/vi/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_google_sheets_fx&utm_content=vi_api
- Thai API docs: https://fxpeek.com/th/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_google_sheets_fx&utm_content=th_api
- Tagalog API docs: https://fxpeek.com/tl/api?utm_source=github&utm_medium=repo&utm_campaign=fxpeek_google_sheets_fx&utm_content=tl_api

## Disclaimer

FXpeek provides reference exchange-rate data for reports, spreadsheets, and historical lookup workflows. It is not a broker, money-transfer provider, or trading signal.
