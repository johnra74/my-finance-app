# Feature Specification: CSV statement import

**Folder:** `021-csv-statement-import`
**Status:** Drafted
**Input:** Banks that offer no OFX or QIF cannot be imported at all, forcing hand-entry forever. The parsing infrastructure exists (spec 004); only a column-mapping step is missing.

> A spec says **what** and **why**. No technology, no file names, no API shapes — those go in `plan.md`.

## Problem

Spec 004 built OFX and QIF importers, covering most US banks and many others. But some institutions — including some credit unions and international banks — offer only CSV or TSV exports. Users with those accounts today have no way to import; they must enter every transaction by hand, the opposite of Constitution principle 2 ("The user's time is precious").

This is the **most-requested missing feature** in gaps ranked by user impact.

## Solution

Add a **column-mapping wizard** that lets a user:

1. Upload a CSV or TSV file from any bank (no schema lock-in)
2. Tell the system which columns hold **date**, **payee/description**, **amount**, and (optionally) **running balance**
3. Specify whether amounts are signed (positive=deposit, negative=payment) or split across debit/credit columns
4. Review a preview of the first few rows as they would be parsed
5. Import into the account, applying the same dedupe, sign-check, and payee-cleanup rules as OFX/QIF

The mapping is **saved per bank** so the next import from the same source reuses it.

## Scope

### In scope
- CSV/TSV parsing with auto-detection of delimiter
- Column mapping wizard (date, payee, amount, optional balance/debit/credit)
- Preview before import
- Reusable per-bank mappings
- Integration with existing dedupe and payee-cleanup (spec 004)
- Sign-check rules applied (spec 004)

### Out of scope
- Automatic bank detection or automatic column inference (too error-prone)
- Custom transformation functions per column
- Transaction category suggestion during import (handled by spec 005 afterwards)
- Scheduled import automation

## Requirements

**FR-001** — A user can upload a CSV or TSV file and map its columns to the statement importer's model (date, description, amount, optional balance).

**FR-002** — The system offers three amount layouts: signed (one column), or split debit/credit (two columns), and lets the user specify which.

**FR-003** — The user can specify the date format (or have the system infer it from a sample row).

**FR-004** — A preview shows the first 3–5 rows as they would import: parsed date, payee, amount, and running balance if provided.

**FR-005** — Once configured, the mapping is saved and offered again for the same bank on the next import, with a "use this mapping" button.

**FR-006** — Imported transactions go through the same dedupe (spec 004, FR-001), payee cleanup (spec 004, FR-002), and sign-check (spec 004, FR-003) as OFX/QIF imports.

**NFR-001** — The column mapping is stored in the book, not locally, so it travels with the backup and is available on other machines.

**SC-001** — A user can import 50 rows from a real bank CSV in under 30 seconds (including the mapping wizard if new).

**SC-002** — The mapping wizard catches and reports common mistakes: empty file, no rows, unmatched date format, amount column that does not parse as numbers.

## Success scenarios

**1. First import from a new bank**
- User exports a CSV from their bank
- Opens the import dialog, uploads the file
- System shows a preview of raw columns
- User clicks on the date column, selects the date format
- Clicks on the payee column
- Clicks on the amount column, selects "signed" or "debit/credit"
- Optionally provides a bank name ("Chase Checking") for future reference
- Sees a preview of 3 rows parsed correctly
- Clicks "Import"
- Transactions appear in the account, deduplicated and cleaned

**2. Second import from the same bank**
- User exports a new CSV
- Opens the import dialog, uploads
- System offers "Use the Chase Checking mapping from last time?" — a single click
- Preview shows the rows as they will import
- Clicks "Import"

**3. Malformed file**
- User uploads a file with no transaction rows
- System shows "This file has no data rows" and asks to check the file
- User corrects and re-uploads

## Assumptions

- The CSV will use a single consistent date format per file (the user knows the format, or we can infer it from a sample)
- The CSV has a header row or the user can specify which row starts the data
- Amounts are either all positive (with a sign) or split across debit/credit columns — not three-column (debit/credit/fee) layouts
- The import does **not** attempt automatic column inference — the user must click each column

## Clarifications (asked / assumed)

*Recorded as they are resolved during implementation. For now: assuming the simpler scoping above.*
