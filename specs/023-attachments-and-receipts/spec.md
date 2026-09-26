# Feature Specification: Attachments and receipts

**Folder:** `023-attachments-and-receipts`
**Status:** Drafted
**Input:** No way to keep a receipt or invoice against a transaction. The memo is the only place, and it is text.

## Problem

Users want to keep receipts, invoices, or supporting documents (PDFs, images) attached to transactions. Today they can only write text in the memo field, losing the original document.

## Solution

Allow a user to:
1. Attach files (PDF, image, document) to a transaction
2. View attached files in the transaction details
3. Open an attachment in the system's default viewer
4. Delete an attachment

Files are stored in the book (encrypted with the database).

## Requirements

**FR-001** — A user can attach one or more files to a transaction.

**FR-002** — Attachment files are stored in the book database (encrypted at-rest, same as transactions).

**FR-003** — A user can view, open, and delete attachments from the transaction editor.

**FR-004** — Supported file types: PDF, JPG, PNG, DOCX (no size limit enforced, but recommend <10MB).

**NFR-001** — Opening an attachment should not expose the book file structure or decryption keys to the viewer application.

**SC-001** — A receipt PDF can be attached and opened in under 2 seconds.

## Success scenarios

**1. Attach a receipt**
- User edits a transaction (or opens the inline entry panel)
- Clicks "Attach file" button
- Selects a PDF receipt from disk
- Button updates to show "1 attachment"
- User saves the transaction

**2. View receipt later**
- User re-opens the same transaction
- Sees "Attachments: 1" with a thumbnail or icon
- Clicks to open in PDF viewer
- Receipt opens in the default PDF application

## Assumptions

- Attachments are transaction-level only (not split-level)
- File names are preserved for user reference
- No built-in viewer (open in system default viewer)
- Attachment metadata (filename, size, upload date) is shown in the UI

## Scope - Out of scope
- File size validation / quotas
- Thumbnail generation
- Built-in image/PDF viewer
- Optical character recognition
- Mobile sync (desktop app only)
