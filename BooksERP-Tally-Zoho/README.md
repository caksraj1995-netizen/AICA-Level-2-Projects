# BooksERP — Tally-style books + Zoho-style ERP

Single-file, offline web app. Open `index.html` in a browser (data is saved in the browser's local storage).
Use **Settings → Load sample data** to explore, **Settings → Download backup** to save your data.

**Accounting core (Tally-like):** double-entry ledgers and groups, Sales / Purchase / Credit Note / Debit Note /
Receipt / Payment / Contra / Journal vouchers, Day Book, Ledger statements, Trial Balance, Profit & Loss
(with opening/closing stock), Balance Sheet.

**ERP modules (Zoho-like):** dashboard, customers and vendors, items and inventory (weighted-average stock,
low-stock alerts), GST invoices with print view, receivables / payables ageing.

**GST:** CGST/SGST vs IGST by place of supply, GSTR-1 summary (B2B, B2C, credit notes, HSN) with CSV export,
GSTR-3B summary with ITC set-off.

**Tally XML (Settings → Tally XML exchange):**
- *Export* masters (groups, ledgers with GSTIN/state/opening, stock items with HSN/GST, units) and vouchers (all eight types, with stock-item lines and GST ledgers) in Tally's import format. In Tally: Import Data → masters first, then vouchers.
- *Import* a Tally XML file (UTF-8 or UTF-16) with a review screen before anything is saved. Debtor/creditor ledgers become customers/vendors; Tally groups map to the built-in groups. Sales/Purchase/Credit/Debit notes are rebuilt as stock + GST invoices when their amounts reconcile; otherwise (e.g. freight lines, mixed-rate maths that doesn't tie) they are booked as journals with exact amounts. Duplicates (same type + number) are skipped.
- Round trip (export → import into empty books) reproduces every ledger balance, stock value, profit and GST total.
- Import limits: one financial year; Tally sales/purchase ledgers are merged into Sales / Purchases; orders, cost centres, bill-wise allocations, batches and godowns are ignored. Not tested against a live Tally install.

Not included yet: TDS, e-invoicing / e-way bill, bank reconciliation, multi-user, multi-company.
