# owl — Roadmap

Forward-looking planning surface: this file tracks what is *next*.
What has shipped is in `CHANGELOG.md`, and live state (version, sizes,
pins, open findings) is in `state.md`.

**Where we are.** The current release is **1.6.2**, on cyrius 6.7.24,
vyakarana 2.10.2 (49 grammars), sit 1.13.5 and cmdit 1.5.3.
- Languages route through vyakarana, with no tables of owl's own.
- The bundled grammars come from the binary.
- `--follow` is token-coloured.
- The CLI is parsed by cmdit.
- The mouse wheel scrolls a paged file.

The 1.5.x line moved owl onto cyrius's 6.7 language line and closed the
P(−1) audit (`docs/audit/2026-10-31-audit.md`). URL support and AGNOS
theming are under [Beyond 1.6.x](#beyond-16x), each with the reason it
waits.

---

## Guiding principles

- **Correctness before features.** A release that does five things
  perfectly beats one that does fifteen unreliably.
- **Plain mode is sacred.** `-p` stays byte-identical to `cat`.
- **Every change is testable.** Nothing lands without a behavioural
  gate in `scripts/smoke.sh` or a unit test in `tests/owl.tcyr`, and a
  gate for a fix must be shown to fail against the release before it.
- **Defer what you can.** Keep later-release items out of earlier
  releases even when they look easy.

---

## 1.6.x — next feature line

Two items are left. Completions can be built now; `--diff-from` waits on
sit.

### Shell completions

cmdit generates bash / zsh / fish scripts from owl's flag table
(`cmdit_completions`). The parser half shipped in 1.6.0. Completions did
not, because cmdit 1.5.0's scripts assumed the first argument is a
subcommand, so `owl <TAB>` would have completed nothing. **Nothing blocks
them since cmdit 1.5.1.** Tried against 1.5.3 in an interactive bash:
`owl <TAB>` offers files, `owl --col<TAB>` completes `--color`, and
`owl --color=<TAB>` offers its three values. The zsh and fish scripts
carry owl's flags too, and were not run.

- [ ] `cmdit_enum(h, 0, "completions", 0, "bash|zsh|fish", …)` plus one
      `cmdit_completions` call, and a line in `--help` and the README. It
      is a new flag, so it belongs in a minor release. Gate `owl <TAB>`
      (files) and `owl --col<TAB>` (flags) in bash.

### `--diff-from=<ref>`

Compare to a named ref instead of HEAD. sit's read API has no ref
parameter, up to 1.13.5: `sit_diff_path(repo, path)` always diffs the
worktree against HEAD (ADR 0009's stable surface).

- Unblocked by: a sit entry point that takes a ref, such as
  `sit_diff_path_at(repo, path, ref)`.
- [ ] Then: route the gutter through it. `vcs.cyr` keeps its five-function
      interface, so the change stays in that one file.

---

## Beyond 1.6.x

Each item is blocked or parked, with the reason.

- **URL / remote files (`owl https://…`).** The code is in
  `src/fetch.cyr` but not in the build. Either of two reasons is enough to
  keep it out:
  - it cost about 521 KB when it was measured, at 1.4.7;
  - it is new inbound network attack surface and needs its own audit.

  A third reason, given through 1.6.1, was wrong: sandhi's connect did not
  time out, owl passed it the host's name where it takes an IPv4 address.
  Repaired in 1.6.2, and a probe around the module reads `http://` from a
  loopback server. What is left is owl's to do: run `https://`, wire the
  module in, measure the size again, and audit it.
- **Native AGNOS theming.** Blocked on AGNOS shipping its system-wide
  theming primitive. The prep is done: owl's theme layer has been keyed
  on vyakarana's stable kind names since 1.3.0, so the swap is
  mechanical.
- **Parked ideas**, not committed to a release:
  - localized error messages;
  - a man page (`--help` is comprehensive until a wider distribution
    pipeline exists);
  - integration with a future AGNOS package manager.
- **2.0.0** is not on the table. It waits for a genuine breaking-change
  need, or for AGNOS to reach a ship boundary that justifies
  coordinated major bumps.

---

## Upstream items being tracked

Nothing owl has filed upstream is open. The five sit and three vyakarana
filings, the cyrius argv one and the cmdit one are closed in the releases
owl 1.6.2 takes; `CHANGELOG.md` [1.6.2] says what each changed here.
- **To file in sit:** a ref parameter for `--diff-from`, above.
- **To file in sit:** a HEAD that cannot be resolved is taken for "no commit
  yet". `sit_diff_path` then gives every line as new and `sit_last_result`
  gives `SIT_OK`, so owl cannot tell. Seen at 1.13.5 with a repository made by
  `git init --ref-format=reftable`, with a branch ref that holds garbage or
  cannot be read, and with an unreadable `packed-refs`. A result of its own in
  sit would be enough: owl prints a reason for any it does not know.
- **To file in vyakarana:** an extension in capitals (`README.MD`,
  `MAIN.C`) has no route there. owl asks again with it in lower case.
- **A CYML parser** is in the cyrius stdlib now (`bayan_cyml_parse`, in
  `bayan`). owl's config parser stays: the file is flat `key = value`
  lines (ADR 0005), the parser is 416 lines with a fuzz harness of its
  own, and `bayan` is in none of owl's builds.

---

## Risks being tracked

| Risk | Mitigation |
|------|------------|
| Pager integration breaks on AGNOS | `--paging=never` is a reliable fallback; test with `PAGER=cat`. Precedent: 1.1.5 fixed a missing-`TERM` regression by forwarding `/proc/self/environ` to the child |
| vyakarana changes token boundaries under owl | Expected, and owl accepts them: tokenization is vyakarana's job. Kind names are the stable contract (architecture note 004), and the palette is frozen at 10 kinds. On a bump, check colour-stripped output is unchanged and highlighted output reproduces every file (the 1.5.1 invariants) |
| A dep bump silently changes owl's behaviour | Read cyrius's `ecosystem-migration.md` from the old pin up; A/B the gutter on an executable file and a final-newline change (1.5.1); compare the `unreachable fns` note after any stdlib-list change |
| `HIGHLIGHT_MAX` surprises a user with a >16 MB file | Stderr notice on fallback; files past 16 MB render plain. True streaming render-and-discard is filed for when it is needed |
| A grammar ships bundled but unreachable | 1.5.2's markdown gap. Closed by construction in 1.6.0: owl has no language table, and smoke gate 1.6.0 (b)–(c) checks that `--list-languages` equals `grammars/*.cyml` and that every bundled grammar routes from its declared extension or filename. Re-sync `grammars/` on each vyakarana bump, since the gate compares against it |

---

## Decision log

Architectural decisions live in [`../adr/`](../adr/) as individual,
immutable records; see [`../adr/README.md`](../adr/README.md). This
roadmap tracks forward-looking work; the ADRs record the *why* behind
choices already made.
