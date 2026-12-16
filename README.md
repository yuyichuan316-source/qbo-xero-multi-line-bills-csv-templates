# 2026 QuickBooks Online & Xero Multi-Line Supplier Bills CSV Templates

Free, ready-to-import CSV templates and Excel math-verification formulas for bookkeepers, construction estimators, and AP teams importing 30–60 line supplier bills (lumber yards, hardware stores, plumbing/electrical wholesalers, foodservice distributors) into **QuickBooks Online**, **Xero**, or **Excel**.

> Want to extract multi-page supplier PDFs directly into these exact CSV schemas with automatic code-level math checks (`Qty × Unit Price = Line Total`)? Try **[LineItemFlow](https://lineitemflow.com/convert/pdf-invoice-line-items-to-quickbooks-csv)** (5 real PDF pages free, no signup).

---

## Included Templates

- [`qbo-multi-line-bills-template.csv`](./qbo-multi-line-bills-template.csv) — Multi-line Bills CSV for **QuickBooks Online Canada, UK, Australia (Essentials+)** & **US QBO Advanced / SaasAnt / Transaction Pro**
- [`xero-multi-line-bills-template.csv`](./xero-multi-line-bills-template.csv) — Multi-line Bills CSV for **Xero (All Regions & Plans)** with regional `*TaxType` reference

---

## 1. QuickBooks Online Multi-Line Import Rules (2026)

1. **Check regional native support**: Canadian, UK, and Australian QBO (`Essentials+`) and US `QBO Advanced` support native Bills CSV import (`Settings -> Import Data -> Bills`). US QBO Simple Start/Essentials/Plus require SaasAnt or Transaction Pro (or Excel export).
2. **How QBO groups multiple lines into 1 bill**: Repeat the exact same `Bill No.`, `Supplier`, `Bill Date`, and `Due Date` on every consecutive row belonging to the same invoice.
3. **Avoid import rejections**: Strip currency symbols (`$`, `£`) from `Line Amount`, use `YYYY-MM-DD` dates, and match `Account` names verbatim to your Chart of Accounts.

---

## 2. Xero Regional `*TaxType` Reference Table

| Region | Standard Taxable Expense `*TaxType` | Tax-Free / Exempt `*TaxType` |
| :--- | :--- | :--- |
| **Australia (AU)** | `GST on Expenses` | `GST Free Expenses` |
| **United Kingdom (UK)** | `20% (VAT on Expenses)` | `Zero Rated Expenses` / `No VAT` |
| **New Zealand (NZ)** | `15% GST on Expenses` | `Zero Rated Expenses` |
| **United States (US)** | `Tax on Purchases` | `Tax Exempt (0%)` |

---

## 3. Excel Line-Item Math Audit Formula (Catch Silent OCR Errors)

Before importing any OCR-extracted supplier CSV into QuickBooks or Xero, paste this formula into a helper column (`F2`, assuming `C2`=Qty, `D2`=Unit Price, `E2`=Line Total):

```excel
=IF(ABS(ROUND(C2*D2, 2) - E2) > 0.01, "MISMATCH: " & TEXT(E2 - C2*D2, "0.00"), "OK")
```

Check the subtotal invariant at the bottom:

```excel
=IF(ABS(SUM(E2:E50) - StatedSubtotal) > 0.01, "SUBTOTAL MISMATCH", "BALANCED")
```

---

## Free Converters & Video Walkthrough

- **PDF Invoice Line Items → QuickBooks Online CSV**: https://lineitemflow.com/convert/pdf-invoice-line-items-to-quickbooks-csv
- **Multi-Page PDF Invoice → Math-Verified Excel**: https://lineitemflow.com/convert/multi-page-pdf-invoice-to-excel-line-items
- **Supplier Bill PDF → Xero CSV (AU/UK/NZ/US TaxType Presets)**: https://lineitemflow.com/convert/supplier-bill-pdf-to-xero-csv
- **Flat-Pricing Dext Alternative ($0 Extra Per Client)**: https://lineitemflow.com/convert/dext-alternative-flat-pricing
- **30-Second Video Walkthrough**: https://youtu.be/SwNpb38-hok
