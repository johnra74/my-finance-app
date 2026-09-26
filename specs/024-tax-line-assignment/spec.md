# Feature Specification: Tax-line assignment and tax report

**Folder:** `024-tax-line-assignment`
**Status:** Drafted

## Problem

`Category.IsTaxRelated` is a boolean; nothing maps a category to a tax form line. At tax time the user exports and sorts data themselves.

## Solution

Add:
1. **Tax form mapping** — Each category can be assigned to a tax line (e.g., "1040 Schedule A Line 16" for medical expenses)
2. **Tax report** — Year-to-date summary by tax line, aggregating all transactions in mapped categories

Users can:
- Edit a category to add/change its tax mapping
- Run a tax report for any year, sorted by tax form
- Export the tax report as CSV/PDF

## Requirements

**FR-001** — A user can assign a category to a tax form line (or mark it "not tax-related").

**FR-002** — A category can be mapped to one US tax line (no cross-mapping).

**FR-003** — A tax report shows year-to-date totals for each mapped tax line, for any fiscal year.

**FR-004** — Tax report can be exported as CSV or PDF.

**NFR-001** — Tax lines are data-driven (not hard-coded), so international forms can be added later.

**SC-001** — A user can run a tax report for a year and see total medical expenses, charitable donations, and state taxes in under 3 seconds.

## Success scenarios

**1. Assign a category to a tax line**
- User edits the "Medical" category
- Sees a "Tax mapping" field with a dropdown
- Selects "1040 Schedule A Line 1" (medical expenses)
- Saves

**2. Tax report**
- User opens Reports, selects "Tax Summary"
- Enters year (2025)
- Sees table: Medical Expenses ($500), Charitable Contributions ($300), ...
- Clicks "Export as PDF"
- File downloads with totals and form references

## Assumptions

- Only US forms initially (1040, Schedule A, C, SE)
- One category per tax line (no splitting across lines)
- Categories are tagged at assignment time; historical changes don't recompute reports
