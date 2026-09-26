# Tasks: Cross-account search

**Spec:** `./spec.md` · **Plan:** `./plan.md`
**Status:** Drafted · **Coverage:** To be determined during implementation

- [ ] **T001** `SearchService` in Data layer
  - Implements: `src/MyFinance.Data/Services/SearchService.cs`
  - Method: SearchAsync(string payee, string memo, string number, Money? amount, IReadOnlyList<AccountType>? accountTypes)
  - Requirement: FR-001, FR-003

- [ ] **T002** Database query optimization
  - Index on Transaction.PayeeName, Transaction.Memo for performance
  - Requirement: NFR-001

- [ ] **T003** Unit tests for SearchService
  - Implements: `tests/MyFinance.Data.Tests/Services/SearchServiceTests.cs`
  - Test 50+ transactions, multiple accounts, transfer filtering
  - Requirement: SC-001, SC-002

- [ ] **T004** `GlobalSearchViewModel` and `GlobalSearchPage`
  - Implements: `src/MyFinance.App/ViewModels/Pages/GlobalSearchViewModel.cs`
  - Implements: `src/MyFinance.App/Views/Pages/GlobalSearchPage.xaml(.cs)`
  - Features: Search textbox, results grid, account type filters
  - Requirement: FR-001, FR-002, FR-003, FR-005

- [ ] **T005** Click result → navigate to register
  - Implements: Command in `GlobalSearchViewModel` that opens RegisterPageViewModel with the selected row
  - Requirement: FR-004

- [ ] **T006** Navigation integration
  - Implements: App.xaml.cs registration, main menu or toolbar button
  - Requirement: FR-001

- [ ] **T007** Input debouncing (500ms)
  - Implements: Delay in search execution
  - Requirement: NFR-001

- [ ] **T008** Empty state UI
  - Implements: Placeholder message when no search entered or no results
  - Requirement: FR-005

- [ ] **T009** Manual testing across account types
  - Test: Checking, Credit Card, Savings, Brokerage accounts
  - Requirement: SC-001
