# Tasks: Idle lock and password re-prompt

**Spec:** `./spec.md` · **Plan:** `./plan.md`
**Status:** Drafted

- [ ] **T001** `IdleMonitor` service
  - Implements: `src/MyFinance.App/Services/IdleMonitor.cs`
  - Tracks keyboard/mouse input via `PreviewMouseMove` and `PreviewKeyDown` events
  - Fires `IdleTimeoutOccurred` event after N minutes of inactivity
  - Requirement: FR-001, FR-004

- [ ] **T002** Lock state in shell view model
  - Implements: Add `IsLocked` property to main window/shell view model
  - When locked, UI elements are hidden (or overlay shown)
  - Requirement: FR-002, FR-005

- [ ] **T003** Lock dialog UI
  - Implements: Modal dialog with password entry, "Unlock" button
  - Validates password against book encryption key
  - Requirement: FR-002

- [ ] **T004** Settings: Idle timeout configuration
  - Implements: SettingsService update to store timeout (in minutes)
  - UI: Settings page checkbox and numeric input
  - Requirement: FR-003

- [ ] **T005** Lock indicator in UI
  - Implements: Small icon or text in status bar showing "Locked" state
  - Requirement: FR-005

- [ ] **T006** Integration: App startup and book lifecycle
  - Implements: Start idle monitor when book opens, stop on close
  - Connect IdleTimeoutOccurred event to lock action
  - Requirement: FR-001, SC-001

- [ ] **T007** Unit tests
  - Implements: `tests/MyFinance.App.Tests/Services/IdleMonitorTests.cs`
  - Test: Timeout triggers after N minutes, resets on input, disable/enable
  - Requirement: SC-001
