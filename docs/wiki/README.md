# Project wiki

The working record of this fork of Filee: where the project stands, what was done, and why. It is for the people
(and agents) working on the fork. What users notice goes in [CHANGELOG.md](../../CHANGELOG.md); how the code works
goes in [docs/](..). This wiki links to them instead of repeating them.

## Pages

| Page | What it holds |
|---|---|
| [STATUS.md](STATUS.md) | Current state: version, upstream sync point, build and test results, work in progress, next up. |
| [LOG.md](LOG.md) | What happened and when. Append only, newest last. |
| [DECISIONS.md](DECISIONS.md) | Decisions with their reason and consequences. Numbered, never renumbered. |
| [SETUP.md](SETUP.md) | Setting up a Windows development PC for this fork, and the gotchas found doing it. |

## Keeping it up to date

Update the wiki in the same commit or pull request as the change it describes, not afterwards.

- **Every change:** add a [LOG.md](LOG.md) entry. Update [STATUS.md](STATUS.md) if what it says is no longer true.
- **A decision** (a choice between options someone could later question): add it to [DECISIONS.md](DECISIONS.md)
  and point to it from the log entry. To reverse one, add a new decision and mark the old one `Superseded by D-NNN`.
- **A setup step or gotcha:** add it to [SETUP.md](SETUP.md).
- **A new page:** only when a topic outgrows its section. Add it to the table above.

Rules:

- Short and direct. Facts, not narrative. Link to code, issues and pull requests rather than copying them.
- Dates are absolute (`2026-11-25`), never "yesterday" or "last week".
- STATUS says what is true now: replace stale lines instead of adding "update:" notes. History belongs in the log.
- English, wrapped at 120 columns, like the rest of `docs/`.
- Don't add secrets, tokens, personal paths or e-mail addresses.

Log entries start with `## [YYYY-MM-DD] <type> | <title>` so they can be listed with
`grep "^## \[" docs/wiki/LOG.md`. Types: `setup`, `feature`, `fix`, `refactor`, `docs`, `sync` (upstream merge),
`release`, `decision`, `wiki` (wiki maintenance).
