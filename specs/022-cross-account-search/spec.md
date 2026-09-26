# Feature Specification: Cross-account search

**Folder:** `022-cross-account-search`
**Status:** Drafted
**Input:** Search is per-register today (spec 002, FR-015). "Where did I pay that plumber?" requires knowing the account first — exactly what the user is trying to find out.

> A spec says **what** and **why**. No technology, no file names, no API shapes — those go in `plan.md`.

## Problem

Spec 002 implemented register search: payee, memo, number, or amount within one account. But a user with multiple accounts (checking, savings, credit card, brokerage) must search each one individually. If they don't remember which account had a transaction, they have to search five times. Worse, a transfer shows up in both accounts with opposite signs — searching one account may miss the other side.

## Solution

Add a **global search** that spans all accounts in the book, with the same payee/memo/number/amount filters as the register search, plus the ability to filter by account type (checking, savings, credit card, brokerage, investment).

Results show:
- Date, Payee, Memo, Number (as in the register)
- Amount (with sign: positive = out, negative = in)
- Account name
- Running balance within that account's context

Clicking a result jumps to the register for that account with the row selected.

## Scope

### In scope
- Search across all accounts simultaneously
- Filter by payee, memo, number, amount (same as register search)
- Optional filter by account type
- Results include account name
- Clicking a result opens that account's register with the row selected
- Search history / saved searches (optional, can defer)

### Out of scope
- Full-text search (payee only, not arbitrary text in splits)
- Date range picker (add later as a filter)
- Advanced Boolean queries (AND, OR, NOT)
- Scheduled transactions (bills) — transaction search only

## Requirements

**FR-001** — A user can search across all accounts simultaneously using payee, memo, number, or amount.

**FR-002** — Results include the account name and account type for each transaction.

**FR-003** — Results can be filtered by account type (checking, credit card, savings, brokerage, investment) — multiple selection allowed.

**FR-004** — Clicking a result opens that account's register and selects the transaction.

**FR-005** — The search field shows a placeholder: "Search all accounts: payee, memo, number, or amount" to distinguish it from per-account search.

**NFR-001** — Search with 50+ results returns in under 1 second.

**SC-001** — A user can find a transaction they made 6 months ago across 3 accounts in under 10 seconds.

**SC-002** — Transfer transactions appear in results for both sides (if user searches for the amount or payee).

## Success scenarios

**1. Finding a payment the user can't remember account**
- User opens global search (new top-level command or icon)
- Types "plumber" in the search field
- Results show: one row from Checking (payment), one from Credit Card (payment, same date)
- User clicks the one from Credit Card
- Jumps to Credit Card register, that transaction selected

**2. Finding a transfer**
- User searches for "1500" (the transfer amount)
- Sees: "Transfer to Savings" in Checking (payment, -1500), "Transfer from Checking" in Savings (deposit, +1500)
- Both rows are clickable

**3. Filtering by account type**
- User searches for "restaurant"
- Gets 10 results across checking, credit card, and cash
- Clicks the "Credit Card" filter to see only restaurant visits on credit card
- Results narrow to 4 rows

## Assumptions

- Search is case-insensitive (as in spec 002 register search)
- Amount search is exact (not range)
- The search does not index splits (only transaction level) — if a user split a restaurant payment across two categories, searching "restaurant" won't find it
- Results are sorted by date descending (most recent first)

## Clarifications (asked / assumed)

*Recorded as they are resolved during implementation.*
