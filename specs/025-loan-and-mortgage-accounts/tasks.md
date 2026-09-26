# Tasks: Loan and mortgage accounts

**Spec:** `./spec.md` · **Plan:** `./plan.md`
**Status:** Drafted

- [ ] **T001** `LoanAccount` entity with InterestRate, TermInMonths, MonthlyPayment
  - Implements: `src/MyFinance.Core/Entities/LoanAccount.cs` and migration
  - Requirement: FR-002

- [ ] **T002** `AmortizationCalculator` 
  - Implements: `src/MyFinance.Core/Loans/AmortizationCalculator.cs`
  - Method: SplitPayment(balance, rate, payment) → (principal, interest)
  - Requirement: FR-003

- [ ] **T003** Transaction save auto-split for loan accounts
  - Implements: Extend `RegisterService.SaveAsync` to detect loan account and auto-split
  - Requirement: FR-003

- [ ] **T004** Loan account editor UI
  - Implements: AccountEditor update for loan account type
  - Fields: Interest rate (%), term (months), initial payment calculation
  - Requirement: FR-002

- [ ] **T005** Amortization schedule view
  - Implements: New dialog/page showing month-by-month schedule
  - Requirement: FR-005

- [ ] **T006** Loan summary (balance, payoff, interest)
  - Implements: Register footer update for loan accounts
  - Requirement: FR-004

- [ ] **T007** Unit tests
  - Implements: `tests/MyFinance.Core.Tests/Loans/AmortizationCalculatorTests.cs`
  - Test: 30-year mortgage, 5-year car loan, interest calculations
  - Requirement: SC-001

- [ ] **T008** Schema version bump
