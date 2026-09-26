# Tasks: Tax-line assignment and tax report

**Spec:** `./spec.md` · **Plan:** `./plan.md`
**Status:** Drafted

- [ ] **T001** `TaxLine` and `TaxMapping` entities
  - Implements: `src/MyFinance.Core/Entities/TaxLine.cs`, `TaxMapping.cs`
  - TaxLine: Code (e.g., "1040SA1"), Description, Form, LineNumber
  - TaxMapping: CategoryId FK, TaxLineId FK
  - Requirement: FR-002

- [ ] **T002** EF migration, seed US tax lines
  - Implements: `src/MyFinance.Data/Migrations/<timestamp>_TaxLines.cs`
  - Seed: ~50 common US tax lines (1040, Schedule A, C, SE)
  - Requirement: FR-001

- [ ] **T003** `TaxReportService` (GetTaxSummaryAsync)
  - Implements: `src/MyFinance.Core/Reporting/TaxReportEngine.cs` or `src/MyFinance.Data/Services/TaxReportService.cs`
  - Method: GetTaxSummaryAsync(int year, CancellationToken) → IReadOnlyList<TaxLineTotal>
  - Requirement: FR-003

- [ ] **T004** Category editor tax line UI
  - Implements: Dropdown in category editor, fetch TaxLines from service
  - Requirement: FR-001

- [ ] **T005** Tax report page and export
  - Implements: `src/MyFinance.App/ViewModels/Pages/TaxReportViewModel.cs`
  - Export: CSV and PDF via spec 016 printing infrastructure
  - Requirement: FR-003, FR-004

- [ ] **T006** Unit tests
  - Implements: `tests/MyFinance.Core.Tests/Reporting/TaxReportEngineTests.cs`
  - Test: Year-to-date aggregation, multiple categories, empty report
  - Requirement: SC-001

- [ ] **T007** Schema version bump
