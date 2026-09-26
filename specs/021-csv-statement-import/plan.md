# Implementation Plan: CSV statement import

**Spec:** `./spec.md` · **Status:** Drafted

## Architecture

The import path already uses `StatementImporter` (spec 004) to dedupe, clean payees, and check signs. CSV will add a new parser alongside OFX and QIF, taking its output to the same post-processing. The column mapping is a book-level setting (persisted in the database alongside import rules, spec 005).

### New concepts

**CsvMapping** — Per-account, per-bank record of column indices and date format:
- `BankName` (user-provided label, e.g. "Chase Checking")
- `DateColumnIndex`, `DateFormat` (e.g. "M/d/yyyy")
- `PayeeColumnIndex`
- `AmountColumnIndex` (if signed) OR `DebitColumnIndex` + `CreditColumnIndex`
- `BalanceColumnIndex` (optional)
- `DelimiterChar` (inferred during upload)

**CsvParser** — Stateless: takes a file path, a `CsvMapping`, returns `IReadOnlyList<ParsedStatement>` (the same type OFX/QIF use).

### Persistence

**Table:** `CsvMappings` (in the book schema)
- `Id` (PK)
- `AccountId` (FK to Accounts)
- `BankName` (nvarchar)
- `DateColumnIndex`, `PayeeColumnIndex`, `AmountColumnIndex`, `DebitColumnIndex`, `CreditColumnIndex`, `BalanceColumnIndex` (all int?, -1 = unmapped)
- `DateFormat` (nvarchar)
- `DelimiterChar` (char)

### WPF flow

1. Import dialog → "Choose source" → select CSV file (or OFX/QIF as before)
2. If CSV: show "Configure columns" step
   - Display raw CSV preview (3 rows, all columns)
   - User clicks each column header to assign it (date, payee, amount, balance)
   - Dropdown for date format (or "auto-detect")
   - Dropdown for amount layout (signed / debit+credit)
   - "Use a saved mapping" button if one exists for this account
3. Preview step (as before) — show 3 rows as parsed
4. Import step (as before) — apply dedupe, payee cleanup, sign-check

## Phases

### Phase 1 — Data model and persistence
- [ ] **T001** Add `CsvMapping` entity to Core/Data
- [ ] **T002** Create EF Core migration for `CsvMappings` table
- [ ] **T003** Implement `CsvMappingService` (FindByAccountAsync, SaveAsync, DeleteAsync)

### Phase 2 — Parsing
- [ ] **T004** Implement `CsvParser` (simple CSV/TSV reader, respect quoted fields)
- [ ] **T005** Implement date format inference / parsing (handle MM/dd/yyyy, dd/MM/yyyy, M/d/yy, etc.)
- [ ] **T006** Implement amount parsing (signed or debit/credit columns)
- [ ] **T007** Unit tests for `CsvParser` with sample CSVs (US format, EU format, edge cases)

### Phase 3 — Import service integration
- [ ] **T008** Extend `ImportService.ImportStatementAsync` to accept CSV path + mapping
- [ ] **T009** Route CSV through the existing `StatementImporter` dedupe/cleanup/sign-check pipeline
- [ ] **T010** Unit tests for CSV → dedupe → statement equivalence (compare with OFX path)

### Phase 4 — WPF UI
- [ ] **T011** New dialog: `CsvMappingEditorViewModel` and `CsvMappingEditorWindow`
   - Accept CSV file upload
   - Display raw data preview
   - Clickable column headers to assign roles
   - Date format dropdown + auto-detect
   - Amount layout selector
- [ ] **T012** Update `ImportStatementViewModel` to route CSV files to the mapping editor
- [ ] **T013** Implement "use saved mapping" shortcut in the dialog
- [ ] **T014** Manual testing: import from 3 real bank CSVs (US, EU, credit card)

### Phase 5 — Polish
- [ ] **T015** Error messages for malformed files (no rows, unparseable dates, amounts)
- [ ] **T016** Schema version bump and migration validation (spec 017)

## Known risks

1. **Date format inference** — User-provided formats are fragile; sample rows help but edge cases exist. Mitigated by always showing a preview first.
2. **Encoding** — Banks often use UTF-8 or Windows-1252; BOM detection needed. Use `System.Text.Encoding.GetEncoding(...)` to sniff.
3. **Column picker UX** — Clicking columns can be error-prone on a grid; consider drag-and-drop or dropdown selectors instead.

## Notes

- Delimiter detection: try comma first; if all rows have fewer delimiters than the header, try semicolon or tab.
- Quote handling: RFC 4180 (fields may contain newlines if quoted).
- No auto-inference of columns — user must click; spec trades UI work for safety (Constitution principle 1: "Correctness is not negotiable").
