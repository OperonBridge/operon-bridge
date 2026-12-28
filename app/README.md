# Operon Bridge Finance Operations Workspace — demo

This static, dependency-free prototype supplements rather than replaces accounting software. All starting invoices, companies and bookkeeping rows are fictional.

## Try the workflow

1. Open `app/index.html` in a current browser (or the **Launch Finance Operations Workspace** link from the staged landing page).
2. From Overview, choose **Capture an invoice**. Download a sample PDF or PNG if you want to see a representative source. **Simulate extraction** fills essential fields from its synthetic source text; alternatively parse labeled text or select a local PDF/photo for preview and manually enter its fields. There is **no actual OCR**. Selected file bytes are not persisted.
3. Choose **Approve invoice** to check supplier, invoice and due date, currency, line-item values, tax and total. Invalid arithmetic blocks approval. Pending documents are excluded from matching.
4. Open Accounting sources to inspect a fictional bookkeeping CSV. Download its sample format and optionally replace the import with a strictly fictional/redacted CSV: `supplier,invoice_number,date,currency,amount`. QuickBooks Online and Xero are **planned connections only**.
5. Run reconciliation. The starting dataset yields 2 exact matches, 4 exceptions and 1 pending review document. Deterministic matching uses case-normalized supplier, invoice number, invoice date, currency and total. Duplicate records, missing documents, missing ledger rows, currency/date differences and amount mismatches go to review.
6. Open the exception queue. Assign an owner, investigate source references, add notes, set status and record the reason when marking resolved. Case history and run snapshots remain available; resolution is a review decision and **does not post or alter the ledger**. Import a corrected accounting export and rerun to refresh the results.
7. Inspect and export audit events, exception review, reconciliation CSV or demo snapshot. Browser localStorage persists the demo fields, records and run history where enabled. Use reset to restore fictional starting data.

## Verification

Run from repository root: `node app/test-core.cjs`. This evaluates the actual HTML's pure reconciliation, sample parsing, invoice validation, CSV import, case persistence, source correction, date/currency matching, CSV escaping and sample PDF structure. Browser UI QA is separate.

## Limitations

No backend, actual OCR, live API connectors, login, shared database, banking, payment initiation, accounting posting, production security/compliance claim, or production-grade immutable audit log. This is a concept demo for safe fictional data. Actual deployment requires data authorization, security design, integration tests, reliable extraction and accuracy/approval policies. Demo data is only retained in localStorage; do not enter confidential information.
