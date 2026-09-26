# Tasks: Attachments and receipts

**Spec:** `./spec.md` · **Plan:** `./plan.md`
**Status:** Drafted

- [ ] **T001** `Attachment` entity, EF Core migration
  - Implements: `src/MyFinance.Core/Entities/Attachment.cs`, migration
  - Requirement: FR-002

- [ ] **T002** `AttachmentService` (Add, Delete, GetByTransactionAsync)
  - Implements: `src/MyFinance.Data/Services/AttachmentService.cs`
  - Requirement: FR-001, FR-003

- [ ] **T003** WPF: Attachment list in transaction editor
  - Implements: UI in `TransactionEditorViewModel`, `RegisterEntryPanelViewModel`
  - Show filename, size, date; add/delete buttons
  - Requirement: FR-003

- [ ] **T004** Open file (extract to temp, Process.Start)
  - Implements: Method in `AttachmentService`
  - Extract BLOB to %TEMP%, open with default viewer, clean up temp files
  - Requirement: FR-003, NFR-001

- [ ] **T005** Unit tests
  - Implements: `tests/MyFinance.Data.Tests/Services/AttachmentServiceTests.cs`
  - Test: Attach, retrieve, open, delete
  - Requirement: SC-001

- [ ] **T006** Schema version bump
  - Requirement: FR-002
