# Feature Specification: An update path

**Folder:** `027-update-path`
**Status:** Drafted

## Problem

A single copyable `.exe` with no updater and nothing that says a new version exists. Every upgrade is a manual file copy — which is also what makes spec 017 reachable (an old build cannot refuse a newer book).

## Solution

1. Version check on startup: compare app version to a remote version feed
2. Notify user if newer version available
3. Provide a download link or direct download + auto-extract
4. Launcher that backs up the current exe before replacing

No mandatory update; user chooses when to upgrade.

## Requirements

**FR-001** — App checks for updates on startup (once per day).

**FR-002** — User is notified of a new version with a download prompt.

**FR-003** — Version feed is simple (JSON or text file on GitHub releases or equivalent).

**FR-004** — Downloading and installing a new version is one click (no manual file copy).

**FR-005** — The current exe is backed up before replacement.

**NFR-001** — No auto-update without user consent.

**NFR-002** — Check is async and does not block app startup.

**SC-001** — Checking for updates completes in under 2 seconds.

## Success scenarios

**1. Update available**
- App starts, checks version in background
- Notification appears: "MyFinance 1.1 is available" with "Download" button
- User clicks, app downloads exe
- "Update and restart" button appears when download completes
- User clicks, exe is backed up, new version is extracted, app restarts

**2. No update**
- Check completes, no notification appears
- App continues normally

## Assumptions

- Version feed hosted on GitHub (free, reliable)
- No automatic background updates
- Single-file exe (no installer dependencies)
