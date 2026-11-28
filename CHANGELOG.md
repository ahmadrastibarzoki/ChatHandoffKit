# Changelog

## 0.2.1 — 2026-11-28 (experimental pre-release)

- Added `chathandoff drive doctor` for offline Desktop OAuth configuration, exact `drive.file` scope, client/token identity, token file and POSIX permission checks.
- Added optional read-only Drive API smoke test and app-visible folder metadata check; no remote file modifications by the diagnostic. Token refresh can update the local token.
- Added offline tests for configuration errors, read-only fake API calls, credential-output redaction and sanitized API failures.
- Added an operator-run live OAuth acceptance checklist; all real-account acceptance entries remain **NOT RUN**.
- This is an experimental source release, not a production-ready Drive integration. No automatic chat extraction, GitHub REST provider or cross-provider automatic sync.

## 0.2.0 — 2026-10-10
- Added optional Google Drive API v3 Markdown provider with desktop OAuth (drive.file).
- Added `drive auth`, `drive init`, `drive connect`, `drive push`, `drive pull`, and `drive status`.
- Added SHA-256 baseline conflict checks, dry runs and no-delete semantics.
- Added offline fake Drive API tests and Google Cloud setup documentation.
- **Limitation:** Real Google-account OAuth acceptance testing remains pending. Cross-provider auto-sync is not implemented.

## 0.1.0 — 2026-10-08 (initial experimental version)

- Added local-first Markdown CLI: init/create/checkpoint/resume/status/validate.
- Added Git workflow: explicit selective-file commits and explicit guarded sync.
- Added time-stamped append-only session logs, optional decision entries and managed current-state section.
- Added optimistic SHA-256 state precondition, basic secret-pattern warnings and symlink safety checks.
- Added synthetic examples, architecture diagrams and local automated tests.
- Documented Google Drive, hosted provider APIs and MCP as future work, not shipped capabilities.
