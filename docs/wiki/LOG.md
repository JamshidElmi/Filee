# Log

Append only, newest last. Format and types are in [README.md](README.md#keeping-it-up-to-date).

## [2026-11-25] setup | Windows development environment

- Cloned the fork at `3cbdd95d` (version 2.5.0), level with upstream that day, and added the `upstream` remote.
- Installed .NET SDK 10.0.404 and PowerShell 7.7.0; fetched the fonts, rhwp and Pandoc. Steps: [SETUP.md](SETUP.md).
- Build, style check and a CLI conversion (Markdown → DOCX) passed. The test run was cut off before it finished.

## [2026-11-30] setup | Engine set matched to CI

- ZIP → ISO failed in the first test run for want of an engine, so added 7-Zip, ExifTool and WeasyPrint, the rest of
  what CI fetches. Second test run started; results go in [STATUS.md](STATUS.md#tests).

## [2026-11-30] wiki | Project wiki started

- Added `docs/wiki/` and a root `CLAUDE.md` that tells agents to keep it current.
- Decisions D-001 to D-004: see [DECISIONS.md](DECISIONS.md).

## [2026-11-30] setup | Test baseline recorded, desktop app started

- Full test run: 9973 passed, 8 failed, 165 skipped. Filee's FFmpeg 9.1 fixes five of the failures. Details:
  [STATUS.md](STATUS.md#tests).
- The desktop app starts and quits cleanly with its own `FILEE_DATA_DIR`, next to an installed Filee.
