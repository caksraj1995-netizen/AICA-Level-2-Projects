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

## TDS tracking

- Section master (194C, 194H, 194I, 194J, 194A, 194Q, 194T) with editable rates and thresholds (Settings of the TDS page → *Sections & rates*). The defaults are for convenience; confirm them against the current Income-tax Act and CBDT notifications.
- PAN, deductee type (individual/HUF vs others) and a default TDS section on every vendor. A missing PAN raises the rate to the no-PAN rate (s.206AA, 20% by default).
- Deduct on a **purchase bill** (TDS is calculated on the taxable value, credited to *TDS Payable – section*, and the vendor is credited the net amount) or on a **payment voucher** (per-row section and deductee).
- Threshold logic: once the single-payment or annual limit is crossed, TDS is caught up on the cumulative amount (194Q: only on the excess). The amount stays editable.
- TDS page: deduction register, quarterly 26Q-style summary (CSV), deposits against due dates (7th of next month, 30 April for March) with overdue flags, challan recording (BSR code, challan no., interest and late fee), threshold tracker, and TDS deducted by customers (*TDS Receivable*, entered on receipts).
- Tally XML: vendor PAN is exported and imported, and TDS ledgers travel as normal ledgers. A purchase bill with TDS re-imports as a journal, so the TDS register is not rebuilt from an import.

## Bank reconciliation

- **Bank Reconciliation** page per bank account: balance per books → less deposits not yet credited → add cheques not yet presented → expected bank balance, compared with the closing balance on your statement (difference shown, or *Reconciled*).
- Tick each entry that appears on the bank statement; the bank date is editable and cannot be before the voucher date. Entries cleared after the reconcile date are still treated as outstanding on that date.
- **Import statement (CSV):** finds the Date and Debit/Credit (or Amount, optional Dr/Cr) columns, matches lines to un-cleared entries by exact amount and nearest date, shows what is not in your books (charges, interest), and marks matches as cleared on your confirmation. Dates in dd/mm/yyyy, dd-Mon-yyyy and yyyy-mm-dd are read.
- Export CSV / print of the reconciliation statement. Editing the date or amount of an entry already marked cleared shows a reminder to recheck it. Clearing dates are kept in backups but are not part of the Tally XML.

Not included yet: Form 26Q/27Q file (FVU) generation, lower-deduction certificates, TCS, e-invoicing / e-way bill, bank reconciliation, multi-user, multi-company.
