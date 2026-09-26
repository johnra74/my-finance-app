# Implementation Plan: Attachments and receipts

**Spec:** `./spec.md` · **Status:** Drafted

## Architecture

Add `Attachment` entity (TransactionId FK, FileName, FileData blob, UploadedDate) and service. Store file bytes in SQLCipher BLOB column. On open, extract to temp file and shell execute.

## Phases

- [ ] **T001** `Attachment` entity and EF migration
- [ ] **T002** `AttachmentService` (Add, Delete, GetByTransaction)
- [ ] **T003** WPF: Attachment list UI in transaction editor
- [ ] **T004** Open file (extract to temp, Process.Start)
- [ ] **T005** Unit tests
- [ ] **T006** Schema version bump (spec 017)
