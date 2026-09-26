# Implementation Plan: Idle lock and password re-prompt

**Spec:** `./spec.md` · **Status:** Drafted

## Architecture

1. **Idle detector** — `DispatcherTimer` that fires every minute, checks last input time
2. **Lock state** — Add `IsLocked` to main window/shell view model
3. **Lock dialog** — Modal that requires password re-entry
4. **Settings** — Store timeout setting in book preferences

## Phases

- [ ] **T001** `IdleMonitor` service (tracks input, fires on timeout)
- [ ] **T002** Lock state in shell/main window view model
- [ ] **T003** Lock dialog UI (password entry, "Unlock" button)
- [ ] **T004** Settings: Idle timeout configuration
- [ ] **T005** Lock indicator in UI
- [ ] **T006** Integration: App startup, book open/close
- [ ] **T007** Unit tests
