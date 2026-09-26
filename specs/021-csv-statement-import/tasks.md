# Tasks: CSV statement import

**Spec:** `./spec.md` · **Plan:** `./plan.md`
**Status:** Drafted · **Coverage:** To be determined during implementation

`[ ]` outstanding · `[P]` may run in parallel with its neighbours.

## Phase 1 — Data model and persistence

- [ ] **T001** `CsvMapping` entity in Core/Entities
  - Implements: `src/MyFinance.Core/Entities/CsvMapping.cs`
  - Properties: BankName, DateColumnIndex, PayeeColumnIndex, AmountColumnIndex, DebitColumnIndex, CreditColumnIndex, BalanceColumnIndex, DateFormat, DelimiterChar
  - Requirement: FR-001, FR-005

- [ ] **T002** EF Core migration for `CsvMappings` table
  - Implements: `src/MyFinance.Data/Migrations/<timestamp>_CsvMappings.cs`
  - Requirement: FR-005

- [ ] **T003** `CsvMappingService` (Find, Save, Delete)
  - Implements: `src/MyFinance.Data/Services/CsvMappingService.cs`
  - Methods: FindByAccountAsync(int accountId), SaveAsync(CsvMapping), DeleteAsync(int id)
  - Requirement: FR-005, NFR-001

## Phase 2 — Parsing

- [ ] **T004** `CsvParser` (CSV/TSV reader)
  - Implements: `src/MyFinance.Import/Csv/CsvParser.cs`
  - Method: ParseAsync(string filePath, CsvMapping mapping) → IReadOnlyList<ParsedStatement>
  - Handle quoted fields, newlines in quoted fields, BOM detection
  - Requirement: FR-001

- [ ] **T005** Date format inference and parsing
  - Implements: Method in `CsvParser` or separate `DateFormatInference.cs`
  - Supported formats: M/d/yyyy, MM/dd/yyyy, d/M/yyyy, dd/MM/yyyy, M/d/yy, dd/MM/yy, yyyy-MM-dd
  - Requirement: FR-003

- [ ] **T006** Amount parsing (signed or debit/credit)
  - Implements: Method in `CsvParser`
  - Support: Signed (5.00, -5.00, (5.00)), Debit+Credit columns
  - Requirement: FR-002

- [ ] **T007** Unit tests for `CsvParser`
  - Implements: `tests/MyFinance.Import.Tests/Csv/CsvParserTests.cs`
  - Test: US date format (M/d/yyyy), EU (dd/MM/yyyy), semicolon-delimited, quoted fields with commas/newlines, amounts in parentheses, debit/credit columns
  - Requirement: SC-002

## Phase 3 — Import service integration

- [ ] **T008** Extend `ImportService` to route CSV to parser
  - Implements: Addition to `src/MyFinance.Data/Services/ImportService.cs`
  - Method: ImportStatementAsync(..., csvPath: string?, csvMapping: CsvMapping?) 
  - Requirement: FR-001, FR-006

- [ ] **T009** CSV path through dedupe/cleanup pipeline
  - Implements: Ensure `CsvParser` output matches `ParsedStatement` shape, feeds to `StatementImporter`
  - Requirement: FR-006

- [ ] **T010** Integration tests (CSV equivalence with OFX)
  - Implements: `tests/MyFinance.Data.Tests/Services/ImportServiceTests.cs` additions
  - Test: Import same statement as OFX and CSV, verify identical dedupe results
  - Requirement: FR-006

## Phase 4 — WPF UI

- [ ] **T011** `CsvMappingEditorViewModel` and `CsvMappingEditorWindow`
  - Implements: `src/MyFinance.App/ViewModels/Dialogs/CsvMappingEditorViewModel.cs`
  - Implements: `src/MyFinance.App/Views/Dialogs/CsvMappingEditorWindow.xaml(.cs)`
  - Features: File upload, raw data preview (3 rows), clickable columns, date format dropdown, amount layout selector
  - Requirement: FR-001, FR-003, FR-004

- [ ] **T012** Update `ImportStatementViewModel` for CSV routing
  - Implements: Modification to `src/MyFinance.App/ViewModels/Dialogs/ImportStatementViewModel.cs`
  - Show "Configure columns" step when CSV is selected
  - Requirement: FR-001

- [ ] **T013** "Use saved mapping" shortcut
  - Implements: Button/dropdown in `CsvMappingEditorViewModel` that loads previous mappings for the account
  - Requirement: FR-005

- [ ] **T014** Manual testing on Windows
  - Test: Import from 3 real bank CSVs (US checking, EU account, credit card)
  - Verify: Dates parse, amounts correct, dedupe works
  - Requirement: SC-001

## Phase 5 — Polish

- [ ] **T015** Error handling and messages
  - Implements: Validation in `CsvParser` and dialog
  - Errors: Empty file, no rows, unparseable dates, non-numeric amounts
  - Requirement: SC-002

- [ ] **T016** Schema version bump (spec 017)
  - Implements: Update `BookSchema.Current` in `src/MyFinance.Data/Schema/BookSchema.cs`
  - Requirement: FR-005, NFR-001

## Requirements coverage

| Requirement | Tasks | State |
|---|---|---|
| FR-001 | T001, T004, T008, T011, T012 | ⏳ |
| FR-002 | T006, T011 | ⏳ |
| FR-003 | T005, T011 | ⏳ |
| FR-004 | T011 | ⏳ |
| FR-005 | T002, T003, T013 | ⏳ |
| FR-006 | T008, T009, T010 | ⏳ |
| NFR-001 | T003, T016 | ⏳ |
| SC-001 | T014 | ⏳ |
| SC-002 | T007, T015 | ⏳ |
