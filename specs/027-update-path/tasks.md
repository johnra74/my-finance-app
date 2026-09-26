# Tasks: Update path

**Spec:** `./spec.md` · **Plan:** `./plan.md`
**Status:** Drafted

- [ ] **T001** Version feed setup on GitHub releases
  - Creates: `releases/latest-version.json` with { version, url, sha256, releaseNotes }
  - Requirement: FR-003

- [ ] **T002** `UpdateCheckService` (once-per-day async check)
  - Implements: `src/MyFinance.App/Services/UpdateCheckService.cs`
  - Fetches version feed, compares to app version
  - Requirement: FR-001, NFR-002, SC-001

- [ ] **T003** Download service with progress
  - Implements: Method to download exe and verify sha256
  - Requirement: FR-004

- [ ] **T004** Launcher/installer
  - Implements: Standalone exe that backs up current exe to `.bak`, extracts new one
  - Requirement: FR-004, FR-005

- [ ] **T005** Update notification UI
  - Implements: Dialog in main window
  - Shows version, release notes, "Download and Install" button
  - Requirement: FR-002

- [ ] **T006** Unit tests
  - Implements: Mock version feed, test update detection
  - Requirement: SC-001
