# Tasks: Accessibility conformance

**Spec:** `./spec.md` · **Plan:** `./plan.md`
**Status:** Drafted

- [ ] **T001** Accessibility audit using Accessibility Insights for Windows
  - Implements: Manual testing, record issues in a spreadsheet
  - Test: Keyboard, screen reader (JAWS/NVDA), color contrast
  - Requirement: FR-001, FR-002, FR-003

- [ ] **T002** Fix tab order in all views
  - Implements: Set TabIndex on all WPF controls
  - Requirement: FR-004

- [ ] **T003** Add AccessibleName/AccessibleDescription
  - Implements: XAML updates to all controls for screen reader support
  - Requirement: FR-002

- [ ] **T004** Screen reader testing
  - Implements: Manual testing with JAWS or NVDA
  - Test: Register entry, navigation, dialogs
  - Requirement: SC-001

- [ ] **T005** Color contrast fixes
  - Implements: Update brush definitions in themes to meet WCAG AA
  - Requirement: FR-003

- [ ] **T006** Automated tab order tests
  - Implements: UI test framework to verify Tab key navigation order
  - Requirement: FR-001

- [ ] **T007** Conformance statement
  - Implements: Document accessibility support in help/about
  - Requirement: FR-001–FR-005

- [ ] **T008** Known limitations document
