# Setup (Windows)

The steps in [CONTRIBUTING.md](../../CONTRIBUTING.md#setup) are the source. This page records how they went on a
Windows 11 x64 PC and what to watch for. Last verified 2026-11-30.

## Steps

```powershell
winget install --id Microsoft.DotNet.SDK.10 --exact     # global.json pins 10.0.100, newer feature bands roll forward
winget install --id Microsoft.PowerShell --exact        # the build scripts need pwsh 7, not Windows PowerShell 5.1
git clone https://github.com/JamshidElmi/Filee.git
cd Filee
git remote add upstream https://github.com/KnifeLemon/Filee.git
pwsh build/fetch-fonts.ps1                              # Noto Sans UI fonts (git-ignored)
pwsh build/fetch-engines.ps1 -Only rhwp,pandoc,7zip,exiftool,weasyprint   # what CI tests with (git-ignored)
dotnet build Filee.slnx
dotnet format Filee.slnx --verify-no-changes            # CI runs this
dotnet test Filee.slnx
```

Run the app or CLI against a throwaway data folder so it doesn't touch an installed Filee:

```powershell
$env:FILEE_DATA_DIR = "$env:TEMP\filee-dev"
dotnet run --project src/Filee.App
src/Filee.Cli/bin/Debug/net10.0/filee-cli.exe convert notes.md --to docx -o out --json --quiet
```

## Gotchas

- After a `winget` install, open a new terminal: the current one doesn't see `dotnet` or `pwsh` on `PATH`.
- First restore downloads a lot of packages (~1 min); the first full build takes ~2.5 min.
- Without `-Only`, `fetch-engines.ps1` also downloads LibreOffice and Java (~420 MB). Only DOC, XLS and PPT need them.
- Fetch all five engines above. Most tests skip when their engine is missing, but ZIP → ISO failed with only
  rhwp and Pandoc (`No engine can do this conversion`).
- An older FFmpeg on `PATH` fails media tests. Add `ffmpeg` to the `-Only` list to get Filee's copy (~100 MB).
- The App tests took almost 2 hours, the Engines tests 20 minutes, the rest under 2. Run one project or use `--filter`
  while working. Keep the PC from sleeping during a full run.
- Use a throwaway `FILEE_DATA_DIR` whenever an installed Filee may be running; see
  [CONTRIBUTING.md](../../CONTRIBUTING.md#setup).
