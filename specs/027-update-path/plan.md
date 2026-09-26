# Implementation Plan: Update path

**Spec:** `./spec.md` · **Status:** Drafted

## Architecture

1. **Version feed** — JSON file in GitHub releases: `{ version: "1.1", url: "https://...", sha256: "..." }`
2. **Update checker** — Background service queries feed, compares with `AssemblyVersion`
3. **Downloader** — Uses `HttpClient` to fetch new exe
4. **Launcher** — Backs up current exe to `.bak`, extracts new one, restarts app

## Phases

- [ ] **T001** Version feed on GitHub (JSON format)
- [ ] **T002** `UpdateCheckService` (async, once per day check)
- [ ] **T003** Download service with progress
- [ ] **T004** Installer/launcher that backs up and replaces
- [ ] **T005** Update notification UI (dialog or notification)
- [ ] **T006** Unit tests
