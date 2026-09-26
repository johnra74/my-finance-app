# Implementation Plan: Tax-line assignment and tax report

**Spec:** `./spec.md` · **Status:** Drafted

## Architecture

Add `TaxMapping` (CategoryId, TaxLineId, TaxLineCode) and `TaxLine` (Code, Description, Form, LineNumber). Tax report queries transactions by year, groups by mapped category, sums by tax line.

## Phases

- [ ] **T001** `TaxLine` and `TaxMapping` entities
- [ ] **T002** EF migration, seed US tax lines
- [ ] **T003** `TaxReportService` (GetTaxSummaryAsync by year)
- [ ] **T004** UI: Category editor tax line dropdown
- [ ] **T005** Tax report page and export (PDF/CSV)
- [ ] **T006** Unit tests
- [ ] **T007** Schema version bump
