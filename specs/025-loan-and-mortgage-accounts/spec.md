# Feature Specification: Loan and mortgage accounts

**Folder:** `025-loan-and-mortgage-accounts`
**Status:** Drafted

## Problem

`AccountType.UnsupportedImported` covers loan/mortgage accounts from Money imports. No amortization or principal/interest split exists, so a mortgage payment is one lump against a category.

## Solution

Support loan and mortgage accounts with:
1. Interest rate and term
2. Principal/interest split calculation on payment
3. Amortization schedule view
4. Loan payoff projection

## Requirements

**FR-001** — A user can create a loan account (mortgage, car loan, personal loan).

**FR-002** — Loan accounts show opening balance, interest rate, term in months, monthly payment.

**FR-003** — A payment transaction is automatically split into principal and interest using amortization.

**FR-004** — A loan summary shows remaining balance, payoff date, total interest paid.

**FR-005** — An amortization schedule can be viewed and exported.

**NFR-001** — Amortization recalculates if interest rate or payment changes.

**SC-001** — A 30-year mortgage with known rate can be set up and a payment split generated in under 1 minute.

## Success scenarios

**1. Add a mortgage**
- User creates new account, selects "Mortgage"
- Enters: opening balance ($300,000), rate (5.5%), term (360 months)
- System calculates monthly payment ($1,703)
- User enters monthly payment transaction, system splits into principal + interest
- Interest amount updates as balance decreases

**2. View loan status**
- User opens the mortgage register
- Footer shows: Remaining balance, payoff date, total interest paid to date

## Assumptions

- Monthly payments only (not bi-weekly)
- Fixed rate only (no ARM)
- Simple amortization (no extra principal payments or lump sums initially)
