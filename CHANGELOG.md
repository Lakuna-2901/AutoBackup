# Changelog

Changes introduced by this revival port. The original project's own history lives in the original repository ([felunka/AutoBackup](https://github.com/felunka/AutoBackup)) and in this fork's git history.

## [1.0-lakuna.1] — 2026-12-03

Unofficial port of [felunka/AutoBackup](https://github.com/felunka/AutoBackup) to Paper 1.21.1 / Java 21. License: MIT (unchanged from the original).

### Port changes
- Maven build added; Paper API 1.21.1; Java 21. json-simple is shaded (it is no longer bundled with Paper).
- Fixed an original bug where a backup zip created on first run was immediately deleted again by the cleanup pass.
- Note: /backup briefly stalls the main thread by design (a watchdog warning is expected, not a crash).

### Verification
- Built successfully and verified running on a Paper 1.21.1 test server (survival2).
