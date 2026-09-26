# Implementation Plan: Cross-account search

**Spec:** `./spec.md` · **Status:** Drafted

## Architecture

Reuse the `RegisterFilter` and search logic from spec 002, but execute it against all accounts and aggregate results. A new `SearchService` queries the database for matching transactions across accounts.

### New concepts

**GlobalSearchResult** — One result row:
- TransactionId, Date, PayeeName, Memo, Number
- Amount (signed)
- AccountId, AccountName, AccountType
- Balance (within that account's context at that transaction's date)

**SearchService** — Queries the book for matching transactions:
- SearchAsync(string payee, string memo, string number, Money? amount, IReadOnlyList<AccountType>? accountTypes, CancellationToken) → IReadOnlyList<GlobalSearchResult>

## Phases

### Phase 1 — Data service
- [ ] **T001** Implement `SearchService.SearchAsync`
- [ ] **T002** Query optimization (index on TransactionPayee, Memo for performance)
- [ ] **T003** Unit tests with 50+ transactions across multiple accounts

### Phase 2 — WPF UI
- [ ] **T004** New view: `GlobalSearchViewModel` and `GlobalSearchPage`
  - Search textbox with filters
  - Results grid (Date, Payee, Memo, Amount, Account, Balance)
  - Account type filter checkboxes
- [ ] **T005** Results click → navigate to account register with row selected
- [ ] **T006** Integration into main navigation (top-level search bar or Settings menu)

### Phase 3 — Polish
- [ ] **T007** Debounce search input (500ms delay)
- [ ] **T008** Empty state message ("Enter a search term to begin")
- [ ] **T009** Manual testing across multiple account types

## Notes

- Account type filter can defer to phase 2 if needed
- Balance recalculation for a specific transaction date is already in spec 008 (ReportEngine)
