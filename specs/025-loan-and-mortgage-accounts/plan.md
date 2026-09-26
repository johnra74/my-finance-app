# Implementation Plan: Loan and mortgage accounts

**Spec:** `./spec.md` · **Status:** Drafted

## Architecture

Add `LoanAccount` entity with rate/term metadata. Extend `TransactionDraft` to auto-calculate principal/interest split on save. Amortization calculated using standard formula: Monthly Interest = Balance × (Rate / 12).

## Phases

- [ ] **T001** `LoanAccount` entity, EF migration
- [ ] **T002** `AmortizationCalculator` (PrincipalInterestSplit for a payment)
- [ ] **T003** Extend transaction save to split loan payments
- [ ] **T004** UI: Loan account editor (rate, term, payment)
- [ ] **T005** Amortization schedule view
- [ ] **T006** Loan summary (balance, payoff date, total interest)
- [ ] **T007** Unit tests
- [ ] **T008** Schema version bump
