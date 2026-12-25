# owl — Issues Filed Upstream

Findings surfaced during owl work that belong to another project (cyrius, sit,
vyakarana, cmdit, or a folded stdlib layer) are filed in **that project's own
`docs/development/issues/`**, with any standalone reproduction in its `repros/`.
They do not live in owl. This file is only owl's index of them, so that a
workaround in owl can be traced to the filing that retires it.

## Filing

- Follow the target repo's own issue conventions. cyrius, for one, requires
  `**Status:**` and `**Placement:**` lines; see its issues README.
- Filename: `YYYY-MM-DD-{dep}-{short-slug}.md`, kebab-case. The date is the
  discovery date and the name stays stable, so references keep working.
- Before filing, check the finding against the target's live code and its
  existing issues.
- State what fails, where, and owl's status. Severity follows sit's scale:
  - **Critical** — silent data corruption, security, SIGSEGV on first-party use.
  - **High** — a hard failure on a shipping consumer with no workaround.
  - **Medium** — a hard failure with a workaround, or a silent cost or wrong
    answer.
  - **Low** — misleading messages, doc drift, papercuts.
- Add a row below, and leave the target repo's change uncommitted for the user.

## Lifecycle

When the upstream fix lands and owl picks it up, the issue is resolved in the
target repo under its own rules. owl retires its workaround, notes it in the
CHANGELOG, and deletes the row here.

## Open

None. The ten filings of 2026-10-31 are resolved upstream, in sit 1.13.2,
vyakarana 2.10.1, cmdit 1.5.1 and cyrius 6.7.21, and owl 1.6.2 takes all four:
`CHANGELOG.md` [1.6.2] says what each changed here.
