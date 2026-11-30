# Decisions

One entry per decision, newest last. IDs are never reused or renumbered. Status is `Proposed` (a default
in use, not yet confirmed by the owner), `Accepted`, `Superseded by D-NNN` or `Reverted`.

## D-001 · The wiki lives in the repository, at `docs/wiki/`

- **Date:** 2026-11-30 · **Status:** Proposed
- **Context:** The project needs a place to keep its log, status and decisions. GitHub's wiki is turned off on the
  fork, and a GitHub wiki is a separate repository that doesn't follow branches or pull requests.
- **Decision:** Plain Markdown in `docs/wiki/`, versioned with the code. A change and its wiki update land in the
  same pull request.
- **Consequences:** The wiki is always in step with the branch it's on. A pull request offered to upstream must leave
  out `docs/wiki/` and `CLAUDE.md` (see D-002).

## D-002 · Work on the fork, track upstream

- **Date:** 2026-11-30 · **Status:** Proposed
- **Context:** `JamshidElmi/Filee` is a fork of [`KnifeLemon/Filee`](https://github.com/KnifeLemon/Filee), which is
  very active. Its fixes are worth keeping; our changes may be worth offering back.
- **Decision:** `origin` is the fork, `upstream` is KnifeLemon/Filee. Merge `upstream/main` into the fork's `main`
  regularly and log each merge as a `sync` entry with the upstream commit. Keep fork-only changes small and listed in
  [STATUS.md](STATUS.md#fork-changes) so they can be offered upstream or carried through merges.
- **Consequences:** Every sync can conflict with fork changes; the list says where to look.

## D-003 · Follow upstream's conventions

- **Date:** 2026-11-30 · **Status:** Accepted
- **Context:** Staying close to upstream keeps syncs cheap and keeps our work acceptable upstream.
- **Decision:** Use [CONTRIBUTING.md](../../CONTRIBUTING.md) as is: `dotnet format` clean, tests with the change, UI
  strings in every `i18n/*.json`, third-party code in `THIRD-PARTY-NOTICES.md`, `feat:`/`fix:`/`docs:`… prefixes on
  pull request titles, user-visible changes under `## Unreleased` in `CHANGELOG.md`.
- **Consequences:** The wiki records only what upstream's docs don't: fork state, history and reasons.

## D-004 · Branches and pull requests into the fork's `main`

- **Date:** 2026-11-30 · **Status:** Proposed
- **Context:** `main` should stay buildable and easy to merge with upstream. GitHub Actions has no workflows or runs on
  the fork, so nothing checks a change unless we run it.
- **Decision:** Each change gets a branch (`feat/…`, `fix/…`, `docs/…`) and a pull request into the fork's `main`,
  never into upstream by default.
- **Consequences:** Run `dotnet format` and `dotnet test` locally before merging. `gh pr create` on a fork targets
  upstream unless told otherwise, so pass `--repo JamshidElmi/Filee --base main`.
