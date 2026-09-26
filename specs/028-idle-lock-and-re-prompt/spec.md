# Feature Specification: Idle lock and password re-prompt

**Folder:** `028-idle-lock-and-re-prompt`
**Status:** Drafted

## Problem

The book stays open for the whole session. Nothing re-asks for the password, so an unlocked book on an unattended machine is readable. Out of scope in spec 001 but never stated as an explicit decision.

## Solution

Add:
1. **Idle timeout** — If no keyboard/mouse input for N minutes (default 15), lock the book
2. **Lock dialog** — Locked book requires password re-entry to unlock
3. **User setting** — Configurable timeout (or disabled)

The book stays open in memory; only the lock prevents reading. Closing the app still locks it.

## Requirements

**FR-001** — If idle for N minutes (configurable, default 15), the book is locked.

**FR-002** — A locked book requires password re-entry to unlock and view data.

**FR-003** — A user can disable idle lock in settings.

**FR-004** — Idle timer resets on any keyboard or mouse input.

**FR-005** — Lock status is shown in the UI (small indicator).

**NFR-001** — Locking is instant (no timeout on checking).

**SC-001** — A book left unattended for 20 minutes is locked when returned to.

## Success scenarios

**1. Idle lock triggers**
- User opens a book and works in it
- Steps away for 20 minutes (timeout is 15 min)
- Lock dialog appears: "This book is locked. Enter password to unlock."
- User enters password
- Book is readable again

**2. Disabling idle lock**
- User opens Settings
- Toggles off "Lock book after X minutes of inactivity"
- Book stays open indefinitely

## Assumptions

- Timeout resets on any input (keyboard, mouse, focus change)
- Lock does not exit the app (only prevents reading)
- No PIN or biometric (password only, matching spec 001)
