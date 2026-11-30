# Status

What is true now. Last updated 2026-11-30.

## At a glance

| | |
|---|---|
| Version | 2.5.0 (`Directory.Build.props`) |
| Upstream sync | Based on `3cbdd95d`. On 2026-11-30 upstream's `main` was 105 commits ahead (`9e0888fe`); not merged yet. |
| Build | Windows x64, .NET SDK 10.0.404, Debug: 0 errors, 28 warnings |
| Style | `dotnet format --verify-no-changes` is clean |
| Tests | 9973 passed, 8 failed, 165 skipped; 3 of the 8 remain with Filee's own FFmpeg, see [below](#tests) |
| CI | Not running on the fork: GitHub lists no workflows and no runs. Check changes locally. |
| App | The desktop app starts and quits cleanly; the CLI converts Markdown → DOCX. |

## Tests

Baseline: Debug build of `3cbdd95d`, Windows x64, 2026-11-30, [CI's engines](SETUP.md#steps).

| Project | Passed | Failed | Skipped | Time |
|---|---|---|---|---|
| App | 3263 | 1 | 16 | 1 h 53 min |
| Engines | 4391 | 7 | 102 | 20 min |
| Core | 1803 | 0 | 11 | 16 s |
| Setup | 255 | 0 | 1 | 36 s |
| Cli | 139 | 0 | 2 | 20 s |
| Platform | 122 | 0 | 33 | 2 s |

All 8 failed again when rerun on their own. Causes:

- **5 fixed by Filee's FFmpeg 9.1** (four `…ffmpeg_cannot_decode…`, one `…ffmpeg_can_decode`). The run used FFmpeg
  8.1.1 from `PATH`. The other projects have not been rerun with 9.1.
- **`RenderTests.Engines_page_shows_versions_descriptions_and_download_speed`**: expects a version for every available
  engine, but `TesseractConverter.GetStatus` gives one only for Filee's own copy. This PC has a system Tesseract.
- **`MediaTests.A_photo_becomes_a_still_video_in_full_colour`**: ImageMagick can't read the test's own `hald:8` input.
  Cause unknown.
- **`SizeLimitTests.A_video_too_long_for_its_percentage_limit_is_refused`**: the conversion isn't refused. Cause
  unknown.

## Fork changes

What the fork has and upstream doesn't. Check these on every upstream sync.

| Change | Files | Since |
|---|---|---|
| Project wiki and agent instructions | `docs/wiki/`, `CLAUDE.md` | 2026-11-30 |

## In progress

Nothing.

## Next up

- Merge upstream ([D-002](DECISIONS.md#d-002--work-on-the-fork-track-upstream)), then rerun the 3 remaining failures.
- Confirm the proposed decisions: D-001, D-002, D-004.
- Choose the first improvements and features.
