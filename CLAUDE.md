# Working on this repository

This is a fork of [KnifeLemon/Filee](https://github.com/KnifeLemon/Filee): `origin` is the fork, `upstream` is
KnifeLemon/Filee.

## Project wiki: keep it current

`docs/wiki/` is the fork's log, status and decision record. Read [docs/wiki/README.md](docs/wiki/README.md) for its
rules and [docs/wiki/STATUS.md](docs/wiki/STATUS.md) for where things stand before starting work.

With every change, in the same commit or pull request:

- add an entry to `docs/wiki/LOG.md` (`## [YYYY-MM-DD] <type> | <title>`),
- update `docs/wiki/STATUS.md` where it is no longer true,
- add a numbered entry to `docs/wiki/DECISIONS.md` for any real choice between options.

Keep it short, factual and in the style of `docs/`. Don't repeat what `CHANGELOG.md` or `docs/` already say: link.

## Code conventions

Follow [CONTRIBUTING.md](CONTRIBUTING.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). In short:

- `dotnet format Filee.slnx --verify-no-changes` and `dotnet test Filee.slnx` pass before a pull request.
- Every file starts with a comment saying what it is for; public members get `///` docs; comments in English.
- UI strings go in every `src/Filee.App/Assets/i18n/*.json` (a test checks they match).
- User-visible changes get a line under `## Unreleased` in `CHANGELOG.md`.
- Pull request titles start with `feat:`, `fix:`, `docs:`, `ci:`, `build:` or `i18n:`.
- Branch per change; open pull requests with `gh pr create --repo JamshidElmi/Filee --base main` (a bare
  `gh pr create` on a fork targets upstream).
