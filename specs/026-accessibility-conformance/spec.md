# Feature Specification: Accessibility conformance

**Folder:** `026-accessibility-conformance`
**Status:** Drafted

## Problem

No formal statement of keyboard-only, screen-reader, or high-contrast support. Charts ship with a table (spec 008) and status colours are always written out, which is the substance — but there is no way to verify these actually work without Windows.

## Solution

1. Audit WPF app for WCAG 2.1 AA conformance (keyboard navigation, screen reader support, color contrast)
2. Fix identified issues
3. Document conformance and known limitations
4. Write automated tests for keyboard navigation and tab order

## Requirements

**FR-001** — All UI is keyboard-navigable (no mouse required).

**FR-002** — Screen readers can read all labels, buttons, and data.

**FR-003** — Color contrast meets WCAG AA minimum (4.5:1 for text).

**FR-004** — Tab order is logical (left-to-right, top-to-bottom).

**FR-005** — Charts include accessible data table (spec 008).

**NFR-001** — Accessibility is tested on each build (automated checks).

**SC-001** — A power user can enter 10 transactions using only keyboard and screen reader.

## Assumptions

- WCAG 2.1 Level AA is the target
- No mobile or web app (desktop Windows only)
- Partial support initially; known limitations documented
