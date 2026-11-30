# Status

What is true now. Last updated 2026-11-30.

## At a glance

| | |
|---|---|
| Version | 2.5.0 (`Directory.Build.props`) |
| Upstream sync | Based on `3cbdd95d`. On 2026-11-30 upstream's `main` was 105 commits ahead (`9e0888fe`); not merged yet. |
| Build | Windows x64, .NET SDK 10.0.404, Debug: 0 errors, 28 warnings |
| Style | `dotnet format --verify-no-changes` is clean |
| Tests | No complete run yet, see [below](#tests) |
| CI | Not running on the fork: GitHub lists no workflows and no runs. Check changes locally. |
| App | CLI converts Markdown → DOCX. The desktop app has not been started from this build yet. |

## Tests

Debug build of `3cbdd95d`, Windows x64. The first run (2026-11-25, with only rhwp and Pandoc) was cut off. The second
(2026-11-30, with [CI's engines](SETUP.md#steps)) is in progress.

| Project | First run: passed / failed / skipped | Second run |
|---|---|---|
| Core | 1803 / 0 / 11 | Pending |
| Platform | 122 / 0 / 33 | Pending |
| Setup | 255 / 0 / 1 | Pending |
| Cli | 137 / 1 / 3: ZIP → ISO, "No engine can do this conversion" | Pending |
| Engines | Cut off, with failures in `Udf1443Tests` | Pending |
| App | Cut off | Running: 1 failure so far, `RenderTests.Engines_page_shows_versions_descriptions_and_download_speed` |

## Fork changes

What the fork has and upstream doesn't. Check these on every upstream sync.

| Change | Files | Since |
|---|---|---|
| Project wiki and agent instructions | `docs/wiki/`, `CLAUDE.md` | 2026-11-30 |

## In progress

- Second test run.

## Next up

- Find out why `Engines_page…` fails here. The item it rejects is a system-installed Tesseract, so the
  PC may be the cause.
- Record the test results and start the desktop app once.
- Merge upstream ([D-002](DECISIONS.md#d-002--work-on-the-fork-track-upstream)).
- Confirm the proposed decisions: D-001, D-002, D-004.
- Choose the first improvements and features.
