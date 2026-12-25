# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

_No unreleased changes._

## [1.6.2] - 2026-12-25

**cyrius 6.7.24, and the ten things owl had filed upstream.** All ten are
fixed in the releases taken here. `--diff` now gives a reason for a file it
cannot compare (one gap is left, under Fixed), a hostile or locked repository
no longer exhausts memory or hangs owl, and highlighting many files no longer
takes a token stream for each. Files whose extension is in capitals are
coloured again. No flag, config key or exit code is new.

| Pin | 1.6.1 | 1.6.2 |
|-----|-------|-------|
| cyrius | 6.7.18 | 6.7.24 |
| vyakarana | 2.10.0 | 2.10.2 |
| sit | 1.13.0 | 1.13.5 |
| cmdit | 1.5.0 | 1.5.3 |

"Before" below is 1.6.1, unless it says otherwise.

### Security

- **A small repository could exhaust owl's memory (INFO-004).** To find one
  file in HEAD, sit listed all of HEAD, and a tree that repeats one subtree
  costs almost nothing to store. Seven objects, 1.4 KB in all, made `--diff`
  of a two-line file take 4.3 GB, and the gutter does the same work at a
  terminal. sit 1.13.2 reads one tree per path component: 2.5 MB now.
- **A locked store could hang owl (INFO-005).** The lock on `.sit/` needs only
  read access, so any user who could read a shared repository could hold it
  and owl would wait without end, with nothing drawn. owl now waits one
  second for the first file and not at all for the rest of the run. It then
  shows the file without markers.
- **The version in HEAD is held to the same limits as the file,** 8 MiB and
  512 Ki lines. sit bounded its bytes at 16 MiB and nothing bounded its lines,
  which are what a diff's memory goes by.

### Fixed

- **No answer was shown as an answer (INFO-006).** For a file that sit could not
  compare, `--diff` showed lines as changed that might not be, or printed
  nothing. The gutter shows no markers for the cases below, and `--diff` now
  prints one line on stderr, `owl: <reason> - no diff`:
  - version in HEAD too large to diff;
  - object missing from the repository;
  - damaged object in the repository;
  - too many changes to diff;
  - .gitattributes filter, ident or encoding (sit does not run a filter that
    a repository names);
  - repository locked by another process;
  - repository cannot be read: its HEAD does not open;
  - .git, .sit or HEAD is a symlink, which 1.6.1 followed (see Changed);
  - file cannot be compared, for anything else, such as a FIFO in a work tree.

  The exit code is 0, as for the reasons `--diff` gave before. **One gap is
  left, in sit:** when it cannot tell which commit HEAD is, it takes the
  repository for one without commits, and every line is still shown as new,
  with no reason. git's reftable format has that effect, and so does a branch
  ref or a `packed-refs` that is damaged or unreadable.
- **A CRLF working copy of a file that `.gitattributes` stores with LF is
  clean,** as it is to git (INFO-007). Every line was marked as changed. sit
  reads `.gitattributes`, not `core.autocrlf`.
- **An extension in capitals routes again.** `README.MD`, `A.PY` and `MAIN.C`
  had their language through 1.5.3 and lost it in 1.6.0, when routing moved to
  vyakarana, where extensions are case-sensitive. When a path has no route,
  owl asks once more with its extension in lower case. An extension that means
  something in capitals (`.S`) is found first.
- **owl runs without `/proc` (INFO-010).** The arguments come from the stack
  the kernel filled (cyrius 6.7.21), not from `/proc/self/cmdline`. In a
  chroot without `/proc`, owl exited 2 with "cannot read the command line";
  it now shows the file. With no file descriptor left, it named the command
  line and exited 2; it now says "Too many open files" for each file and
  exits 4, and `--version` works.

### Changed

- **Token colours change in 45 of the 49 grammars,** and in the other four
  (go, graphql, json and toml) for a file with a byte order mark, a form feed
  or a vertical tab. vyakarana 2.10.2 is an audit release, and its changelog
  lists every change. The one that shows most: an apostrophe or a stray quote
  in text (`it's`, `5" disk`) no longer opens a string that swallows what
  follows, in html, xml, yaml, ini, markdown and their relatives. Only the
  colours and the tokens in `--format=ndjson` move, not the text.
  [`docs/grammar-coverage.md`](docs/grammar-coverage.md) is rewritten from the
  new grammars' own notes.
- **More files are recognised:** `.bashrc`, `.bash_profile`, `.zshrc`,
  `.profile` and `.zprofile` (shell); `.mts` and `.cts` (typescript); `.pyi`
  and `.pyw` (python); `.zon` (zig); `.rake`, `.gemspec`, `.podspec`,
  `Rakefile`, `Gemfile`, `Podfile` and `Vagrantfile` (ruby); and more `env`
  shebang lines, such as `#!/usr/bin/env -S DEBUG=1 python3`.
- **A repository whose `.git`, `.sit` or HEAD is a symlink gives no markers.**
  sit 1.13.1 refuses one, because it can be another repository's store. It
  still takes a relative link that stays in its directory in one step, and a
  HEAD linked to a ref name, as old gits made them. Android `repo` checkouts
  link `.git` out of the directory, so they lose the gutter. `--diff` says
  ".git, .sit or HEAD is a symlink".
- **owl's routing supplement is gone.** vyakarana 2.10.1 has the 13 routes it
  carried, so owl keeps no language routes of its own but the opening sniff.

### Performance

Release builds (`CYRIUS_DCE=1`) on one busy machine, best of several runs.
The file is `src/main.cyr`, 104 KB, given to one run as often as the row says:

| | 1.6.1 | 1.6.2 |
|---|---:|---:|
| highlighted 60 times, no gutter: peak RSS | 49.0 MB | 3.2 MB |
| `--format=ndjson`, 60 times: peak RSS | 55.4 MB | 1.8 MB |
| `--format=ndjson`, 60 times: CPU time | 3,031 ms | 999 ms |
| highlighted 20 times, no gutter: CPU time | 942 ms | 298 ms |
| `--diff` of a file at both limits (8 MiB, 512 Ki lines): CPU time | 699 ms | 429 ms |
| the same `--diff`: peak RSS | 117 MB | 101 MB |
| address space that 300 views of a 72 KB file need | 297 MB | 50 MB |

The time comes from the new compiler and dependencies: owl's own changes make
no difference to it that this machine can show. The memory is theirs and
owl's: each highlighted file took a token stream of its own, and nothing gives
a stream back (INFO-009). vyakarana 2.10.1 can reset one, and owl now keeps a
single stream for the whole run. Without that change the first row reads
10.7 MB.

### Build

- **The release binary is less than half the size:** 646,368 bytes
  (`CYRIUS_DCE=1`), 1,480,296 before; for agnos 645,976, 1,473,424 before.
  The plain build went from 3,483,240 to 2,268,176. The toolchain and the
  deps are nearly all of it: owl's own source changes add 432 bytes.
- The link warns about three undefined functions, not four.
  `commit_tree_hex` is in sit's read bundle again (INFO-008).
- `mmap` left `[deps] stdlib` (16 entries). The modules that need it include
  it themselves.
- `src/fetch.cyr`, the URL support that is not in the build, passed a host
  name where sandhi takes an address. That, not sandhi, is why every
  connection timed out, the first reason given in 1.4.7 for leaving it out.
  It resolves the name now, and reads `http://` from a loopback server. The
  other two reasons stand, and so `owl https://…` is still not a feature.

### Tests

- New smoke gates: the first extension of every bundled grammar in capitals
  (AArch64 assembly shares `.s`, and dockerfile has none), 300 files under a
  64 MB cap, languages alternating on one stream, each reason listed under
  Fixed, a clean CRLF copy, the repeated subtree, a held lock, and a run
  without `/proc`. They fail against 1.6.1, but for the cases it already had
  right: alternating languages, a working copy over the byte or the line limit,
  a `.git` linked inside its directory, `.S`, and four names that capitals must
  not change (an unknown extension, a 200-letter one, `MAKEFILE` and
  `Dockerfile.PY`).
- The FINDING-038 gate expects what cyrius 6.7.21 made possible: exit 4 and
  "Too many open files", where it was exit 2.
- CI's scan for a one-byte `waitpid` buffer (FINDING-004) could never match:
  its pattern used `|` where grep wants `\|`. It matches now, and the source is
  clean.
- The test programs end in `SYS_EXIT`, not the literal 60, which is another
  call on agnos.

### Documentation

- The README now names the license, GPL-3.0-only, where it said "to be
  chosen". It no longer describes a configuration owl never had (an
  `OWL_THEME` variable, a `high-contrast` theme, a TOML file with sections),
  and says that a binary file is shown as hex.
- The design spec, `CONTRIBUTING.md` and the audit follow the code: the config
  file's place and form, the order of routing, the toolchain to install, and
  the seven upstream findings that are now closed.

## [1.6.1] - 2026-11-06

**The mouse wheel scrolls a paged file.** Through 1.6.0 it did nothing:
owl's default `less -RFX` stays on the normal screen, where a terminal gives
the wheel to its own scrollback and less never sees it. Pins are unchanged
(cyrius 6.7.18, vyakarana 2.10.0, sit 1.13.0, cmdit 1.5.0).

### Added

- **Mouse-wheel scrolling in the pager.** Each notch moves three lines, up or
  down, with the file staying on screen at quit as before. owl adds this to
  the `LESS` it already supplies when `LESS` is unset, and asks the installed
  less what it can do:
  - a less with `--emouse` gets `--emouse=vscroll`, which is the wheel and
    nothing else;
  - a less with only `--mouse` gets that, which also makes a click set a mark
    and a right-click jump back to it;
  - a less with neither is handed nothing and pages as before. An unknown
    option in `LESS` stops GNU less at a "Press RETURN" prompt on every run.

  The check adds about 2 ms to a pager's start, and only when owl pages. It
  runs in the pager's own shell, so it does not hold up rendering. A short
  file that fits the screen still prints and exits.

### Changed

- **Click-drag text selection needs a modifier in the pager,** Shift in most
  terminals. A terminal that reports the wheel to an application reports the
  button too, and no mode reports one without the other. This applies only
  while less is showing a file longer than the screen.
- **To opt out,** set `LESS` yourself, even to nothing: `LESS= owl file`.
  A `LESS` of your own is left alone, the same rule as `LESS=FRX` has always
  followed. It also means an existing `LESS` does not get the wheel until you
  add `--emouse=vscroll` or `--mouse` to it. The wheel applies to a pager
  command whose first word is `less`, so `PAGER=/usr/bin/less` is left as it
  is too.

### Build

- 1,480,296 bytes (`CYRIUS_DCE=1`), +4,264 over 1.6.0. The plain build grew
  168 bytes, to 3,483,240.

## [1.6.0] - 2026-10-31

**The 1.6.x feature line.** owl stops keeping its own language tables and
grammar files. Languages route through vyakarana, and the bundled grammars
come from the binary. `--follow` is token-coloured, and the command line is
parsed by cmdit. Pins are unchanged (cyrius 6.7.18, vyakarana 2.10.0, sit
1.13.0), and cmdit 1.5.0 becomes a direct dependency at the tag sit already
pins.

### Added

- **Coloured `--follow`.** The tail is highlighted like the rest of the file.
  Through 1.5.3 a follow session had no token colour at all. The text sits in
  a vyakarana document (ADR 0033). Each append is an edit at the end, so each
  poll re-scans from the last 4 KiB checkpoint, not from the top, and its
  tokens always equal a from-scratch tokenization. The rules:
  - an appended line is drawn once its newline arrives;
  - a partial last line is drawn when the file goes quiet;
  - a token that straddles that boundary colours the rest of its bytes by
    what it has become (`fn ma` + `in()` stays one identifier, never the
    keyword `in`);
  - escape stripping still sees every byte;
  - past the 16 MiB highlight cap, or if vyakarana refuses a feed, the
    session continues plainly with the usual notice.

  Following a file as it grows prints, byte for byte, what the one-shot
  viewer prints for the final file. Smoke checks this across several append
  batches, a block comment split between them, a partial line, a line of
  terminal escapes, and truncation. Memory is flat per poll: 4,000 appends
  to a 1.2 MB document allocated nothing beyond a one-time 281 KB checkpoint
  array.
- **A user grammar with a new name works end to end.** Through 1.5.3 only
  a user grammar that replaced a bundled one by name was ever loaded. Now
  any `*.cyml` in `~/.config/owl/grammars/` routes by the `extensions`,
  `filenames` and `shebangs` it declares. It is listed by
  `--list-languages`, accepted by `--language`, and valid in an `ext.<x>`
  config override. It may claim an extension a bundled grammar routes (it is
  the user's choice), unless the bundled grammar declares a longer match. A
  same-name user grammar still replaces the bundled one's highlighting, but
  not its routing, so the `.s` / `.asm` content votes survive it.
- **`--name VALUE` and `--`.** Value flags take a separate value
  (`--color always`) as well as `--color=always`, and `--` ends the options
  (`owl -- -notes.txt`).
- **`cmdit` in the `--version --verbose` banner,** and a `target` line that
  names the real build target (below).

### Changed

- **Languages route through vyakarana** (`detect_language_combined`).
  owl's three hand-kept tables (names, extensions, shebangs) and its
  filename special cases are gone. Routing order:
  1. config `ext.<x>` overrides;
  2. a new-name user grammar;
  3. vyakarana's routes and content votes;
  4. owl's supplement (below);
  5. the JSON / YAML / TOML / markdown opening sniff.

  Over a 2,539-file sample of `~/Repos`, 171 files route differently, and
  each one is a correction:
  - 107 dotfiles (`.gitignore`, `.gitattributes`, `.env.example`,
    `.clang-format`, …) are no longer sniffed as markdown (INFO-013);
  - 27 `Dockerfile.<suffix>` files and `Android.mk` reach dockerfile and
    makefile;
  - 26 NASM `.asm` files get nasm instead of asm_x86_64;
  - 10 AArch64 `.s` files get asm_aarch64.

  No file lost a route. Before deleting its tables, owl checked all 122
  routes from them against vyakarana's. The 13 that vyakarana lacks are kept
  in a small supplement until vyakarana gains them (drafted upstream):
  - `.tcyr`, `.bcyr` and `.fcyr` → cyrius;
  - the shebangs `deno`, `rust-script`, `swift`, `elixir`, `ocaml` and
    `ocamlrun`, each in `env` and direct form.
- **The bundled grammars come from the binary.** vyakarana compiles its 49
  grammars in as blobs. The 1.5.3 binary already carried them, because
  static data survives DCE, but loaded 49 `.cyml` files from a `grammars/`
  directory beside the binary, located through `/proc/self/exe`. Now
  `bootstrap_grammars()` registers the blobs with no file I/O. Effects:
  - the binary works from anywhere;
  - releases no longer ship `grammars/`;
  - owl no longer writes vyakarana's private `_grammars_bootstrapped`.

  `grammars/` stays in the repo as the reference copy smoke checks
  against.
- **`.asm` is decided by content.** NASM directives, or a bare instruction
  stream, route to nasm. A GNU-as directive routes to asm_x86_64. Through
  1.5.3 every `.asm` file was asm_x86_64, so NASM `; comments` rendered as
  code.
- **The command line is parsed by cmdit.** owl keeps its own help text,
  version line, error wording and validators. Across all 362 smoke
  invocations, run on 1.5.3's parser and the new one with the same stdin,
  only `--help` output differs (three new lines). Deliberate differences:
  - `--help`, `--version` and `--list-*` answer only when the whole command
    line parses: `owl --help --bogus` is now exit 2;
  - with both `--help` and `--version`, help wins (through 1.5.3 the first
    one won);
  - a missing value says so: `owl: --color: missing value (want
    auto|always|never)` (was `unknown option`);
  - a value given to a switch says so: `owl: --plain=1: takes no value`
    (was `unknown option`);
  - a separate value that looks like a flag is refused, so `--language -n`
    is a missing value;
  - a bad separate value is reported as `--name=value`.

  The attached-value wording, `-np` ("unknown option": one short flag per
  argument), `-n` / `-N` last-wins and every exit code are unchanged.
- **Piped tabs: decided (INFO-012).** Piped output without `-p` keeps
  expanding tabs. Exact bytes already have two spellings (`-p`,
  `--tabs=0`), and the expansion has shipped since 1.0. design-spec §4.2
  records it as intended.

### Fixed

- **A nameless user grammar no longer crashes owl.** A `*.cyml` in the
  overlay that parsed but declared no `name` was registered with a null
  name, and owl's name scans dereferenced it (SIGSEGV). This was new in the
  1.6.0 cycle and never shipped. Smoke's overlay-hygiene gate caught it.
  Such files, and one named `plain`, are now skipped.
- **The `target` line in `--version --verbose`** was a literal
  `linux-x86_64`, so agnos and aarch64 builds printed it too. It now comes
  from the build (`linux-aarch64` verified under qemu).

### Security

- **The user-grammar overlay is read safely.** Only regular files are
  opened, after a `stat`, so a FIFO named `x.cyml` cannot block startup (the
  FINDING-019 / 031 class). At most 256 entries are examined. Unparseable
  and nameless files are skipped. Smoke gate 1.6.0 (f).
- **Escape stripping on the coloured follow path.** Every appended byte
  goes through the classifier in order, as on the plain tail. Pinned by the
  coloured `--follow` gate.

### Build

- **`[test]` manifest scope (cyrius 6.7.6+).** `assert`, `bench` and
  `fnptr` are prepended only to `cyrius test` / `bench` / `fuzz`. `assert`
  left `[deps].stdlib`, so the shipped binary's compile no longer sees it.
- **`[deps.cmdit]`** at 1.5.0, the tag sit pins, so `lib/cmdit.cyr` is one
  file at one version.
- **Release binary 1,476,032 bytes (`CYRIUS_DCE=1`), +61,576 over 1.5.3.**
  About 24 KB is vyakarana's routing and bootstrap code, now reachable.
  The rest is cmdit and the document API. `--agnos` DCE is 1,473,256; the
  plain build 3,483,072. DCE still eliminates dead code rather than
  NOP-filling it.

### Performance

On the release binary, best of 3 × 40 runs:
- highlighting a small file takes 2.56 ms, down from 3.43 ms (−25%),
  because the 49 grammar file reads are gone;
- `--version` takes 0.48 ms, up from 0.40 ms (cmdit's flag table);
- an unhighlighted file takes 0.52 ms, up from 0.42 ms.

### Tests

New smoke gates, each shown to fail before its change:
- **the `--verbose` pins are checked against `cyrius.cyml`** (fails on
  1.5.0, which printed stale pins);
- **routing:**
  - the binary alone highlights, with no `grammars/` anywhere;
  - `--list-languages` equals `grammars/*.cyml` + `plain`;
  - every bundled grammar routes from its first declared extension or
    filename;
  - AArch64 `.s` and the `.asm` vote;
  - new-name user grammars;
  - a same-name user grammar keeps routing;
  - overlay hygiene;
  - the supplement;
  - INFO-013;
- **coloured `--follow`:** identity with the one-shot render, `-n`,
  escapes, truncation (three failures on 1.5.3);
- **the CLI:** `--color always`, `--`, `--help --bogus`, missing values,
  `--plain=1`, `-np`, `-n` / `-N` order.

`tests/owl_config.fcyr` follows the name-based ext table. Its model stores
language names, and a new check proves the stored name is lang.cyr's own
copy.

### Docs

- **Upstream filings** in each owning repo's `docs/development/issues/`:
  - vyakarana's missing routes;
  - cmdit's completion scripts, which complete nothing in the first
    argument of a tool with no subcommands. That bug is why 1.6.0 does not
    expose `--completions` yet.

  The vyakarana private-API filing is updated: owl dropped
  `_grammars_bootstrapped`.
- **ADR 0009** (routing and bundled grammars from vyakarana; partly
  supersedes ADR 0002) and **ADR 0010** (the CLI parsed by cmdit).
- **Updated for 1.6.0:**
  - design-spec §3.2, §3.3, §4.2, §5.1;
  - README (self-contained binary, `-f`);
  - CLAUDE.md (grammars are a reference copy; routing is vyakarana's);
  - the roadmap (1.6.x is now its three blocked items);
  - the audit report (INFO-012 decided, INFO-013 / 014 closed).

## [1.5.3] - 2026-10-31

**A P(−1) audit, hardening and repair pass** over everything since the
1.4.6 audit. Five independent reviews (render paths, parsers,
processes and I/O, the VCS path, memory, performance and tests) found 26
defects in owl and 12 informational items, each reproduced twice before it
was accepted. Every repair has a smoke gate that fails against 1.5.2. Full
report: [`docs/audit/2026-10-31-audit.md`](docs/audit/2026-10-31-audit.md).
Pins and toolchain are unchanged from 1.5.2.

### Security

- **HIGH — file escapes reached the terminal whenever colour was off
  (FINDING-014).** `NO_COLOR`, `--color=never` and `-n` on a pipe all
  turned escape stripping off while owl still drew its frame, so an OSC 52
  clipboard write or a screen clear in a file went straight to the
  terminal. This re-opened FINDING-001 under a common setting. Stripping now
  follows the frame, not the colour.
- **MEDIUM — the `File:` header printed the file name raw (FINDING-015).**
  A name from a glob over a hostile tree (`owl src/*` in a clone) injected
  escapes. It now gets the same control-byte filter as stderr.
- **MEDIUM — stdin ignored `--format=ndjson` and `--hex` (FINDING-016).**
  Raw input reached an ndjson consumer, so a JSON-looking line became a
  forged record.
- **MEDIUM — heap overflow building the user-grammar path from `$HOME` /
  `$XDG_CONFIG_HOME` (FINDING-017),** a sibling of FINDING-007. Proven with
  the poisoned allocator; invisible on stock builds.
- **MEDIUM — a 16 MiB input was tokenized for its first 64 KiB
  (FINDING-018).** ndjson exited 0 with a stream that silently ended at
  64 KiB. The cap is now the stream's real capacity and every feed is
  checked.
- **MEDIUM — a FIFO named `.git/HEAD` or `.sit/HEAD` in any ancestor
  directory hung owl (FINDING-019).** The repo probe no longer opens
  anything.
- **MEDIUM — viewing a file in a repo could cost gigabytes
  (FINDING-020):** 2.5 GB to show five lines of a large file of newlines.
  Files over 8 MiB or 512 Ki lines now skip change markers.
- **MEDIUM — the gutter wrote below a stack buffer from line 1,000,000 on
  (FINDING-023),** and showed line numbers mod 10^6.
- **LOW:**
  - theme names could escape the themes directory, and theme integers
    wrapped i64 (FINDING-031);
  - the user-theme name pointed into a dead stack frame (FINDING-026).

### Fixed

- **Write errors end owl with exit 3 (FINDING-021,** design-spec §9).
  `owl f > /dev/full` and a closed stdout used to exit 0, and with SIGPIPE
  ignored owl spun forever after its reader quit.
- **Memory no longer grows with every highlighted file (FINDING-022).** 60
  files peaked at 238 MB and now peak at 62.5 MB.
- **Flags apply to every file, wherever they appear,** and all are checked
  before anything renders (FINDING-024). `owl a.c -p b.c` highlighted b.c,
  and `owl FILE --bogus` rendered FILE before failing.
- **The pager:**
  - it is no longer orphaned on Ctrl-C;
  - it gets its input when owl starts with fd 0 closed;
  - it receives the whole environment (TERM etc. were dropped past 16 KB);
  - it gets `LESS=FRX` when `LESS` is unset (FINDING-025).
- **Config and theme files:**
  - an 8 KB truncation is now announced and never applies a cut line
    (FINDING-029);
  - `ext.<X>` keys are case-insensitive and last-wins (FINDING-030);
  - a FIFO config or theme no longer hangs owl (FINDING-031).
- **Errors say what happened:** "Permission denied", "Not a directory", "Is
  a directory"; a stdin read failure is reported (FINDING-032).
- **Shebangs with CRLF line endings or a tab separator route**
  (FINDING-033).
- **`--follow`** survives truncation like `tail -f` and says so
  (FINDING-034).
- **No VCS markers for the wrong file:** symlinks, `gitdir:` worktrees and
  submodules, files inside `.git/`, and `..` across a symlink (FINDING-035).
- **Rendering:**
  - no colour codes for lines outside `--line-range`;
  - no stale colour across files;
  - no phantom wrap row on CRLF lines;
  - `-N` wrap rows fit the terminal;
  - the bottom rule starts its own line after a file with no trailing
    newline (FINDING-036).
- **ndjson is valid JSON for any input:** invalid UTF-8 becomes U+FFFD
  (FINDING-037).
- **An unreadable command line** (no `/proc`) is an error rather than a
  silent read of stdin (FINDING-038).
- **The byte at the highlight cap is no longer dropped** in the plain
  fallback (FINDING-028).

### Changed

Behaviour changes, each a fix:

- **Every flag applies to every file** and is validated first;
  `--version` / `--help` anywhere print and exit without rendering.
- **Decorated output strips file escapes whether or not colour is on.**
  Use `-r` for trusted ANSI.
- **A stdout write error exits 3.** EPIPE does so silently.
- **`--follow` takes exactly one file,** not stdin.
- **`--line-range`:** `0`, `0:`, `:0` and numbers over 18 digits are
  rejected (exit 2).
- **Config and theme files must be regular files.** A NUL in a config value
  is a "bad value", and `too many ext overrides (max 16)` is its own
  message.
- **Theme names may not contain `/`.**
- **Change markers are skipped** for files over 8 MiB or 512 Ki lines, for
  symlinks, for files under a `.git` *file*, inside `.git/` or `.sit/`, and
  for paths with `..` after a symlink. `--diff` names the reason.
- **`-p --diff` no longer computes markers** (it never showed them), except
  with `--line-range`, where `--diff` filters.
- **Line numbers of 1,000,000 and up print in full,** one column wider.

### Performance

All output goes through one buffer (`src/out.cyr`), highlight colours come
from a per-render table, an over-cap file is not tokenized first, and an
absent user-grammar directory is probed once instead of 49 times. On the
shipped binary:
- piped output is ~18× faster;
- decorated output ~14×;
- highlighted output ~4×;
- `--format=ndjson` ~6×;
- `-p` is unchanged.

### Tests

- **Every finding has a smoke gate that fails against 1.5.2.** FINDING-017
  needs `OWL_POISON_BIN`, a `cyrius build -D CYRIUS_POISON` binary, and
  NOTE-skips without one.
- **Two vacuous gates are rewritten.** The FINDING-001 gate now asserts the
  exact stripped text; the FINDING-008 gate now requires that colour was
  emitted.
- **`tests/owl.fcyr` gains invariant 6, precision.** Two classifier mutants
  that passed all five old invariants, and smoke, fail it.
- **New `tests/owl_config.fcyr`:** a config and theme parser harness with
  six invariants checked against reference models. It caught 11 planted
  mutations.

### Docs

- **design-spec §3.3 / §3.4 / §4.2 match the shipped CLI.** The old text
  documented `-P`, space-separated values, `--style` lists and `OWL_THEME`,
  none of which exist.
- **`--help` lists the `ext.<ext>` config key.**
- **CLAUDE.md records the new rules:**
  - all stdout goes through `out_write`;
  - stripping follows the frame;
  - highlight memory is ~13×, not 4×.
- **The roadmap is reorganised** into 1.6.x and Beyond.

## [1.5.2] - 2026-10-31

### Fixed

- **Markdown files are recognised by extension.** owl has bundled
  vyakarana's markdown grammar since 1.0.0, and loaded it in both
  bootstrap lists, but the language table had no row for it. As a result:
  - `.md` and `.markdown` reached the grammar only when the file's first
    non-blank line was a `# ` heading (the content sniff), so a README that
    opens with prose, a badge or front matter rendered plain;
  - `--language=markdown` exited 2 with "unknown language";
  - `markdown` was missing from `--list-languages`;
  - an `ext.<x> = markdown` config override was rejected.

  All four now work. `.md` cannot shadow `.mdx` (matching is by suffix), and
  `.mdx` still routes to `mdx`. New smoke gates use a `.md` / `.markdown` file
  that opens with prose, so the content sniff cannot be what passes them. They
  cover the header, `--language=markdown` through stdin, plain mode
  byte-identical to `cat`, and `.mdx` staying `mdx`, and they fail against
  1.5.1.

### Verified

- `cyrius build` host / DCE / `--agnos` / DCE `--agnos` / `--aarch64`: clean,
  with the same link warnings as 1.5.1. Release binary 1,405,840 bytes
  (+8).
- `cyrius test` 7/7, `cyrius fuzz` 1 passed, `cyrius lint` 0 warnings.
- The `ext.<x> = markdown` override was checked on both builds: 1.5.1
  answers `bad value`, 1.5.2 routes the file to markdown.
- `sh scripts/smoke.sh`: green against both the plain and the DCE binary.

## [1.5.1] - 2026-10-31

**Toolchain to cyrius 6.7.18; vyakarana and sit to their latest releases.**
Highlighting changes where vyakarana deliberately moved token boundaries.
Three grammars are new, and the change-marker gutter is fixed for executable
files in git repositories.

### Fixed

- **In a git repository, the gutter marked every line of an executable file
  as added.** Through 1.5.0 (sit 1.7.0), a one-line edit to a mode-100755 file
  in a `.git/` checkout put `+` on every line, so every shell script in a git
  repo showed as entirely new. Regular files were right, and so were native sit
  repositories. sit 1.12.0 reads git tree modes as git wrote them, and owl
  picks that up with the bump. Measured on a 50-line `x.sh` with one line
  edited: 1.5.0 showed 0 `~` and 50 `+`; 1.5.1 shows one `~`. On this repo's
  own `scripts/smoke.sh`, 1.5.0 marked about 1,600 unchanged lines; 1.5.1
  marks exactly git's three hunks. A new smoke gate builds a git fixture with
  an executable file, fails against 1.5.0 (`0 MOD / 20 ADD`), and NOTE-skips
  where `git` is absent.
- **A change that only adds or drops a file's final newline now marks the last
  line `~`**, as `git diff` does (sit 1.7.2). Through 1.5.0 the gutter showed
  nothing.

### Added

- **Three grammars, `nasm`, `mdx` and `lean`** (vyakarana 2.9.9), bringing
  owl to 49. Each is wired into the language tables, both grammar-bootstrap
  lists, `--list-languages` and smoke (extension dispatch, an ANSI probe
  through `--language`, and plain mode byte-identical to `cat`). They route by
  `.nasm`, `.mdx` and `.lean`.
  - **`.asm` deliberately stays `asm_x86_64`.** vyakarana 2.9.9 routes `.asm`
    to `nasm` and relies on a content vote to send GNU-as files back. owl's
    routing is extension-only, so following it would mis-highlight every GAS
    `.asm`. NASM sources reach `nasm` through `.nasm` or `--language=nasm`. A
    smoke gate pins the choice.

### Changed

- **Toolchain `6.7.9` → `6.7.18`, vyakarana `2.5.0` → `2.10.0`, sit `1.7.0` →
  `1.13.0`**, the latest tag of each; both deps pin 6.7.18. `lib/` was
  re-cut from a clean tree and is identical to the 6.7.18 snapshot apart from
  the dep bundles. `grammars/` was re-synced wholesale; 45 of the 46 existing
  files changed upstream.

- **Highlighting changes, on purpose, wherever vyakarana moved a token
  boundary.** Tokenization is vyakarana's job, so these arrive as-is:
  - number literals are one token (2.7.0 / 2.9.7): `0.1`, `1e5` and `1_000`
    each split into pieces before, and so did suffixes like `100u32`;
  - shell `#` mid-word, here-documents and `$0`–`$9` (2.6.0);
  - string prefixes (2.7.1 / 2.9.6) and raw and heredoc delimiters (2.9.5);
  - chunk-invariant streaming for the compose grammars (2.8.0 – 2.9.12),
    which matters because owl feeds per chunk.

  Over vyakarana 2.10.0's corpus, 18 of 49 files change colour.
  **Nothing else changes:**
  - colour stripped, highlighted output reproduces every file byte for byte
    (52/52, with `--tabs=0`);
  - colour-stripped decorated `-n` output, `-p` and `-x` are identical to
    1.5.0 on all 49 comparable files;
  - `-p` still equals `cat` on all 52.

- **sit 1.7.0 → 1.13.0 hardens the path owl's gutter runs in-process.** From
  its 1.7.6 and 1.12.2 audits:
  - `sit_diff_path` no longer keeps every blob it compares on owl's
    never-freed heap (R1);
  - it no longer diffs files that have not changed; an unchanged 16 MiB file
    of newlines used to cost 2.6 GB (R9);
  - it no longer reads through a symlinked directory (G1);
  - `sit_repo_open` in git mode no longer keeps `.git/config` and alternates
    per open (G5);
  - git packs are mapped read-only rather than read onto the heap (1.7.4).

  A sit repository that has been through `sit gc` stores its history in packs,
  which owl 1.5.0 could not read; 1.5.1 can (1.10.0). The read API now takes
  the store lock shared, per call: a running `sit` command never blocks owl,
  and the gutter waits only while a `sit gc` or `fsck --prune` holds it
  exclusively.

- **`[deps].stdlib` gains `mmap` (17 → 18).** From sit 1.7.4 the read fold
  maps packs with `mmap_file_ro`, and the sidecar names it. `cyrius deps` also
  vendors `lib/cmdit.cyr`, sit's CLI dependency; no bundle includes it.

- **`cyrius.lock` regenerated.** It had accumulated commit rows for six tags
  owl no longer declares, kept fail-closed. That started at 1.4.9; the 1.5.0
  lock already carried four of them. 6.7.12+ names each one on every resolve.
  The lock now holds only the three resolved pins (vyakarana, sit, cmdit) and
  67 `lib/` hashes. `--locked` and `--verify` are both clean.

- **One more link warning: `undefined function 'commit_tree_hex'`.** It has
  dangled in sit's read bundle since sit 1.7.6. `cmd_show`, a CLI command
  compiled into the fold, calls it, but it lives in `src/history.cyr`, which the
  read profile omits. It is unreachable from owl (cyrius refuses to emit a
  binary with a *reachable* undefined function). It is not in sit's documented
  list of placeholders (ADR 0013), so it is an upstream bundle-closure gap
  rather than an owl defect.

- **The migration notes were audited against owl's source before the bump**,
  covering every entry for 6.7.10 – 6.7.18 that could change what compiling
  code computes, break a build, or change a stdlib function owl or its folds
  call. Nothing reached owl's code. Facts found on the way:
  - string literals parse `\x??` from 6.7.11, so CLAUDE.md's old "they do
    not" convention and a comment in `src/theme.cyr` are corrected; owl has
    no such literal;
  - 6.7.14 removed the 4,096-run DCE compaction cap (`tests/owl.tcyr`, at 5,199
    unreachable fns, now compacts), so CLAUDE.md's watch rule is updated.

- **`owl --version --verbose`** prints `vyakarana 2.10.0` / `sit 1.13.0` /
  `cyrius 6.7.18`.

- **Release binary 1,332,120 → 1,405,832 bytes (+73,712)** with `CYRIUS_DCE=1`.
  `--agnos` DCE: 1,325,136 → 1,402,992. The plain build is 2,958,232 →
  3,474,312, and unreachable fns rose 3,621 → 4,376. The growth is the deps'
  reachable code: sit's read path (packs, git read parity, the audit fixes)
  and three more grammar blobs, partly offset by vyakarana 2.9.0's blob
  compaction.

### Verified

- `cyrius build` host / DCE / `--agnos` / DCE `--agnos` / `--aarch64`: all clean.
  The link warnings are sit's three `sign` placeholders plus
  `commit_tree_hex`, with no duplicate-symbol or conflicting-value warnings.
- `cyrius test`: 7/7. `cyrius fuzz`: 1 passed (5 invariants). `tests/owl.bcyr`
  builds and runs.
- `sh scripts/smoke.sh`: green against both the plain and the DCE binary,
  including the native-sit gutter gates, the new git executable-file gate, and
  the new grammar gates. The new gates fail against 1.5.0.
- `cyrius lint src/*.cyr`: 0 warnings. None of 6.7.11's new overrun and
  literal-length rules fire, and the two existing deferrals remain.
- **VCS A/B against 1.5.0**: on `cyrius.cyml` and `src/lang.cyr`, `--diff` and
  the TTY gutter are byte-identical. They differ on `scripts/smoke.sh`, where
  1.5.0 was the one that was wrong (see §Fixed). On a 20,000-line file with a
  change, an insert and a delete, both versions agree with git.

## [1.5.0] - 2026-10-31

**Toolchain onto cyrius's 6.7 language line.** This is a minor release
because 6.6 → 6.7 is a language minor, not because owl changed: there is no
flag, output or exit-code change, and owl's output is byte-identical to 1.4.9
(see §Verified).

### Changed

- **Toolchain `6.6.20` → `6.7.9`, vyakarana `2.4.3` → `2.5.0`, sit `1.6.4` →
  `1.7.0`.** vyakarana 2.5.0 and sit 1.7.0 are the only tags of each pinned to
  6.7.9. `lib/` re-cut from a clean tree; apart from the two dep bundles it is
  identical to `~/.cyrius/versions/6.7.9/lib`, and the new `cyrius deps --locked`
  reports `lib/` and `cyrius.lock` exactly as the tags resolve.

  - **vyakarana 2.5.0 has no source, grammar, token-kind or API change.** It
    re-pins the toolchain and nothing more. `grammars/` is byte-identical to the
    2.5.0 tag, so there was nothing to re-sync.
  - **sit 1.7.0 changes nothing owl reaches.** Its read fold grows by 169 lines,
    all CLI code: conflict recording (`conflicts_*`), `cmd_status`'s *Unmerged
    paths*, and `cmd_reset` clearing the record. None of it is on the
    `sit_diff_path` call graph, which is why the unreachable-fn count rose by 10.
    Its headline change binds bearer tokens to remotes (ADR 0014), which is on
    the network path outside the read fold.
  - **The folded layers move with the pin**: patra 1.15.2 → 1.16.0, sigil
    3.13.10 → 3.13.11 (the `sha256` / `sha384` one-shots wipe their state),
    sankoch 2.8.1 → 2.8.3. sit A/B-tested patra 1.16.0's on-disk format in both
    directions (27/27). sit notes that patra 1.16.1 / 1.16.2 (lost acknowledged
    rows, fdatasync errors) only fold at cyrius 6.7.11. owl's gutter only
    *reads* a repo, so that is a write-path item for the next pin, not an owl
    exposure.

- **owl's source was audited against the 6.7.0–6.7.9 migration notes before the
  bump.** Several 6.7 changes alter what *already-compiling* code computes, so a
  green build alone proves nothing for them. Each was searched for in `src/` and
  `tests/` (string literals and comments blanked), and each pattern was checked
  to match a planted positive:
  - no lone `!` (6.7.3: before it, `!x` compiled as `x`);
  - no `~`, and no unary `-` on a name ahead of an operator (6.7.9 changed how
    these bind);
  - no typed pointers or narrow `*T` dereferences (6.7.8 / 6.7.9);
  - no reserved word (`trait` `const` `true` `false` `do` `dyn`) as a name.

  The one `println(<name>)` is `println(OWL_VERSION)` (6.7.6), still pinned by
  smoke's version gates. The pager spawns with raw `sys_fork` / `sys_execve` and
  owl never ignores SIGPIPE, so 6.7.9's signal reset for exec-family children
  doesn't apply.

- **CI install step unchanged.** 6.7.7 changed how cyrius packs release
  tarballs, so the 6.7.9 tarball was listed before relying on it. It still
  unpacks to the single top-level `cyrius-<v>-x86_64-linux/{bin,lib}` that
  `ci.yml` / `release.yml` expect.

- **`owl --version --verbose`** prints `vyakarana 2.5.0` / `sit 1.7.0` /
  `cyrius 6.7.9`.

- **Release binary 1,328,168 → 1,332,120 bytes (+3,952)** with `CYRIUS_DCE=1`
  (`--agnos` DCE: 1,325,264 → 1,325,136). The plain build is 2,946,088 →
  2,958,232. There are 3,621 unreachable fns, still under DCE's 4,096-run
  removal cap.

### Verified

- `cyrius build` host / DCE / `--agnos` / DCE `--agnos` / `--aarch64`: all clean
  on the first build. No source change was needed. The only link warnings are
  sit's three documented dead-path `sign` placeholders.
- `cyrius test`: 7/7. `cyrius fuzz`: 1 passed (5 invariants).
  `tests/owl.bcyr` builds and runs.
- `sh scripts/smoke.sh`: green against both the plain and the DCE binary,
  including the native-sit-repo gutter gates.
- `cyrius lint src/*.cyr`: 0 warnings. The two existing untracked deferrals
  remain.
- **Output A/B against the 1.4.9 binary**: identical in all 288 runs (48
  vyakarana 2.5.0 corpus files × highlight, `-p`, decorated `-n`,
  `--format=ndjson`, `--theme=light`, `-x`). `--diff` and the TTY gutter are
  byte-identical on two modified files; the gutter shows the 3 `~` markers on
  the 3 changed manifest lines in both.

## [1.4.9] - 2026-10-31

### Changed

- **Toolchain `6.6.2` → `6.6.20`, vyakarana `2.4.2` → `2.4.3`, sit `1.6.1` → `1.6.4`.**
  The two dep tags are the last of each line pinned to 6.6.20; the next tag of
  each (vyakarana 2.5.0, sit 1.7.0) moves to cyrius 6.7.x. The four folded
  object-store layers move with the toolchain pin, as they have since 1.4.5.
  `lib/` re-cut from a clean tree; apart from the two dep bundles it is
  identical to `~/.cyrius/versions/6.6.20/lib`.

  - **vyakarana 2.4.3 has no source change**: it re-pins the toolchain and
    regenerates the bundle. No grammar changed, so `grammars/` is not re-synced.
  - **sit 1.6.4 is a P(−1) audit release.** None of its 16 HIGH findings
    concern owl's API surface, but several fixes sit inside the read fold owl
    links, on the path the gutter takes when it opens a `.git/` repo:
    - pack indexes are cached instead of re-read on every object lookup
      (D3, which sit's report names as hitting owl's process);
    - object ids are hex-checked before they reach the git backend, so a
      crafted `tree` value can no longer open a file outside `.git/objects`
      (D8);
    - delta base size and the 16 MiB result ceiling are checked (D10, D5);
    - the inflate ratio cap is raised above what deflate can produce, so
      highly compressible blobs read back (D1);
    - `parse_tree` rejects out-of-order and duplicate entries (X1).

- **`[deps].stdlib` 22 → 17 entries.** `tagged`, `ct`, `keccak`, `bayan` and
  `random` are gone. 1.4.7 had to list the last four by hand because the sit
  sidecar under-reported sigil's crypto follow-throughs. At 6.6.20 each folded
  stdlib module opens with its own compile-checked `# Requires` block, and
  `lib/sigil.cyr` includes all five itself. The usual procedure (trim to the
  union of `dist/sit-read.deps` and `dist/vyakarana.deps`, then read the link
  errors) now finds nothing missing. The trimmed build compiles **the same
  function set** as the full one (3,611 unreachable fns / 1,619,537 bytes in
  both; only layout order differs), and `cyrius deps` still materializes all 58
  `lib/` files from a clean tree.

- **`owl --version --verbose` reports the real pins.** It had printed
  `vyakarana 2.2.3` / `sit 1.0.2` / `cyrius 6.2.25` since 1.4.1, three bumps out
  of date. The roadmap's cmdit survey flagged this.

- **Release binary 2,650,688 → 1,328,168 bytes (−49.9%)** with `CYRIUS_DCE=1`
  (`--agnos` DCE: 1,325,264). This comes from the toolchain, not from owl. At
  6.6.2, DCE replaced unreachable functions with NOPs in place, so the DCE and
  plain builds were the same 2,650,688 bytes. At 6.6.20 it removes them. The
  plain build grew 2,650,688 → 2,946,088 from the larger stdlib snapshot.
  ⚠ Removal has a cap: past 4,096 dead-code runs the compiler skips it and says
  so (`tests/owl.tcyr` already exceeds it). The `owl` binary is below the cap
  today. If it crosses, the release binary roughly doubles with no failure.

### Security

- **INFO-002 is closed upstream.** The stdlib `getenv` read only the first 8 KB
  of `/proc/self/environ`, so `NO_COLOR` / `OWL_PAGER` / `HOME` / `XDG_CONFIG_HOME`
  were silently ignored in a large environment. cyrius **6.5.36** fixed it
  ("`getenv` saw only the first 8 KB of the environment"), so it has been in
  effect since 1.4.8 without being recorded. Measured at this release with a
  12 KB variable ahead of `NO_COLOR`: 0 ESC bytes, against 207 without
  `NO_COLOR`.

### Verified

- `cyrius build` host / DCE / `--agnos` / DCE `--agnos`: all clean, with only
  sit's three documented dead-path `sign` placeholders. vyakarana 2.4.2
  already cleared the `_stream_grow` duplicate.
- `cyrius test`: 7/7. The fuzz harness: OK, 5 invariants. `tests/owl.bcyr`
  builds and runs.
- `sh scripts/smoke.sh`: green against both the plain build and the DCE build.
  The native-sit-repo gutter gates ran, using a fixture built by sit 1.13.0.
- `cyrius lint src/*.cyr`: 0 warnings. The old baseline of 20 `exceeds 120
  characters` warnings is no longer reported at this toolchain. The two
  existing untracked deferrals at `src/main.cyr:13` / `:61` remain.
- **Output A/B against the 1.4.8 binary**: identical in all 192 runs (48
  vyakarana corpus files × highlight, `-p`, decorated `-n`, `--format=ndjson`).
  Also byte-identical: `--diff` and the TTY gutter on two modified files
  (15 KB and 11 KB of decorated output).

## [1.4.8] - 2026-09-11

### Changed

- **Toolchain `6.5.35` → `6.6.2`**, and **vyakarana `2.4.0` → `2.4.2`**.

  The toolchain bump alone left owl red on a collision it could not fix from here:

      error:lib/vyakarana.cyr:3013:1: duplicate fn '_stream_grow' disagrees about
      arity: this one takes 2, the one in lib/sankoch.cyr takes 1

  Both are *private* helpers in two unrelated libraries — vyakarana's takes
  `(s, needed)`, sankoch's takes `(ctx)` — and they never met until owl vendored
  both bundles. Same-name/different-arity has been a hard error since cyrius
  6.5.37. Fixed upstream in vyakarana 2.4.2 (renamed to `_vyk_stream_grow`),
  because sankoch is a folded stdlib; owl just moves the pin.

- **`tests/owl.bcyr` now includes `bench` and `fnptr` itself.** They are deliberately
  NOT in `[deps].stdlib`, because that list is auto-prepended to every surface and
  would link the benchmark harness into the shipped `owl` binary. Including them in
  the harness keeps them on the bench surface only.

## [1.4.7] — 2026-08-22 — sit's read-only fold, `--format=ndjson`, `--follow`, and a fuzz harness that found a hole in 1.4.6's fix

Closes out the 1.4.x follow-up list. Two of the four items landed as
planned, one landed and immediately paid for itself, and one is parked with
its reasons written down.

### Added

- **`--format=ndjson`** — one JSON object per token, for tooling consumers:

  ```
  {"kind":"keyword","start":0,"len":2,"line":1,"text":"fn"}
  ```

  `kind`/`start`/`len` are exactly vyakarana's own `vyk --ndjson` shape, so
  anything written against that keeps working; `line` and `text` are owl's
  additions, since a viewer's consumers want to locate and display a span —
  which is the reason to ask owl rather than vyakarana. Machine output, so
  it forces decorations and colour off and never pages. It needs a grammar
  and says so loudly rather than emitting an empty stream, and oversized
  input is a hard error rather than the viewer's quiet degrade-to-plain: a
  truncated token stream that still parses is worse for a consumer than no
  stream.

  The escaping is exact — `"` and `\`, the two-character forms for
  `\b \f \n \r \t`, `\u00XX` for every other C0 and DEL, and bytes ≥ 0x80
  passed through untouched as UTF-8. Verified by reconstruction: a file
  containing every C0 byte, DEL, a quote, a backslash and multi-byte UTF-8
  (`é 中 🦉`) round-trips from the emitted `text` fields to the original 53
  bytes exactly. A raw ESC in a file comes out as `\u001b`, so file content
  cannot break out of the JSON string.

- **`--follow` / `-f`** — render the file, then keep rendering as bytes are
  appended, like `tail -f`. Forces paging off (there is no end to page to).

  The tail is **not token-coloured**, and the whole session is forced down
  the streaming path so it is consistent from the first byte rather than
  changing appearance partway. That is a deliberate trade: colouring needs
  a tokenbuf whose spans cover the bytes being drawn, and a live stream
  produces absolute offsets while the render loop indexes into the chunk it
  was handed — real work with real correctness risk, for a mode whose value
  is watching new lines arrive. Everything else survives, including the
  part that matters: **escape stripping applies to appended bytes**, so a
  log line carrying a terminal escape is filtered exactly as in the normal
  viewer (verified: an appended OSC 52 clipboard write renders as `ABC`).

- **`tests/owl.fcyr` is a real fuzz harness**, not a reserved slot — the
  1.4.6 audit's own recommendation. Five invariants over the escape
  classifier, each A/B-verified against a deliberately broken build. See
  §Security for what it found on its first run.

- **`src/escape.cyr`** — the escape classifier, split out of `main.cyr`. It
  was always a self-contained state machine over two globals; giving it a
  file makes it directly includable by the harness, which is why the split
  happened. No behaviour change in the move.

### Security

- **HIGH — the escape ceiling added in 1.4.6 could emit a raw ESC
  (FINDING-013).** FINDING-006's fix bounded a stripped sequence and, at
  either bound, "abandoned the sequence and emitted the byte that tripped
  it". For the newline bound that is right — an LF is content. For the byte
  ceiling it is not: the tripping byte can itself be `0x1B`, and owl then
  wrote a raw ESC to the terminal and handed it the following bytes as a
  fresh sequence. That re-opened the FINDING-001 injection the classifier
  exists to close, *in the repair for FINDING-006*.

  Reachable only when the ESC lands exactly on the ceiling byte — 254
  padding bytes after `ESC [` at `ESC_MAX_LEN = 256`. One off-by-one either
  way and the state-0 handler catches it correctly, which is why a
  hand-written test file misses it and why this was found by fuzzing:

  ```
  1.4.6: ^[]52;c;cHduZWQ=^GTAIL   ← raw ESC + a complete OSC 52 clipboard write
  1.4.7: TAIL                      ← 0 ESC bytes
  ```

  Fixed by starting a new sequence instead: an ESC is never content, so
  there is no case where emitting one is correct.

- **The harness needed two attempts before it proved anything, and that is
  worth recording.** Two earlier drafts of the bounded-suppression
  invariant **passed against a build with the ceiling deleted** — first
  because the random byte distribution emitted newlines, which reset the
  machine through the *other* bound; then, after that was fixed, because it
  emitted ESCs, which legitimately restart the budget. Both read like
  coverage and tested nothing. The invariant only acquired teeth once the
  ceiling round was made deterministic — open with `ESC [`, then feed only
  CSI parameter bytes, so nothing in the stream can terminate the sequence
  or restart the budget. The harness now also asserts the ceiling actually
  fired and fails loudly if it did not: a test that cannot prove it
  exercised its own subject should say so rather than pass quietly.

### Changed

- **owl consumes sit's read-only fold, `dist/sit-read.cyr`** (available
  since sit 1.3.0; sit's manifest names owl's gutter markers as the
  motivating consumer). Same public API, with the signing module and the
  entire network stack cut.

  | | 1.4.6 | 1.4.7 |
  |---|---|---|
  | DCE binary | 3,589,048 | **2,953,112** (−17.7%) |
  | `[deps].stdlib` | 38 entries | **22** |
  | `undefined function` link warnings | 15 | **3** |

  The three remaining are `load_signing_seed` / `sign_commit_body` /
  `verify_commit_body`, which sit documents as deliberate dead-path
  placeholders in the read fold. The other twelve were pure noise — a real
  one could have hidden in them.

  Dropped: `slice`, `fnptr`, `thread`, `thread_local`, `sync`, `bench`,
  `net`, `mmap`, `dynlib`, `fdlopen`, `tls`, `tls_native`, `ws`, `http`,
  `sandhi`, `sakshi`. **Kept, and not obvious:** `ct`, `keccak`, `bayan`,
  `random` — the generated sidecar does not list them, exactly as sit's
  manifest warns ("transitive stdlib resolution doesn't follow through enum
  / constant references"). sigil's crypto primitives reach `u256_*` and
  `ct_select` (`ct` + `bayan`, where the old bigint module was folded),
  `_keccak_*` / `shake256`, and `random_bytes`. They were found by trimming
  to the sidecar and reading the link errors, not by inspection — do the
  same on the next bump.

### Not shipped

- **URL / remote-file support is written but parked**, in `src/fetch.cyr`,
  not included in the build. Three independent reasons, any one sufficient:

  1. **It cannot be verified here.** `sandhi_conn_open_fully_timed` returns
     0 with `SANDHI_CONN_OPEN_TIMEOUT` for *every* target tried — a
     known-good local `python3 -m http.server` by IP, the same by hostname,
     and `127.0.0.1:22` — with the sandbox both on and off, while `curl`
     reaches the same server fine. That is a transport failure below owl.
     Shipping a network feature whose happy path has never once executed is
     not something a file viewer should do.
  2. **It costs 521,352 bytes** (measured: 2,948,696 → 3,470,048), giving
     back 81% of the 640 KB the sit-read swap just won.
  3. **It is new inbound network attack surface** — TLS, HTTP framing,
     server-controlled headers — one release after the 1.4.6 audit. It
     deserves its own audit pass, not a ride-along.

  The module is complete and reviewable: two schemes only, no redirect
  following (a 3xx reports its `Location` and exits non-zero), hard size
  cap, explicit timeouts, nothing written to disk, no credentials ever
  sent, non-2xx is an error rather than a rendered error page. Enabling it
  is two changes, both listed in its header.

- **Native AGNOS theming** stays blocked upstream until AGNOS ships its
  system-wide theming primitive. owl's kind_name-keyed theme layer (1.3.0)
  remains the prep; the swap is mechanical when it lands.

### Fixed

- One bug found while writing `fetch.cyr` and worth noting even though the
  module is parked: `sandhi_url_scheme` returns an **enum**, not a string,
  so the original `streq(scheme, "https")` would have dereferenced an
  integer. Corrected to compare against `SANDHI_URL_HTTPS`.

### Notes

- **Two issues filed against cyrius**, in that repo's
  `docs/development/issues/`, each with a standalone minimal repro:
  - `2026-08-22-owl-getenv-8kb-environ-window.md` — INFO-002 from the 1.4.6
    audit. `getenv` reads only the first 8 KB of `/proc/self/environ`, so the
    same variable is found or not found purely by how many bytes precede it.
  - `2026-08-22-owl-private-fns-still-collide-across-files.md` — **this one
    replaces the `_stream_grow` framing carried in 1.4.6's notes, which was
    wrong.** Cyrius has had `private` / `public` since 6.5.0, so the obvious
    read was "neither vyakarana nor sankoch scopes its helper". Testing it
    showed that is not the fix: a `private` fn still loses a `duplicate fn`
    race to a same-named fn in another file, the private file's *own*
    internal calls get rebound, declaring `private` in **both** files does
    not help, and the override **bypasses the arity check that is otherwise
    a hard error** (`_helper(1,2,3)` against a 1-arg winner compiles and
    returns 201; the identical mismatch without a duplicate is
    `error: 'only_one' expects 1 argument, got 3`). Neither library is doing
    anything wrong, so neither is the right place to file. For scale: **0 of
    292** first-party source files across vyakarana / sankoch / sigil /
    patra / sakshi / sit / owl currently declare `private` — and until this
    is fixed, adopting it would not buy collision safety anyway.
- **Gates**: `cyrius test` 7 passed / 0 failed; `cyrius fuzz` 1 passed / 0
  failed (5 invariants); `sh scripts/smoke.sh` green including the new
  FINDING-013 gate; `cyrius lint src/*.cyr` clean on the two new modules;
  host, `--agnos` and both DCE builds clean; plain mode byte-identical to
  `cat`.

## [1.4.6] — 2026-08-22 — P(−1) audit: a 2-byte file prefix could hide the whole file

A full audit, hardening and repair pass over all six `src/*.cyr` modules
(3,906 lines). Seven findings, every one carrying a repro before it was
accepted and a `scripts/smoke.sh` gate after it was fixed — each gate proven
non-vacuous against the 1.4.5 binary. Report:
[`2026-08-22-audit.md`](docs/audit/2026-08-22-audit.md).

No feature or interface change. Two candidates were investigated and
discarded at the repro stage rather than filed; the report records why.

### Security

- **HIGH — an unterminated escape sequence silently suppressed the rest of
  the file, and desynced the line-number gutter (FINDING-006).** The
  escape-strip classifier added for FINDING-001 had no bound on how long a
  sequence could run: once in the CSI state it stayed there until a byte in
  `0x40–0x7E` arrived, dropping everything on the way. A file whose remaining
  bytes never contain a terminator had **all** of them dropped. Measured: a
  442-byte, 40-line file rendered as **0 content bytes** — header frame, one
  empty gutter row, closing rule, **exit 0**, nothing indicating the file had
  content. Reachable with a 2-byte prefix, on the default `owl FILE` path on
  a terminal, no flag required (confirmed under a real PTY).

  Separately, because a swallowed byte skips the `g_line_no` increment, a
  swallowed newline was a line the gutter never counted — `-n` labelled file
  line 2 as "1" and every later number was wrong.

  This is the hidden-content class (cf. CVE-2021-42574 "Trojan Source"), and
  it lands hardest here because owl's whole contract is *show me this file*
  and README §Agent usage documents owl as what an agent reads source with: a
  file carrying an unterminated CSI rendered empty to a reviewer while `cat`,
  `git` and every editor showed the real bytes.

  Fixed with two independent bounds, either of which abandons the sequence and
  **emits** the byte that tripped it: a **newline terminates any in-progress
  sequence** (no escape form admits a raw LF, and terminals abandon on one —
  so this costs nothing in stripping fidelity, bounds suppression to one line,
  and keeps the gutter in step with the file), plus a 256-byte ceiling for the
  no-newline case. FINDING-001's guarantee re-verified after the change: OSC
  52, CSI SGR, OSC 0 + ST, DCS and `ESC 7` all still stripped, **zero** ESC
  bytes surviving.

- **MEDIUM — heap overflow building the config path from the environment
  (FINDING-007).** `_config_resolve_path` appended `$XDG_CONFIG_HOME` (or
  `$HOME`) into a fixed `alloc(1024)` with no length check, so a variable past
  ~1007 bytes wrote off the end with attacker-chosen length and content.
  Confirmed with a canary program using the helpers verbatim: **2017 bytes
  written into a 1024-byte buffer, all 64 canary bytes clobbered.** Now sized
  from the operands, with the `alloc` checked and a `PATH_MAX_SANE` (4096)
  refusal that falls through to the next candidate.

- **MEDIUM — an unvalidated theme colour overran two fixed buffers
  (FINDING-008).** `_theme_parse_int` accumulated digits with no range check
  and `_theme_apply` stored the result straight into the colour globals, which
  reach `ansi_fg` — a 16-byte buffer filled via `_u16_to_ascii`, an 8-byte
  buffer indexed downward from 7. `lineno_color = 999999999999999999` emitted
  a **26-byte** escape out of the 16-byte buffer and walked `_u16_to_ascii`'s
  index 10 bytes below its own. Colours are now validated to `-1..255` at
  parse time, `header_color` / `lineno_color` additionally reject `-1` (their
  call sites never test for it), and `_u16_to_ascii` clamps regardless of
  caller. Longest SGR any theme value can now produce: 12 bytes.

- **LOW — the pager's env forwarding published a pointer to an unterminated
  entry (FINDING-009).** `/proc/self/environ` is read into a fixed 16 KB
  buffer; a larger environment truncates mid-entry, and the walk still handed
  that entry to `execve`, which read past the buffer into adjacent globals.
  Entries are now accepted only if they terminate inside the buffer — provably
  a subset removal, and verified unchanged (46 entries, `PATH` present) on a
  normal environment.

- **LOW — unbounded tab width (FINDING-010).** `--tabs=` / `tabs =` accepted
  any digit string, so one TAB could expand to an arbitrary number of spaces;
  a 20-digit value also overflowed `i64` inside `atoi` before any check on the
  result. Now rejected above 3 digits *before* `atoi`, then bounded to 0–64.

- **LOW — `alloc()` return unchecked at all ~27 call sites (FINDING-011).**
  Failure returns 0 and became a null-pointer write; the largest request is
  16 MB, made twice per file. Load-bearing sites now degrade into paths that
  already exist (highlight → plain streaming, config/theme → "none"), and
  `_user_ext_init` / `_user_theme_init` propagate failure to callers that
  previously discarded it. Same class vyakarana closed at its 2.3.4.

- **LOW — VCS marker table sized from an unvalidated backend value
  (FINDING-012).** `max_line` comes from sit's edit script, and sit reads
  `.git/` repos that may have been cloned from anywhere — the threat model
  sit's own 2026-08-17 audit names. Now fails closed above 16,777,216 lines,
  with the `alloc` checked.

### Fixed

- **`CLAUDE.md` described the opposite of the pager's actual execution model**
  (INFO-001). It claimed `OWL_PAGER` / `PAGER` values "are passed as argv[0],
  never shelled-out"; `start_pager` has always run them through
  `/bin/sh -c`, deliberately, so flag-carrying values work — the contract
  `git` and `man` offer. The design is fine; a security document that
  contradicts the code is not, since it invites a future reviewer to trust a
  boundary that does not exist. Rewritten to describe what the code does, and
  to state the invariant that *is* load-bearing: no path or other file-derived
  string is ever interpolated into that command.

### Notes

- **`NO_COLOR` and every other environment input is silently ignored past
  8 KB** (INFO-002) — the cyrius stdlib's `getenv` reads `/proc/self/environ`
  into an 8 KB buffer and scans only that. Measured: `NO_COLOR=1` yields 0 ESC
  bytes with a small environment and **18** with one over 8 KB. Not repaired
  here — `lib/` is generated and owl must not carry a private `getenv` that
  diverges from every other cyrius consumer; filed for the cyrius repo. It
  does **not** weaken escape stripping: `_strip_active()` keys off
  `g_want_color`, which resolves from TTY detection rather than the
  environment, so a truncated environment can only fail to *enable*
  `NO_COLOR` — erring toward more decoration, never toward passing
  file-origin escapes through.
- **8-bit C1 control bytes are still not stripped, deliberately** (INFO-003).
  In UTF-8 — the only mode in which owl's box-drawing frame renders at all —
  `0x80–0x9F` are continuation bytes, so stripping them would corrupt every
  non-ASCII file owl displays. That is a certain harm against a risk needing a
  non-UTF-8 8-bit terminal. `less` and `bat` make the same call.
- **Gates**: `cyrius test` 7 passed / 0 failed; `sh scripts/smoke.sh` green
  with five new audit gates; `cyrius lint src/*.cyr` unchanged from the 1.4.5
  baseline; host, `--agnos` and both DCE builds clean; plain mode
  byte-identical to `cat` across the full audit corpus, hostile inputs
  included.

## [1.4.5] — 2026-08-22 — toolchain `6.5.35`, deps to latest, and the AGNOS target returns

A refresh with no change to owl's viewer/highlighter/VCS behaviour, but two
structural corrections came with it: the four first-party layers stop being git
deps, and the `--agnos` build lane comes back after five releases disabled. It is
also the release that makes owl build again at all — the 1.4.4 pins do not compile
on `6.5.35`.

Supersedes the in-flight 1.4.4 fix that never shipped — the working tree carried
an unreleased `sit 1.3.4` / `sigil 3.10.0` bump to repair `--agnos` arity errors.
That shape does not build on `6.5.35` either (`_sandhi_conn_open_v6_fully_timed_a`
expects 9 arguments, got 8); the dep refresh below is what actually closes it, so
the entry is folded here rather than kept.

### Changed

- **Toolchain `6.2.37` → `6.5.35`.** Clears the manifest-vs-wrapper pin drift.
  CI reads the version straight out of `cyrius.cyml`, so no workflow edit was
  needed.
- **vyakarana `2.2.3` → `2.4.0`.** The headline upstream change is **streaming
  chunk-invariance**: 2.4.0 fixed five independent root causes that made a
  chunk-fed tokenizer disagree with a whole-buffer one on 13 of 20 corpus files.
  owl drives the streaming API (`tokenize_stream_new` / `_feed` / `_finish`), so
  this lands directly on the highlight path — block comments no longer commit
  early at a chunk boundary, longest-match operator runs no longer split, and pair
  openers straddling a boundary (`<!--`, python triple-quotes) are no longer
  mis-scanned.
- **sit `1.3.4` → `1.6.1`**, tracking its 1.3.5–1.3.8 hardening arc (a `sit merge`
  SIGSEGV, two memory-safety defects in the git packfile reader, an ssh:// argument
  injection, and a sankoch >1 MiB object-corruption fix). owl reaches none of those
  paths — its surface is `sit_repo_open` / `sit_diff_path` / `sit_repo_close` — but
  the packfile reader **is** on owl's read path when the gutter opens a `.git/` repo.
- **`sakshi` / `sankoch` / `sigil` / `patra` are no longer `[deps.<name>]` git
  blocks.** All four are folded into the cyrius stdlib snapshot, so they moved to
  `[deps].stdlib`; the toolchain pin is now the single version lever for them, and
  `cyrius.lock` drops from 6 commit pins to 2 (vyakarana + sit). This tracks the
  same correction sit made at its 1.3.6, and it is not cosmetic: a git pin does not
  merely select a version for owl, it **overlays** the older file on top of the
  snapshot for everything downstream, signalled only by an unnamed "N bundled
  lib(s) differ" warning that `deps --verify` cannot catch (the lock is written
  from disk, so it records the downgraded file's own hash).
- **`[deps].stdlib` gains `thread_local`, `sync`, and the four folded layers**, and
  now mirrors `dist/sit.deps` verbatim. `thread_local` is declaration hygiene of
  the same class as `random` at 1.4.1 — sigil's crypto bank and patra's storage
  slots call it on hot paths, and an undeclared module of this class fails as a
  **runtime** SIGILL rather than a build error.
- **46 bundled grammars (was 45).** `grammars/` re-synced wholesale from vyakarana
  2.4.0 — this picked up `openqasm.cyml` (new upstream at 2.3.5) plus real rule
  changes across 40 existing grammars that owl's copies had drifted behind: 21 new
  `[[rules]]` blocks, 9 new `escape` declarations, and `unicode_ident = true` on 8
  grammars. `openqasm` is wired into `src/lang.cyr` (`.qasm`) and both grammar
  bootstrap lists in `src/main.cyr`, with a new `scripts/smoke.sh` gate
  (`.qasm` header dispatch, `--language=openqasm` ANSI probe, plain-mode
  byte-identity) proven non-vacuous by A/B — it fails against a build with the
  wiring removed.

### Fixed

- **The `sandhi` / `sigil` arity errors that blocked every build.** On `6.5.35`
  neither the released 1.4.4 pins nor the in-flight working tree compiles:
  `_sandhi_conn_open_v6_fully_timed_a` expects 9 arguments and gets 8, and (on the
  1.4.4 pins) `run_capture` expects 5 and gets 2. Both live in materialized `lib/`,
  which is generated — nothing there was edited. Moving the four layers onto the
  stdlib fold is what resolves them, because the fold is what stops a stale git pin
  from overlaying an older file on top of the snapshot.

### Notes on the `_stream_grow` collision

vyakarana and sankoch both define a private `_stream_grow` with incompatible
signatures **and** incompatible struct layouts — vyakarana's is `(s, needed)` over
`buf@0 / len@8 / cap@16`, sankoch's is `(ctx)` over `buf@24 / cap@32 / len@40` —
so the build emits a `duplicate fn` warning. **The direction flipped in this
release**: under the git-dep ordering sankoch was the later definition, and under
the stdlib fold vyakarana is. The warning text changes accordingly, which is worth
knowing before reading it as a regression.

It is inert in both directions, and this was checked directly rather than argued
from the warning text. A build with sankoch's exact body re-inserted as the last
definition — reproducing the pre-1.4.5 ordering against the current tree — produces
**byte-identical** highlighted output to 1.4.5 at 2 KB / 4 KB / 8 KB / 40 KB
(`VYK_STREAM_INIT_CAP` is 4096, so these span the grow threshold), and a probe that
exits 42 the instant the winning definition is entered **never fires**: call sites
inside `lib/vyakarana.cyr` bind to vyakarana's own definition regardless of which
definition the warning names. Independently, sankoch's only caller of its own
version (`stream_write`, its streaming-decompress entry) is not on owl's path at
all — sit reaches sankoch exclusively through one-shot
`zlib_decompress_with_ratio_cap` / `zlib_compress` — and is confirmed dead in the
DCE map. This matches the assessment already recorded in `state.md` since 1.4.0.

A repo-wide sweep for the *silent* half of this hazard class — colliding top-level
globals and enum members, which produce no warning at all, the shape of the patra
`TK_*` / vyakarana `TK_*` collision at 1.4.0 — found **none** across vyakarana
against sankoch / sigil / patra / sakshi / sit / bayan / ct / keccak. The function
collision remains worth an upstream namespacing fix, since inertness here is a
property of owl's current call graph rather than a guarantee.

### Added

- **The `--agnos` build target is back**, disabled since 1.4.0. The blocker was
  sit's transitive stdlib tail (`tls` / `net` / `mmap`) not being agnos-ported;
  sit closed that over 1.3.3–1.3.6 (ssh spawn, then the FS syscall ABI, then the
  stdlib fold). `cyrius build --agnos` and `CYRIUS_DCE=1 cyrius build --agnos` both
  link clean and emit a valid ELF (3,565,168 bytes). Re-enabled in `ci.yml` (build
  + ELF verify) and `release.yml` (build + packaged into the release tarball),
  both of which carried a standing "re-enable when sit's agnos stdlib lands"
  instruction. owl's own `#ifdef CYRIUS_TARGET_AGNOS` gates were never removed.

### Notes

- **Binary size ~2.70 MB → ~3.58 MB** (DCE, 3,584,920 bytes; agnos 3,565,168).
  Compared against 1.4.1's 2,701,824 — the last release that recorded a number —
  since neither the 1.4.4 release nor the in-flight working tree builds under
  6.5.35, so no true 1.4.4 baseline binary exists to diff against. The growth is
  toolchain and dep heft (the 6.2 → 6.5 stdlib arc, vyakarana's streaming rework,
  sit's 1.3.5–1.3.8 hardening), not owl source — `src/` grew by 4 lines.
- **Gates**: `cyrius test` 7 passed / 0 failed; `sh scripts/smoke.sh` OK (M0–M8);
  `cyrius lint src/*.cyr` byte-identical to 1.4.4's findings (20 `exceeds 120
  characters` on pre-existing comment lines + 2 tracked deferrals — zero new);
  plain mode byte-identical to `cat`; `--diff` and the gutter verified against a
  live working-tree change; and `--color=always` output stripped of ANSI verified
  byte-identical to the input across six files up to 400 KB spanning cyrius, cyml
  and markdown.
- **`dist/sit-read.cyr` is the obvious next move and is deliberately not in this
  release.** sit publishes a lean read-only bundle built for exactly this consumer
  — its manifest names owl's gutter markers — with the same public API, the signing
  and network stacks cut, and **16** stdlib leaves instead of 38. It would drop
  owl's whole sit-only tail (`net` / `mmap` / `tls` / `tls_native` / `ws` / `http` /
  `sandhi` / …) and silence the 15 `undefined function` link warnings the full
  bundle emits for its unresolved `wire_ssh` / async transport symbols. It changes
  what owl links, so it wants its own release rather than riding a dep refresh.

## [1.4.4] — 2026-07-07 — `--diff` discovers the file's own repo (walk-up), warns when outside

`--diff` and the gutter now find a file's repo by walking **up** from the file's own path —
checking for a `.sit/` or `.git/` at the file's level and every ancestor — instead of assuming
the process cwd is the repo. A file outside any repo warns `outside of repo - no diff` and shows
no markers, rather than being diffed against an unrelated repo (which marked the whole file
"added"). Closes the relative-`..`-escape edge left open in 1.4.3.

### Changed
- **`src/vcs.cyr`**: unified the Linux and AGNOS paths into one repo-discovery walk-up.
  `_vcs_find_repo_root` now probes **both** `.sit/HEAD` and `.git/HEAD` at every level;
  `_vcs_abspath` canonicalises the arg to an absolute path (getcwd on Linux; require-absolute on
  AGNOS) and `_vcs_normalize` collapses `.`/`..` so a relative arg that escapes the repo is
  discovered from its real location. The file's own repo — not the cwd's — drives the diff, on
  both platforms.

### Fixed
- **`--diff` on a file outside any repo dumped the whole file** (every line marked "added"). owl
  diffed against the cwd repo — which, via sit's `.git`-read backend, is *any* git repo (owl's
  own included) — with a path absent from HEAD but present on disk, so every line read as added.
  owl now resolves the file's own repo (or none) and, when there is none under `--diff`, prints
  `owl: outside of repo - no diff` to stderr and renders no markers. The smoke `--diff on
  non-tracked file` gate asserts the warning.

## [1.4.3] — 2026-07-06 — VCS gutter works on AGNOS (via the sit repo-root port)

The `sit`-backed VCS change-marker gutter — `#ifdef`-gated OFF on AGNOS since 1.4.0 *because* `sit`
`chdir`'d, which AGNOS has no syscall for — now runs on AGNOS. Requires **sit 1.3.2** (fully
repo-root-relative, no `chdir`). This is the "our port debt, not a wall" fix: nothing cut.

### Changed
- **`src/vcs.cyr`**: un-gated the gutter for AGNOS. AGNOS has no cwd, so `vcs_compute_markers` now finds
  the repo root by walking up from the file's absolute path to a `.sit/HEAD` (`_vcs_find_repo_root`),
  tells sit the root explicitly (`sit_set_repo_root`), and diffs the repo-relative path
  (`_vcs_rel_to_root`). The Linux path opens the repo at cwd (`sit_repo_open(".")`) and now makes an
  absolute target repo-relative before diffing (see Fixed); both feed a shared marker-processing tail.
- **`cyrius.cyml`**: `sit` dep → **1.3.2** (the repo-root-relative release); `patra` dep → **1.12.9**
  (the `file_open` agnos-ABI fix its object store transitively needs).

### Fixed
- **AGNOS build unblocked**: `owl --agnos` previously hard-failed at sit's `SYS_CHDIR`; with sit 1.3.2 the
  whole bundle compiles (`sit`'s unused wire/serve/ssh surface is DCE'd on AGNOS). `owl --agnos` builds
  with the gutter live; Linux builds unregressed.
- **`--diff`/gutter no longer marks a whole file "added" when it's outside the repo.** owl passed the
  file path straight to `sit_diff_path`, which resolves the name against HEAD's tree — a path outside
  the cwd repo is absent from HEAD but present on disk, so sit reported every line as added. Because
  sit's library also detects a `.git` repo, running owl from *any* git repo (owl's own included) lit up
  the whole file under `--diff` (e.g. `owl --diff /tmp/other.md`). `vcs_compute_markers` now makes an
  absolute path repo-relative (cwd = repo root, via `getcwd`) and skips files outside the repo — no
  markers. Caught by the smoke `--diff on non-tracked file` gate.

## [1.4.2] — 2026-06-22

### Changed

- **cyrius toolchain pin `6.2.25` → `6.2.37`** (the agnosys-retirement line). The stale
  vendored `lib/` (6.2.25) is refreshed to the 6.2.37 snapshot — the "`./lib/` shadows the
  version-pinned snapshot" warning is gone. **Host build clean; no behavior change.**

### Known — AGNOS build still blocked on the `sit` port (backlog)

- The pin bump clears the *first* `--agnos` blocker (`sit.cyr`'s `SYS_LSEEK` — 6.2.25's
  agnos syscall peer predated `lseek`#58; 6.2.37 has it), but `--agnos` now stops at
  **`SYS_CHDIR`**: `sit` calls `chdir(2)`, which **AGNOS deliberately does not provide** —
  CWD is userland-owned (agnsh tracks its own CWD + passes absolute paths). So `sit`'s
  object store needs an agnos port (absolute-path navigation, no `chdir`; plus its wire/TLS
  tail) before owl's `sit`-backed VCS-gutter path can build `--agnos`. The working agnos
  owl remains the **cat-only** build (pre-`sit`, the 1.3.x lineage) — that's what ships in
  the agnos install media today.

## [1.4.1] — 2026-06-19

Toolchain + dependency refresh on the 1.4.x line. **No `src/*.cyr`
behaviour change** — owl's viewer/highlighter/VCS surface is untouched
except the version-banner triple. The load-bearing manifest change is one
new stdlib declaration (`random`) dragged in by the sit object-store
bump. Tracks sit's own [1.0.2] refresh, which moved the same dep set
under the same cyrius 6.2.25 pin.

### Changed

- **Toolchain pin: cyrius 6.2.2 → 6.2.25.** No source changes required.
- **Dep bump: sit 1.0.1 → 1.0.2** plus its object-store stack —
  `sakshi 2.3.0 → 2.4.0`, `sankoch 2.3.1 → 2.4.4`, `sigil 3.7.13 → 3.9.1`,
  `patra 1.11.2 → 1.12.0`. Versions match sit 1.0.2's own `[deps]` pins.
  vyakarana stays at **2.2.3** (already current). sit 1.0.2 is a
  toolchain/dep refresh of its own with no public-surface change — the
  `sit_*` / `ann_*` library API owl consumes (`sit_repo_open` /
  `sit_diff_path` / `sit_repo_close` + `ann_*` accessors) is unchanged, so
  `src/vcs.cyr` and the gutter renderer are untouched.
- **`[deps] stdlib` gains `random`.** sigil 3.9.1 reworked ed25519
  keypair generation to source entropy via the cyrius stdlib
  `random_bytes` (`lib/random.cyr`) instead of calling `getrandom`
  directly. owl never generates keys, but `dist/sit.cyr`'s concatenated
  bundle references the symbol, so it must resolve at compile time even
  though DCE strips it from owl's binary. Without the declaration the
  link leaves `random_bytes` undefined (in sit itself this manifests as a
  `sit key generate` SIGILL / exit 132). The 43-line module adds
  `random_bytes` only and stays well under the 256-global cap. (The
  toolchain pulls stdlib modules into `lib/` via `cyrius lib sync`; `lib/`
  is gitignored vendored output.)

### Verified

- `cyrius build` + `CYRIUS_DCE=1 cyrius build` clean under cyrius 6.2.25.
- `cyrius test` — unit gates green.
- `sh scripts/smoke.sh` — all M0–M8 gates green; the sit-backed VCS
  marker + `--diff` gates built a real sit repo fixture and asserted
  MOD/ADD markers via `sit_diff_path` (executed, not skipped).
- `cyrius lint src/*.cyr` — 0 warnings.
- `owl --version --verbose` reports `owl 1.4.1` / `vyakarana 2.2.3` /
  `sit 1.0.2` / `cyrius 6.2.25`.

### Notes

- **Binary size ~2.70 MB** (DCE, 2,701,824 bytes) — up ~39 KB from
  1.4.0's ~2.66 MB (2,662,096), the cost of 6.2.25 stdlib/dep heft (sit
  reports the same ~38 KB bump on its side). The sit-only stdlib tail
  still waits on the cyrius 6.x lib-streamlining arc for a trim.
- Build emits the documented benign co-link warnings: a
  `duplicate symbol 'SANDHI_CONN_OFF_FD'` and `duplicate fn '_stream_grow'`
  (last-definition-wins, inert) plus `undefined function` notes for sit's
  async/ssh/wire surface (DCE-stripped, owl never calls them) — all
  match sit 1.0.2's own changelog. The pre-1.4.1 `random_bytes` undefined
  warning is gone now that `random` is declared.

## [1.4.0] — 2026-06-14

Opens the **1.4.x feature line** with its headline item: the **SIT
dependency swap**. owl's VCS change-marker gutter no longer shells out
to `git diff` — it reads the working-tree-vs-HEAD diff directly from
[sit](https://github.com/MacCracken/sit)'s library (`sit_diff_path`).
Toolchain moves to cyrius **6.2.2** and vyakarana **2.2.3**.

### Changed

- **VCS markers now come from sit's library, not `git`.** `src/vcs.cyr`
  is rewritten: the `fork` + `execve("git", "diff", "--no-color",
  "-U0", …)` scaffold (and its hand-written unified-diff hunk parser)
  is replaced by `sit_repo_open(".")` → `sit_diff_path(repo, path)` →
  `sit_repo_close(repo)`, walking sit's LCS edit script
  (`ann_kind`/`ann_new`) into the same ADD/MOD/DEL per-line markers the
  gutter has always emitted. **The five-fn public interface
  (`vcs_compute_markers`, `vcs_mark_for_line`, `vcs_enabled`,
  `vcs_reset`, `set_style`) is unchanged** — main.cyr and the gutter
  renderer are untouched. A change run with adds-only → ADD, adds+dels
  → MOD, dels-only → DEL anchored on the line before the lost content,
  reproducing the prior git `-U0` semantics. Verified byte-for-byte in
  `scripts/smoke.sh` against a real sit repo fixture.
- **Toolchain pin: cyrius 6.1.14 → 6.2.2.**
- **Dep bump: vyakarana 2.2.1 → 2.2.3** (CI/docs/language-table touch-ups
  upstream; no owl-visible behaviour change).
- **New deps:** `sit 1.0.1` plus its transitive object-store stack
  (`patra 1.11.2`, `sigil 3.7.13`, `sankoch 2.3.1`, `sakshi 2.3.0`).
  owl's `[deps] stdlib` widened to sit's union (adds `slice`, `chrono`,
  `fnptr`, `thread`, `freelist`, `bayan`, `ct`, `keccak`, `bench`,
  `net`, `mmap`, `dynlib`, `fdlopen`, `tls`, `tls_native`, `ws`, `http`,
  `sandhi`) so `dist/sit.cyr`'s full bundle compiles; DCE strips the
  unused serve/wire/http surface from the binary.

### Security

- **The git subprocess class is closed by construction.** With no
  `fork`/`execve` on the VCS path, the shell-injection (audit
  FINDING-003) and path-quoting (FINDING-005) classes no longer have a
  subprocess to exploit — markers are computed in-process by sit's
  library. `-r` / escape-stripping defaults are unchanged.

### Fixed

- **patra symbol collision (filed + fixed upstream as patra 1.11.2).**
  The first co-link of vyakarana + sit→patra surfaced a silent
  symbol clash: patra's SQL-tokenizer `enum TokType` and vyakarana's
  public token-kind palette both defined `TK_IDENT` / `TK_COUNT` with
  different values. cyrius's flat namespace resolved both to one
  definition (no warning for enum-vs-`var` data symbols), so inside
  patra `TK_IDENT` became `0` — aliasing patra's own `TK_EOF = 0` —
  and every SQL identifier tokenized as EOF, breaking `patra_query`
  and making every diff line read as ADD. Fixed upstream by
  namespacing patra's enum (`TK_* → SQLT_*`, patra 1.11.2); the broader
  stdlib/lib constant-collision class is filed for the cyrius toolchain
  (`cyrius/docs/development/issues/2026-06-14-stdlib-constant-value-collisions.md`).

### Known limits

- **sit markers require running from the repo root.** sit 1.0.1's
  `sit_repo_open` does not search upward for a `.sit/` root, so markers
  appear only when owl is invoked from the directory holding `.sit/`
  with a repo-root-relative path. Outside a sit repo the gutter
  silently shows no markers (same no-op as git-not-a-repo before the
  swap). A directory tracked only by git shows no markers — there is no
  git fallback.
- **The agnos build target is temporarily disabled** (commented out in
  `ci.yml` / `release.yml`). owl's viewer core stays agnos-capable and
  the `#ifdef CYRIUS_TARGET_AGNOS` gates (pager / VCS / ioctl / readlink)
  remain in the source, but linking sit drags in its transitive stdlib
  (`tls`/`net`/`mmap`/…) which is not yet agnos-ported — agnos TLS is
  unimplemented and `lib/mmap.cyr` references `CLONE_VM`, absent from the
  agnos syscall variant. cyrius has no conditional deps, so the agnos
  build can't skip sit. Re-enable once sit's stack is agnos-clean; owl's
  VCS gutter already no-ops on agnos via the `#ifdef`.

### Verified

- `cyrius build` + `CYRIUS_DCE=1 cyrius build` clean under cyrius 6.2.2.
- `cyrius test` — unit gates green.
- `sh scripts/smoke.sh` — all M0–M8 gates green; the M6 marker gate and
  the `--diff` gate now build a real sit repo fixture (init → commit →
  modify) and assert MOD (`~`) on the changed line + ADD (`+`) on the
  appended line via `sit_diff_path`. The gates skip with a stderr NOTE
  (they do not silently pass) when no `sit` binary is found; set
  `OWL_SIT_BIN` in CI.
- `cyrius lint src/*.cyr` — 0 warnings.
- `owl --version --verbose` reports `owl 1.4.0` / `vyakarana 2.2.3` /
  `sit 1.0.1` / `cyrius 6.2.2`.

### Notes

- **Binary size jumps to ~2.6 MB** (DCE) from 1.3.x's ~459 KB — the
  cost of linking sit's object-store stack (patra B+tree store, sigil
  hashing, sankoch compression, sakshi). DCE strips sit's unused
  serve/wire/http/ssh surface but the diff path genuinely needs the
  store layer. Accepted for 1.4.0; the cyrius 6.x lib-streamlining arc
  (cleaner per-symbol includes) is expected to trim the sit-only tail.

## [1.3.8] — 2026-06-09

### Fixed

- **agnos: `owl FILE` printed its usage instead of the file.** Two AGNOS-only bugs,
  both surfaced by AGNOS's 1.44.x agnsh→owl delegation smoke (`agnsh-delegation-test.py`):
  1. **Entry form** — `var r = main();` ran at module scope, i.e. during gvar-init,
     *before* cycc emits the init-rsp capture (placed after gvar-inits as of cyrius
     6.1.14) — so `argc()`/`argv()` read 0/null and owl saw no positional → help.
     Fixed with the canonical bare top-level call (`_owl_entry();`).
  2. **fnptr** — cyrius pin **6.0.56 → 6.1.14** + re-vendored `lib/`, so `lib/fnptr.cyr`
     carries the `CYRIUS_TARGET_AGNOS` fncall branch (without it the allocator vtable
     returned 0 on agnos). Same class as kriya 1.1.2 / agnoshi 1.4.9.
  Now `owl -p FILE` (byte-identical) and decorated `owl FILE` read files on agnos —
  owl is AGNOS's `cat`. Host build + behavior unchanged.

## [1.3.7] — 2026-06-09

### Added

- **AGNOS target support — owl now builds `--agnos`** and runs as a file viewer on
  the sovereign OS. Cyrius pin bumped **5.10.10 → 6.0.56** (the release that landed
  `CYRIUS_TARGET_AGNOS`); compiles clean against 6.0.x with no source changes to the
  viewer/highlighter core. agnos-unavailable facilities are gated behind
  `#ifdef CYRIUS_TARGET_AGNOS`: the **pager** (`start_pager`/`stop_pager` — no
  fork/execve on agnos → output goes straight to stdout), the **VCS gutter**
  (`_run_git_diff` — no git/fork → disabled, same as git-not-installed on Linux),
  **terminal-size ioctl** (`_term_cols` → default 80 cols), **tty detection**
  (`is_tty` → reports tty so ANSI syntax-colour stays on; the fb console interprets
  SGR per agnos 1.43.2), and **`/proc/self/exe` readlink** (`_resolve_grammars_dir`
  → falls back to the compiled-in vyakarana grammars). Host (Linux) behavior is
  unchanged — every gate's `#ifndef` branch keeps the prior code. CI/release now
  build + ship the agnos binary (`owl_agnos`) alongside the host build.

## [1.3.6] — 2026-05-09

Final catchup patch on top of 1.3.1's vyakarana 2.x bump and
the single owl-side refactor in the catchup queue. **Lifts
`HIGHLIGHT_MAX` from 128 KB to 16 MB** by hoisting the
streaming-tokenizer lifecycle (`new` / `feed*` / `finish` /
`free`) out of `render_highlighted_buf` and up into the slurp
callers in `render_fd` (stdin) and `render_path` (file). The
read loop now feeds each `file_read` chunk to vyakarana
incrementally, so scanner state stays bounded by the live
in-progress span (vyakarana 2.0.1's rolling-buffer cap) rather
than total input. **The 1.3.x catchup window closes here.**

### Changed

- **`HIGHLIGHT_MAX` 131072 → 16777216** (128 KB → 16 MB) to
  match vyakarana's `VYK_STREAM_CAP`. Files between the old
  cap and the new cap now highlight cleanly; previously they
  fell back to plain rendering with a `too large for
  highlighting (> 128 KB)` stderr notice. Allocation here is
  bump-allocator virtual address space; physical pages commit
  lazily on write so small files don't pay the 16 MB cost in
  practice.
- **`render_highlighted_buf` replaced by
  `_render_highlighted_with_tb(buf, n, tb)`.** The byte-by-byte
  render loop that walks the slurped buffer alongside a
  populated tokenbuf is now keyed off the tokenbuf the slurp
  caller produces, not a `(buf, lang)` pair the function
  tokenizes itself. The old wrapper is removed — both call
  sites (`render_fd`, `render_path`) drive the streaming
  tokenizer themselves and forward to the helper, so the
  one-shot wrapper had no callers and would have been
  speculative API surface (per CLAUDE.md "no premature
  abstraction").
- **Stdin slurp path (`render_fd`)** now opens the stream
  before the read loop; calls `tokenize_stream_feed(s, big +
  total, got)` after each successful `file_read`; on overflow
  frees the stream and falls back to plain streaming with the
  same shape as before; on success calls
  `tokenize_stream_finish` + `_render_highlighted_with_tb`. If
  the stream-ctor fails (grammar dropped between the
  `has_grammar` probe and the read loop), falls back to
  `render_fd_loop` cleanly.
- **File slurp path (`render_path`)** matches the stdin path's
  shape, with one extra wrinkle: the `first_n` bytes already
  buffered in `first_buf` (read upstream for binary detection)
  get fed via `tokenize_stream_feed(s, big, first_n)` before
  the read loop body so the stream sees the file in order.
- **Fallback notice tail** changed from `KB)` to `MB)` and the
  printed-cap math from `HIGHLIGHT_MAX / 1024` to `/ 1048576`
  — at 16 MB, KB units would print "16384 KB" which is harder
  to read than "16 MB". Local var rename `kb` → `mb` at both
  notice sites.

### Verified

- `cyrius build` + `CYRIUS_DCE=1 cyrius build` clean under
  pinned cyrius 5.10.10.
- `cyrius test` — unit gates green.
- `sh scripts/smoke.sh` — all M0–M8 gates green; new gate
  generates a ~256 KB Python fixture (well past the old
  128 KB cap, well under the new 16 MB cap), renders it under
  `--color=always`, and asserts both that ANSI escapes appear
  AND that the `too large for highlighting` stderr notice
  does NOT fire. Same gate runs for the stdin path via
  `--language=python` redirect.
- `owl --version --verbose` reports `vyakarana 2.2.1` /
  `cyrius 5.10.10`.

### Notes

- **The 1.3.x catchup window is closed.** All seven 2.1.x
  grammars wired (1.3.2–1.3.5) and the 2.0.1-unblocked
  HIGHLIGHT_MAX lift shipped (1.3.6). Forward work moves to
  whatever upstream releases next — sit's library export
  remains the only externally-tracked dependency for the SIT
  VCS swap.
- **Truly streaming render (no full-file resident) is a
  larger refactor.** owl still keeps the slurped source
  resident for the byte-by-byte render walk; the lift here
  caps owl-side memory at 16 MB max and vyakarana-side at
  the rolling-buffer span (typically a few KB). A full
  streaming render would interleave `file_read` →
  `tokenize_stream_feed` → `tokenize_stream_drain` →
  per-chunk render-and-discard, with bookkeeping for tokens
  that span chunk boundaries. Out of scope for this patch;
  filed for whenever a multi-MB-per-line input shows up.

## [1.3.5] — 2026-05-09

Fourth catchup patch on top of 1.3.1's vyakarana 2.x bump.
Wires the **vyakarana 2.1.3 grammar** (Terraform / HCL) into
owl's language table and bootstrap. Closes the 2.1.x grammar
batch — 2.1.x added 7 grammars (PowerShell, Crystal, Julia,
Vue, Svelte, Nix, Terraform); owl 1.3.2–1.3.5 wired all
seven. No toolchain pin movement.

### Added

- **Terraform / HCL highlighting.** `.tf` / `.tfvars` / `.hcl`
  extension dispatch + ANSI tokenization via
  `grammars/terraform.cyml`. The HashiCorp Configuration
  Language that Terraform / Packer / Vault / Nomad / Consul
  all consume; the upstream grammar is named `terraform`
  because that's what most users will search for, but it
  covers any HCL-shaped input. Grammar handles both `#` and
  `//` line comments + `/* … */` block comments, the `=>`
  for-expression operator (longest-match before `=`), the
  `...` spread operator (3-byte), and kebab-case idents
  (`-` in `ident_cont`) for `aws_s3_bucket` /
  `azurerm_role_assignment` / `my-bucket` style names.
  Block syntax `resource "type" "name" { ... }` tokenizes
  naturally — no special block-header token kind needed.

### Changed

- **`LANG_COUNT` 44 → 45** with `lang_name(44)` =
  `"terraform"`.
- **`docs/grammar-coverage.md`** updated with three terraform
  gap rows: heredocs (variable terminator); string
  interpolation `${expr}` per ADR 0003; splat shorthand
  `aws_instance.web.*.id` where `*` tokenizes as a 1-byte op
  amid the dotted access.

### Verified

- `cyrius build` + `CYRIUS_DCE=1 cyrius build` clean under
  pinned cyrius 5.10.10.
- `cyrius test` — unit gates green.
- `sh scripts/smoke.sh` — all M0–M8 gates green; new gates
  lock `.tf` / `.tfvars` / `.hcl` → `(terraform)` extension
  detection (all three exts route to the same grammar) and
  ANSI emission for `--language=terraform` (the `=>` for-
  expression operator + kebab-case idents exercise the
  Terraform-specific paths).
- `owl --version --verbose` reports `vyakarana 2.2.1` /
  `cyrius 5.10.10`.

### Notes

- **2.1.x batch closed for owl.** The seven grammars vyakarana
  shipped during the 2.1.x window (2.1.0 PowerShell + Crystal
  + Julia; 2.1.1 Vue + Svelte; 2.1.2 Nix; 2.1.3 Terraform)
  are all wired. Catchup queue advances to 1.3.6 — the
  HIGHLIGHT_MAX lift unblocked by vyakarana 2.0.1's rolling-
  buffer scanner.

## [1.3.4] — 2026-05-09

Third catchup patch on top of 1.3.1's vyakarana 2.x bump.
Wires the **vyakarana 2.1.2 grammar** (Nix) into owl's
language table and bootstrap. No toolchain pin movement —
still cyrius 5.10.10 + vyakarana 2.2.1; the grammar file has
been in `dist/vyakarana.cyr` since 1.3.1.

### Added

- **Nix highlighting.** `.nix` extension dispatch + ANSI
  tokenization via `grammars/nix.cyml`. The functional
  configuration language behind NixOS, home-manager, and
  the Nix package ecosystem. Grammar handles Nix-specific
  quirks: `//` is set merge / update (NOT a line comment;
  longest-match before anything else); `++` list
  concatenation; `->` implication; `?` has-attribute test;
  `@` "as" pattern in function args. Idents accept `'` and
  `-` so Haskell-prime names (`iter'`, `prev'`) and
  kebab-case names (`home-manager`, `nixpkgs-unstable`)
  tokenize as a single ident. `''…''` indented multi-line
  strings via 2-byte pair rule. `/* … */` block comments +
  `#` line comments.

### Changed

- **`LANG_COUNT` 43 → 44** with `lang_name(43)` = `"nix"`.
- **`docs/grammar-coverage.md`** updated with four nix gap
  rows (string interpolation per ADR 0003, path literals,
  indented-string escape edge cases, URL literals).

### Verified

- `cyrius build` + `CYRIUS_DCE=1 cyrius build` clean.
- `cyrius test` — unit gates green.
- `sh scripts/smoke.sh` — all M0–M8 gates green; new gates
  lock `.nix` → `(nix)` extension detection and ANSI
  emission for `--language=nix` (the `let` keyword + `//`
  set-merge op + kebab-case ident exercise the Nix-specific
  paths).
- `owl --version --verbose` reports `vyakarana 2.2.1` /
  `cyrius 5.10.10`.

### Notes

- Catchup queue advances to 1.3.5 (vyakarana 2.1.3 —
  Terraform / HCL).

## [1.3.3] — 2026-05-09

Second catchup patch on top of 1.3.1's vyakarana 2.x bump.
Wires the **vyakarana 2.1.1 SFC batch** (Vue, Svelte) into
owl's language table and bootstrap, AND introduces a new
top-level reference doc — `docs/grammar-coverage.md` — that
aggregates the per-grammar gap notes scattered across the 43
bundled `grammars/*.cyml` files into a single discoverable
table.

### Added

- **Vue SFC highlighting.** `.vue` extension dispatch + ANSI
  tokenization via `grammars/vue.cyml`. HTML-shaped outer
  tokenizer with Vue-shorthand prefixes (`@` for `v-on`, `#`
  for `v-slot`) in operators. `<script>` bodies route through
  the JavaScript grammar via vyakarana's compose rule;
  `<style>` bodies route through CSS. `<template>` content
  stays with the outer Vue tokenizer so `@click` / `:prop`
  attribute shorthand renders distinctly.
- **Svelte SFC highlighting.** `.svelte` extension dispatch +
  ANSI tokenization via `grammars/svelte.cyml`. Same shape as
  Vue minus the `<template>` block (Svelte's template lives at
  the file's top level). `$` operator covers reactive
  declarations (`$:`).
- **`docs/grammar-coverage.md`** — new top-level reference
  doc. Aggregates the "Known gaps" / "Documented limitations"
  / "Known cosmetic gaps" notes that live in every
  `grammars/*.cyml` header into a single scannable table:
  one row per gap with columns for **language**, **gap**,
  **severity** (cosmetic vs. semantic), **in sample corpus?**,
  and **tracking ADR**. Lead section identifies the eight
  recurring gap shapes (string interpolation per
  [vyakarana ADR 0003](https://github.com/MacCracken/vyakarana/blob/main/docs/adr/0003-string-expansion-not-retokenized.md);
  variable-length delimiters; numeric underscores; float
  literals split on `.`; C-family char-literal split — closed
  by [ADR 0010](https://github.com/MacCracken/vyakarana/blob/main/docs/adr/0010-char-literal-default.md)
  for grammars that opt in; regex literals; compose-rule
  attribute-bearing-tag fallback per
  [ADR 0013](https://github.com/MacCracken/vyakarana/blob/main/docs/adr/0013-grammar-composition.md);
  predeclared idents staying as `TK_IDENT` per
  [ADR 0004](https://github.com/MacCracken/vyakarana/blob/main/docs/adr/0004-shell-builtins-as-ident.md))
  so the per-grammar table doesn't have to repeat each
  rationale. Grammar file headers stay the source of truth;
  the new doc is a reader-friendly index.

### Changed

- **`LANG_COUNT` 41 → 43** with `lang_name(41)` = `"vue"`,
  `lang_name(42)` = `"svelte"`.
- **Documentation reference set extended.** `state.md`
  references `grammar-coverage.md`; future grammar bumps
  refresh both files in the same patch.

### Verified

- `cyrius build` + `CYRIUS_DCE=1 cyrius build` clean.
- `cyrius test` — unit gates green.
- `sh scripts/smoke.sh` — all M0–M8 gates green; new gates
  lock `.vue` → `(vue)`, `.svelte` → `(svelte)` extension
  detection and Vue `@click` shorthand emits ANSI under
  `--color=always --language=vue`.
- `owl --version --verbose` reports `vyakarana 2.2.1` /
  `cyrius 5.10.10`.

### Notes

- Catchup queue advances to 1.3.4 (vyakarana 2.1.2 — Nix).
- The grammar-coverage doc is a discoverability win, not a
  scope expansion: every gap was already documented
  somewhere. Adding new grammars in future patches needs an
  entry in the table at the same time, alongside the existing
  per-language wiring template.

## [1.3.2] — 2026-05-09

First catchup patch on top of 1.3.1's vyakarana 2.x bump.
Wires the **vyakarana 2.1.0 grammar batch** (PowerShell,
Crystal, Julia) into owl's language table and bootstrap. No
toolchain pin movement — still cyrius 5.10.10 + vyakarana
2.2.1; the grammar files have been in `dist/vyakarana.cyr`
since 1.3.1, this patch just lights up owl's wiring.

### Added

- **PowerShell highlighting.** `.ps1` / `.psm1` / `.psd1`
  extension dispatch + ANSI tokenization via
  `grammars/powershell.cyml`. Verb-Noun cmdlets
  (`Get-ChildItem`, `Set-Variable`) tokenize as one ident
  (`-` in `ident_cont`); alphabetic operators (`-eq`,
  `-and`, `-match`) longest-match before bare `-`. Variables
  via `$` in `ident_start` (`$args`, `$_`,
  `$PSScriptRoot`). Block + line comments. Both string forms
  (single literal, double interpolated). Case-insensitive
  keywords. Shebangs: `pwsh`, `powershell`.
- **Crystal highlighting.** `.cr` extension dispatch + ANSI
  tokenization via `grammars/crystal.cyml`. Ruby-shaped
  tokenizer with `?` and `!` in `ident_cont` for predicate-
  style and mutating-method names (`empty?`, `push!`,
  `is_a?`). `@` in `ident_start` for instance vars. The
  `<=>`, `===`, `=~`, range `..`/`...`, splat `**` operator
  surface.
- **Julia highlighting.** `.jl` extension dispatch + ANSI
  tokenization via `grammars/julia.cyml`. `@` in
  `ident_start` for macros (`@show`, `@time`,
  `@inbounds`). `!` in `ident_cont` for mutating-method
  names (`push!`, `sort!`). `::` type annotations. Triple-
  quoted strings (`"""..."""`) and backtick command
  literals. Block comments (`#=...=#`) + line comments
  (`#`).

### Changed

- **`LANG_COUNT` 38 → 41** with `lang_name(38)` =
  `"powershell"`, `lang_name(39)` = `"crystal"`,
  `lang_name(40)` = `"julia"`.
- **Shebang detection** picks up `pwsh` / `powershell` →
  `powershell` per the standard `lang_shebangs(i)` table.

### Verified

- `cyrius build` + `CYRIUS_DCE=1 cyrius build` clean.
- `cyrius test` — unit gates green.
- `sh scripts/smoke.sh` — all M0–M8 gates green; new gates
  lock `.ps1` → `(powershell)`, `.cr` → `(crystal)`, `.jl` →
  `(julia)` extension detection, `#!/usr/bin/env pwsh` →
  `(powershell)` shebang detection, and ANSI emission for
  `--language=julia` (the `@show` macro exercises the `@`-in-
  ident_start trick).
- `owl --version --verbose` reports `vyakarana 2.2.1` /
  `cyrius 5.10.10`.

### Notes

- Catchup queue advances to 1.3.3 (vyakarana 2.1.1 — Vue +
  Svelte SFC).

## [1.3.1] — 2026-05-09

Toolchain bump to vyakarana 2.x. Cyrius pin moves
5.9.43 → 5.10.10; vyakarana tag moves 1.11.0 → 2.2.1. The
load-bearing piece is the **breaking-API migration from
`tokenize_source(src, lang)` to the push-based streaming
primitive** introduced by vyakarana 2.0.0
([ADR 0017](https://github.com/MacCracken/vyakarana/blob/main/docs/adr/0017-streaming-api.md)).
This cut delivers the migration with no other behavioural
changes — per the catchup-via-patches plan, the seven new
grammars in vyakarana's 2.1.x window (powershell, crystal,
julia, vue, svelte, nix, terraform) and the
`HIGHLIGHT_MAX` lift unblocked by 2.0.1's rolling-buffer
scanner are deferred to subsequent 1.3.x patches.

### Changed

- **`render_highlighted_buf` migrated to the streaming
  tokenize API.** The single owl call site at
  `src/main.cyr:1220` switches from
  `tokenize_source(buf, lang)` to the five-call dance:
  `tokenize_stream_new(lang)`, `tokenbuf_new()`,
  `tokenize_stream_feed(s, buf, n)`,
  `tokenize_stream_finish(s, tb)`, `tokenize_stream_free(s)`.
  Behaviour unchanged — owl drives a one-shot feed because
  the highlight path is HIGHLIGHT_MAX-bounded (128 KB).
  The streaming benefit (memory bound by longest in-progress
  span, not total input) lands when owl rewires the slurp
  path to multi-chunk feed; tracked as a 1.3.x catchup
  patch.
- **Comments updated.** Three sites at `src/main.cyr` that
  referenced `tokenize_source uses strlen internally` (the
  reason owl always alloc'd HIGHLIGHT_MAX + 1) updated. The
  trailing-NUL is preserved defensively for cstr-shape paths
  but is no longer load-bearing for tokenization itself —
  streaming feed takes explicit length.
- **Toolchain pin bump: cyrius 5.9.43 → 5.10.10.** No source
  changes required for the cyrius bump itself.
- **Toolchain dep bump: vyakarana 1.11.0 → 2.2.1.** Public
  surface owl uses today: streaming primitive (new),
  tokenbuf accessors (`tokenbuf_count`, `tokenbuf_start`,
  `tokenbuf_len`, `tokenbuf_kind` — unchanged), kind
  constants + `kind_name` (unchanged), `has_grammar`,
  `grammar_load`, `registry_init`, `registry_add`,
  `_grammars_bootstrapped` flag (all unchanged). The 1.12.0
  → 1.13.3 prep window added fuzz/audit/perf-baseline work
  with no public surface changes. 2.1.0 → 2.1.5 added 7
  grammars (deferred). 2.2.0 was a vyakarana-internal cyrius
  pin bump. 2.2.1 fixed a streaming compose-rule prefix-
  buffering bug owl doesn't currently exercise (HTML/Vue/
  Markdown compose rules), but the fix lands transparently
  via the dep bundle.

### Fixed

The first build attempt of 1.3.1 surfaced two coupled bugs —
both fixed in this same cut:

- **`detect_language_from_content` collision with vyakarana
  2.x.** vyakarana's pre-2.0 prep wave added a public
  `detect_language_from_content(src, src_len)` that ships in
  `dist/vyakarana.cyr`'s `[lib] modules`. owl's own
  `detect_language_from_content(buf, n)` from the M1.4
  content-detection drop (1.1.4) collided with it; cyrius's
  "last definition wins" warning became a CI failure once
  2.2.1 pulled the function into the lib bundle. Renamed
  owl's to `_owl_detect_language_from_content` per the
  existing `_owl_*` convention used elsewhere
  (`_owl_load_grammar`, `_owl_bootstrap_grammars`). Single
  caller in `src/main.cyr` updated. owl's content-detection
  semantics unchanged — anchored `{`/`[`/`---`/`#` patterns
  for json/toml/yaml/markdown routing.
- **CI workflow installed cyrius into the wrong layout.**
  Pre-1.3.1 the `Install Cyrius toolchain` step in
  `.github/workflows/ci.yml` and `release.yml` dumped the
  release tarball flat into `~/.cyrius/{bin,lib}/`. The
  cyrius binary actually locates per-arch stdlib peers (e.g.
  `lib/syscalls_x86_64_linux.cyr` — where `SYS_DUP` lives)
  via `~/.cyrius/versions/<active>/lib/`, the cyriusly-shape
  versioned layout. Flat-only worked by accident for projects
  whose source didn't reach an arch-peer-only symbol; owl's
  pager.cyr touches `SYS_DUP` and broke loudly under the
  vyakarana 2.x bump (the bigger include surface raised the
  cost of stdlib-resolution failure). Both workflows now
  install into `~/.cyrius/versions/<v>/{bin,lib}/`, symlink
  `~/.cyrius/{bin,lib}` to the active version, and write
  `~/.cyrius/current` to record it. Reproduced locally by
  faithfully replaying the workflow's tarball-install steps
  in a clean `HOME`, then verified the patched layout
  produces a green build.

### Verified

- `cyrius build` + `CYRIUS_DCE=1 cyrius build` clean under
  both layouts:
  - cyriusly-managed local install.
  - The exact CI-replica path (faithful tarball install into
    a clean `$HOME` with the new versioned-tree layout +
    symlinks). Pre-fix this path failed with
    `error:src/pager.cyr:110: undefined variable 'SYS_DUP'`.
- `cyrius test` — unit gates green.
- `sh scripts/smoke.sh` — all M0–M8 gates green; existing
  highlight smoke (`.rs` ANSI emission, `.go` / `.zig` /
  `.cyml` / `.ll` / `.java` / `.sql` / `…` extension
  detection + ANSI) covers the migrated path end-to-end.
- `cyrius lint` — duplicate-fn warning gone; no new warnings
  introduced.
- `owl --version --verbose` reports `vyakarana 2.2.1` /
  `cyrius 5.10.10`.

### Notes

- **`HIGHLIGHT_MAX` lift now unblocked upstream.**
  vyakarana 2.0.1's rolling-buffer scanner caps live span
  at 16 MB rather than total input. owl can now highlight
  files of arbitrary size as long as the longest
  in-progress span (block comment, multi-line string,
  fenced body) fits in 16 MB. The lift work is mechanical
  given the streaming primitive is already in place — drive
  `tokenize_stream_feed` per chunk during the slurp instead
  of one-shot at the end. Tracked as a 1.3.x catchup patch.
- **7 vyakarana 2.1.x grammars deferred.** powershell +
  crystal + julia (2.1.0); vue + svelte (2.1.1); nix
  (2.1.2); terraform (2.1.3). Each lands in its own owl
  patch following the 1.2.x cascade pattern (same
  per-language wiring template — `lang_name` / `lang_exts`
  entry in `src/lang.cyr` + `_owl_load_grammar` call in
  `_owl_bootstrap_grammars` + smoke gate).
- **SIT VCS swap stays parked.** Sit is at 0.7.6 (no
  `[lib]`, no `dist/sit.cyr`); the v0.7.7 library-export
  slot owl filed on sit's roadmap hasn't shipped yet.

## [1.3.0] — 2026-05-08

Toolchain refresh + vyakarana 1.8.0 → 1.11.0 cascade in one cut.
Cyrius pin moves 5.9.41 → 5.9.43 (two patch slots, compiler-internal
fixes). vyakarana spans three minors but only one carries owl-side
work — 1.9.0 brings two new grammars (`cyml`, `llvm_ir`) and
redirects `.cyml` from `toml` to the new `cyml` grammar. 1.10.0
formalises a theme-palette contract (architecture note 004) that
owl now honours by dispatching `theme_token_color` via
`kind_name(k)` strings. 1.11.0 adds an LSP semantic-tokens bridge
(`src/lsp.cyr`) — useful to editor consumers like cyim, not to
owl's viewer surface; consumed for free as part of the dep bundle.

### Added

- **CYML highlighting.** `.cyml` extension dispatch + ANSI
  tokenization via `grammars/cyml.cyml` (vyakarana 1.9.0).
  Self-hosting payoff for the AGNOS toolchain — owl now renders
  cyrius dependency manifests, yukti config, vidya content
  samples, and its own `cyrius.cyml` through one bundled grammar.
  `---` 3-byte operator (CYML's TOML-header / markdown-body
  delimiter) tokenizes correctly; backtick spans render as
  string.
- **LLVM-IR highlighting.** `.ll` extension dispatch + ANSI
  tokenization via `grammars/llvm_ir.cyml`. `@global`,
  `%struct.Token`, `!llvm.module.flags` all tokenize as a single
  ident (vyakarana 1.9.0 puts `@`/`%`/`!` in `ident_start`).
  Comprehensive keyword set covers type literals, instruction
  set, function attributes, calling conventions, and comparison
  predicates.

### Changed

- **`.cyml` redirected from `toml` → `cyml`.** At 1.2.6,
  `lang_exts(8)` included both `.toml` and `.cyml` so cyrius
  manifests labeled as `(toml)`. vyakarana 1.9.0 ships a
  dedicated `cyml` grammar that handles the format's `---`
  delimiter and backtick-string shape; owl's `lang_exts(8)`
  drops `.cyml` and a new `lang_name(36) = "cyml"` /
  `lang_exts(36) = ".cyml"` entry takes over. Header label
  changes from `(toml)` to `(cyml)` for any `.cyml` file.
  Regression-locked in `scripts/smoke.sh`.
- **`LANG_COUNT` 36 → 38** with `lang_name(36)` = `"cyml"`,
  `lang_name(37)` = `"llvm_ir"`.
- **`theme_token_color` now dispatches via `kind_name(k)`
  strings** per vyakarana 1.10.0 architecture note 004
  (theme-palette contract: kind_name strings are the stable
  identifier across the 1.x line; the integer enum is an
  implementation detail). Switches `if (kind == 1) { … }` to
  `if (streq(kind_name(kind), "keyword") == 1) { … }`. Same
  10-color palette per bundled theme; same return values; the
  diff is conformance, not behaviour. If a future vyakarana cut
  renames any of the 10 canonical strings, owl breaks loudly at
  the streq site instead of silently mis-coloring on a
  re-ordered enum. The user-theme path was already string-keyed
  at the loader (CYML `token.<name>` keys); user-theme storage
  stays integer-indexed but the lookup now uses
  `kind_is_valid(kind)` rather than the open-coded
  `kind < 0 || kind > 9` bounds check.
- **Toolchain pin bump: cyrius 5.9.41 → 5.9.43.** No source
  changes required.
- **Toolchain dep bump: vyakarana 1.8.0 → 1.11.0.** Public
  tokenizer API unchanged across the window. 1.9.0's grammar
  additions are wired here. 1.10.0's `vyk --theme=` CLI flag is
  not consumed (CLI-only, not in `[lib] modules`); the
  consumer-integration guide and architecture note 004 are
  documentation owl now conforms to. 1.11.0's
  `lsp_kind_from_token_type` / `lsp_kind_from_standard_index`
  bridge is editor-consumer surface (cyim et al.), not used by
  owl's viewer path; ships in the dep bundle but DCE-strips
  cleanly.
- **Minor version bump.** First minor since 1.2.0 — closes the
  vyakarana 1.9.0 grammar batch and the 1.10.0 contract
  conformance in one cut. The 1.10.0 / 1.11.0 dep bumps that
  carry no owl source changes ride along rather than each
  consuming their own patch slot (no point shipping a CHANGELOG
  entry that says "no source changes").

### Verified

- `cyrius build` + `CYRIUS_DCE=1 cyrius build` clean.
- `cyrius test` — unit gates green.
- `sh scripts/smoke.sh` — all M0–M8 gates green; new gates lock
  `.cyml` → `(cyml)` (with explicit regression check against the
  prior `(toml)` label), `.ll` → `(llvm_ir)`, and ANSI emission
  for both under `--color=always --language=…` from stdin.
- `owl --version --verbose` reports `vyakarana 1.11.0` /
  `cyrius 5.9.43`.

### Notes

- SIT VCS swap stays parked. Sit is at 0.7.6 (no `[lib]` clause,
  no `dist/sit.cyr`); the v0.7.7 library-export slot owl filed
  on sit's roadmap hasn't shipped yet.
- vyakarana 1.10.0's pre-2.0 prep wave is now visible — the
  consumer-integration guide and architecture note 004 are
  signposts that the 2.x break (streaming tokenizer; lifts
  owl's `HIGHLIGHT_MAX` cap) is coming. Streaming tokenizer
  itself is still parked on vyakarana 2.x.

## [1.2.6] — 2026-05-08

vyakarana 1.7.0 → 1.8.0 — DevOps + infrastructure batch
(Dockerfile, Makefile, INI). Closes the "Further bundled-grammar
broadening" 2.x backlog item; the bundled palette now stands at
36 grammars / 35 named languages.

### Added

- **Dockerfile highlighting.** Filename-shape detection (no
  extension): exact basename `Dockerfile` / `Containerfile`, or
  any `name.Dockerfile` / `name.Containerfile` suffix per
  vyakarana 1.8.0 wiring. ANSI tokenization via `grammars/
  dockerfile.cyml`. Case-insensitive instruction heads (`FROM`
  / `from` / `From`) work via vyakarana ADR 0011 — owl gets the
  fold for free.
- **Makefile highlighting.** Filename-shape detection: exact
  basename match for `Makefile`, `makefile`, `GNUmakefile`. ANSI
  tokenization via `grammars/makefile.cyml`. All four GNU Make
  assignment forms (`=` / `:=` / `?=` / `+=`) and the conditional /
  include / define / export keyword set route through the same
  default scanner.
- **INI highlighting.** `.ini`/`.conf`/`.cfg`/`.properties`
  extension dispatch and ANSI tokenization via `grammars/ini.cyml`.
  Dotted-key sections (`[auth.providers.github]`) tokenize as a
  single ident (`.` in `ident_cont` per vyakarana grammar).

### Changed

- **Filename-shape detection added to `src/lang.cyr`.** New
  helpers `_path_ends_with` (case-sensitive end-match) and
  `_path_filename_match` (exact basename, `/<name>` basename, or
  `.<name>` suffix) feed the new dispatch block in
  `detect_language_from_path` that runs before the extension
  table. Required because Dockerfile/Makefile carry no
  conventional extension.
- **`LANG_COUNT` 33 → 36** with `lang_name(33)` =
  `"dockerfile"`, `lang_name(34)` = `"makefile"`, `lang_name(35)`
  = `"ini"`.
- **Toolchain dep bump: vyakarana 1.7.0 → 1.8.0.**

### Verified

- `cyrius build` + `CYRIUS_DCE=1 cyrius build` clean.
- `cyrius test` — unit gates green.
- `sh scripts/smoke.sh` — all M0–M8 gates green; new gates lock
  filename-shape detection for Dockerfile (basename + `.Dockerfile`
  suffix + Containerfile alias), Makefile (uppercase, lowercase,
  `GNUmakefile`), and `.ini` extension dispatch.
- `owl --version --verbose` reports `vyakarana 1.8.0` /
  `cyrius 5.9.41`.

## [1.2.5] — 2026-05-08

vyakarana 1.6.0 → 1.7.0 — markup + styling batch (HTML, XML,
CSS, SCSS).

### Added

- **HTML highlighting.** `.html`/`.htm` extension dispatch +
  ANSI tokenization via `grammars/html.cyml`. `<!-- … -->` block
  comments via vyakarana's pair-rule shape.
- **XML highlighting.** `.xml`/`.xsl`/`.xsd`/`.svg` extension
  dispatch + `grammars/xml.cyml`. `<![CDATA[ … ]]>` data
  sections tokenize as a single string per vyakarana grammar.
- **CSS highlighting.** `.css` extension dispatch +
  `grammars/css.cyml`. `@media` / `#hero` / `--color-bg` (CSS
  custom properties) all tokenize cleanly.
- **SCSS highlighting.** `.scss`/`.sass` extension dispatch +
  `grammars/scss.cyml`. `$variable` syntax + `//` line comments
  + the SCSS at-rule keyword set.

### Changed

- **`LANG_COUNT` 29 → 33** with the four new entries.
- **Toolchain dep bump: vyakarana 1.6.0 → 1.7.0.**

### Verified

- `sh scripts/smoke.sh` locks `.html` → `(html)`, `.xml` →
  `(xml)`, `.css` → `(css)`, `.scss` → `(scss)` extension
  detection.

## [1.2.4] — 2026-05-08

vyakarana 1.5.0 → 1.6.0 — data / query / IDL batch (SQL,
GraphQL, Protobuf). Picks up the new
`case_insensitive_keywords` default from vyakarana ADR 0011 by
proxy: enabled in `grammars/sql.cyml`, so `SELECT` / `select` /
`Select` all keyword-color through owl's existing tokenize +
ANSI emission path with no source changes on the owl side.

### Added

- **SQL highlighting.** `.sql` extension dispatch + ANSI
  tokenization via `grammars/sql.cyml`. ANSI SQL:1992 baseline;
  dialect extensions (PostgreSQL / MySQL / SQLite / T-SQL)
  documented in the grammar header as fork candidates.
- **GraphQL highlighting.** `.graphql`/`.gql` extension dispatch
  + `grammars/graphql.cyml`. `$variable` and `@directive` syntax
  tokenize as one ident.
- **Protobuf highlighting.** `.proto` extension dispatch +
  `grammars/protobuf.cyml`. proto2 + proto3 surface covered.

### Changed

- **`LANG_COUNT` 26 → 29** with the three new entries.
- **Toolchain dep bump: vyakarana 1.5.0 → 1.6.0.**

### Verified

- `sh scripts/smoke.sh` locks `.sql` → `(sql)` and the
  case-insensitive ANSI gate (`select * from users;` lower-case
  still emits ANSI keyword spans through vyakarana ADR 0011).

## [1.2.3] — 2026-05-08

vyakarana 1.4.0 → 1.5.0 — functional tier batch (Elixir, OCaml,
Haskell). No new vyakarana scanner extensions; all three grammars
sit on top of the 1.2.1 `char_literal` pipeline (OCaml's `'a` type
variables fall through the same yield path Rust lifetimes use).

### Added

- **Elixir highlighting.** `.ex`/`.exs` extension dispatch +
  ANSI tokenization via `grammars/elixir.cyml`. Module attribute
  (`@`) syntax and the `|>` / `<-` / `->` / `=>` / `::` operator
  set covered.
- **OCaml highlighting.** `.ml`/`.mli` extension dispatch +
  `grammars/ocaml.cyml`. `(* … *)` block comments via vyakarana
  pair rule.
- **Haskell highlighting.** `.hs`/`.lhs` extension dispatch +
  `grammars/haskell.cyml`. Prime-suffixed identifiers (`rest'`,
  `f''`) tokenize as a single ident; the monadic / applicative
  operator surface (`>>=`, `>>`, `<$>`, `<*>`, `<|>`) keyword-
  colors through the standard pipeline.
- **Shebang hints.** Added `elixir` and `ocaml` / `ocamlrun` to
  `lang_shebangs` so `#!/usr/bin/env elixir` style scripts
  detect.

### Changed

- **`LANG_COUNT` 23 → 26** with the three new entries.
- **Toolchain dep bump: vyakarana 1.4.0 → 1.5.0.**

### Verified

- `sh scripts/smoke.sh` locks `.ex` / `.ml` / `.hs` extension
  detection.

## [1.2.2] — 2026-05-08

vyakarana 1.3.0 → 1.4.0 — scripting + mobile batch (PHP, Ruby,
Lua, Swift). Covers two of the languages explicitly named in the
2.x roadmap "Further bundled-grammar broadening" candidate list
(ruby, lua, swift, plus php from the same release).

### Added

- **PHP highlighting.** `.php`/`.phtml` extension dispatch +
  ANSI tokenization via `grammars/php.cyml`. PHP 8 surface:
  `enum`, `readonly`, `match`, `fn`, `mixed`, `never`. `$variable`
  syntax tokenizes as one ident.
- **Ruby highlighting.** `.rb` extension dispatch +
  `grammars/ruby.cyml`. `@instance` and `$global` variables, the
  `<=>` / `===` / `=~` operator set.
- **Lua highlighting.** `.lua` extension dispatch +
  `grammars/lua.cyml`. Both `--[[ ]]` long-comment and `-- …\n`
  line-comment forms (vyakarana grammar uses pair-rule ordering
  per its architecture note 003 to ensure the longer prefix
  wins).
- **Swift highlighting.** `.swift` extension dispatch +
  `grammars/swift.cyml`. `"""…"""` multi-line strings; `..<` /
  `...` ranges; `??` / `?.` nil-handling operators.
- **Shebang hints.** Added `php`, `ruby`, `lua`, `swift` to
  `lang_shebangs` so script files with the matching shebang
  detect even without an extension.

### Changed

- **`LANG_COUNT` 19 → 23** with the four new entries.
- **Toolchain dep bump: vyakarana 1.3.0 → 1.4.0.**

### Verified

- `sh scripts/smoke.sh` locks `.php` / `.rb` / `.lua` / `.swift`
  extension detection plus the ruby shebang gate
  (`#!/usr/bin/env ruby` → `(ruby)`).

## [1.2.1] — 2026-05-08

vyakarana 1.2.4 → 1.3.0 — JVM + C-family batch (Java, Kotlin,
C++, C#).

### Added

- **Java highlighting.** `.java` extension dispatch + ANSI
  tokenization via `grammars/java.cyml`. Java 21 surface:
  `record`, `sealed`, `permits`, `non-sealed`, `yield`, `var`.
  `@` and `$` in `ident_start` so `@Override` and
  compiler-generated names tokenize as a single ident.
- **Kotlin highlighting.** `.kt`/`.kts` extension dispatch +
  `grammars/kotlin.cyml`. Elvis (`?:`), safe-call (`?.`),
  not-null assert (`!!`), data/sealed-class keyword set.
- **C++ highlighting.** `.cpp`/`.cc`/`.cxx`/`.hpp`/`.hxx`
  extension dispatch + `grammars/cpp.cyml`. C++20-era surface
  (concepts, modules, coroutines, three-way `<=>`). **`.h`
  stays C** — header-extension disambiguation between C and
  C++ is impossible without content inspection, and C is the
  more common owl input.
- **C# highlighting.** `.cs`/`.csx` extension dispatch +
  `grammars/csharp.cyml`. C# 12-era surface including `record`,
  `init`, `with`, LINQ contextual keywords.

### Changed

- **`LANG_COUNT` 15 → 19** with the four new entries.
- **Toolchain dep bump: vyakarana 1.2.4 → 1.3.0.**

### Verified

- `sh scripts/smoke.sh` locks `.java` / `.kt` / `.cpp` / `.cs`
  extension detection plus a `--language=java` ANSI emission
  gate.

## [1.2.0] — 2026-05-08

Toolchain refresh + vyakarana 1.2.x closeout (1.2.0 → 1.2.4).
Cyrius pin moves 5.9.36 → 5.9.41 (five `5.9.x` minor slots'
worth of compiler-internal fixes; nothing owl exercises broke).
vyakarana picks up `char_literal` (1.2.1 — already enabled in
the c/rust/go/zig grammars owl ships, so 4 known-failing vidya
samples drop to zero token errors with no owl change), and the
two assembler grammars (`asm_x86_64` at 1.2.2, `asm_aarch64` at
1.2.3). 1.2.4 was a vyakarana-side closeout — no behavioural
changes for owl. This is the first patch in the 1.2.x lockstep
series tracking vyakarana 1.2.x → 1.8.x.

### Added

- **x86_64 assembly highlighting.** `.s`/`.asm` extension
  dispatch defaults to `asm_x86_64` (Intel-syntax GAS) per
  vyakarana 1.2.2 wiring. ANSI tokenization via
  `grammars/asm_x86_64.cyml`. `.section` / `.text` / `.global` /
  `.byte` / `.cfi_*` etc. promote to keyword via the words rule;
  opcodes (`mov`, `call`, `jne`, `xor`, `syscall`) and registers
  (`rax`, `rdi`, `eax`) stay `TK_IDENT` per vyakarana ADR 0004.
  AT&T-syntax samples (`mov $1, %rax`) are not yet supported —
  documented in the grammar header as a future ADR candidate.
- **aarch64 assembly highlighting.** No default extension
  (`.s`/`.S` belongs to x86_64); ARM users pass
  `--language=asm_aarch64` explicitly. ANSI tokenization via
  `grammars/asm_aarch64.cyml`. `b.eq`/`b.ne`/`b.lt`/`b.hi`
  conditional branches tokenize as a single ident (vyakarana
  puts `.` in both `ident_start` and `ident_cont`); `!`
  write-back addressing operator covered.

### Changed

- **`LANG_COUNT` 13 → 15.** `src/lang.cyr` gains
  `lang_name(13)` = `"asm_x86_64"` / `lang_exts(13)` =
  `".s .asm"` and `lang_name(14)` = `"asm_aarch64"` /
  `lang_exts(14)` = `""` (filename dispatch via explicit
  `--language=`).
- **Toolchain pin bump: cyrius 5.9.36 → 5.9.41.** No source
  changes required — the 5.9.36 → 5.9.41 window shipped no
  breaking changes to the stdlib surface owl imports.
- **Toolchain dep bump: vyakarana 1.2.0 → 1.2.4.** Public
  tokenizer API unchanged across the bump (token kinds,
  `tokenize_source(src, lang)`, tokenbuf accessors stay
  compatible). vyakarana's `Grammar` record grew at 1.2.1
  (`char_literal` flag, GRAMMAR_SIZE 144 → 152) but owl reads
  via the public accessors so this stays transparent.
- **Minor version bump.** First minor bump since 1.1.0 — opens
  the 1.2.x patch series for the vyakarana 1.3.0 → 1.8.0
  lockstep cascade landing in 1.2.1 through 1.2.6.

### Verified

- `cyrius build` + `CYRIUS_DCE=1 cyrius build` clean.
- `cyrius test` — unit gates green.
- `sh scripts/smoke.sh` — all M0–M8 gates green; new gates lock
  `.s` → `(asm_x86_64)` extension detection plus
  `--language=asm_x86_64` and `--language=asm_aarch64` ANSI
  emission probes.
- `owl --version --verbose` reports `vyakarana 1.8.0` /
  `cyrius 5.9.41` (the minor slot ships the final pin set;
  intermediate patches inherit it as the cascade lands in one
  drop on 2026-05-08).

### Notes

- The 1.2.x patch line is shipped as one drop on 2026-05-08;
  each entry above documents one vyakarana minor's worth of
  language wiring. End state at 1.2.6: `LANG_COUNT` = 36, 36
  bundled grammars, vyakarana 1.8.0, cyrius 5.9.41.

## [1.1.12] — 2026-05-08

vyakarana 1.2.0 picks up Go and Zig — owl wires both into language
detection, the grammar registry, and `--list-languages`.

### Added

- **Go highlighting.** `.go` extension detection, `--language=go`
  validation, and ANSI tokenization via vyakarana 1.2.0's
  `grammars/go.cyml` (predeclared identifiers like `len` / `nil` /
  `iota` tokenize as `ident`, not `keyword`, per vyakarana ADR 0004).
  `grammars/go.cyml` synced from the upstream drop.
- **Zig highlighting.** `.zig` extension detection,
  `--language=zig` validation, and ANSI tokenization via vyakarana
  1.2.0's `grammars/zig.cyml` (`@`-prefixed builtins like `@import`
  / `@TypeOf` tokenize as a single `ident` per vyakarana ADR 0007).
  `grammars/zig.cyml` synced from upstream.

### Changed

- **Toolchain dep bump: vyakarana 1.1.0 → 1.2.0.**
  `cyrius.cyml [deps.vyakarana].tag` and the `--version --verbose`
  banner string updated in lockstep. Public tokenizer API unchanged
  across the bump — token kinds, `tokenize_source(src, lang)`,
  tokenbuf accessors, and the `Grammar` record layout are all
  compatible. Cyrius pin stays at `5.9.36`.

- **`LANG_COUNT` 11 → 13.** `src/lang.cyr` gains `lang_name(11) = "go"`
  / `lang_exts(11) = ".go"` and `lang_name(12) = "zig"` /
  `lang_exts(12) = ".zig"`. `bootstrap_grammars` in `src/main.cyr`
  loads `go.cyml` and `zig.cyml` from both the user-overlay path
  (`$XDG_CONFIG_HOME/owl/grammars/`) and the bundled exe-relative
  path. Existing 11-language behavior is unchanged.

- **`--list-languages`** now reports 13 entries (`plain`, the prior
  10, plus `go` and `zig`).

### Verified

- `cyrius build` + `CYRIUS_DCE=1 cyrius build` clean.
- `cyrius test` — 7/7 unit gates green.
- `sh scripts/smoke.sh` — all M0–M8 gates green; new gates lock
  `(go)` / `(zig)` headers via extension detection and confirm
  `--color=always --language=go` / `--language=zig` from stdin emits
  ANSI tokens.
- `cyrius lint src/*.cyr` — 0 warnings.
- `owl --version --verbose` reports `vyakarana 1.2.0` / `cyrius
  5.9.36`.

### Notes

- DCE binary: 225,672 bytes (~220 KB; +520 bytes vs 1.1.11). Most
  of the delta is the two new compiled-in grammar tables; owl-side
  source growth is small (~4 lines in `main.cyr` for the bootstrap
  calls, ~3 in `lang.cyr` for the table entries).
- `grammars/go.cyml` and `grammars/zig.cyml` are runtime data
  shipped alongside the binary — installed-binary packaging needs
  to copy these alongside the existing 11.
- vyakarana streaming tokenizer is **not** in the 1.2.x line, so
  the 2.x `HIGHLIGHT_MAX`-lift item stays parked.

## [1.1.11] — 2026-05-08

Last 1.x polish item closed: exact-gutter wrap math.

### Fixed

- **Wrap budget now tracks the actual gutter width per file.** Pre-1.1.11
  `resolve_mode` always subtracted the VCS-on (11-col) gutter when
  computing `g_wrap_cols`, regardless of whether the change-marker
  cell was actually rendering. Under `--style=no-changes` the marker
  cell stays off and the gutter is only 9 cols wide, so wrapped
  content stopped 2 cols short of the right rule — a cosmetic gap
  the v1.1.x roadmap had carried since 1.1.8.

  Two changes drive the fix (`src/main.cyr`):
  - New `g_wrap_term_cols` global caches the resolved terminal width
    once at `resolve_mode` time.
  - New `_recompute_wrap_cols()` helper picks the gutter width from
    `vcs_enabled()` (9 cols when 0, 11 cols when 1) and recomputes
    `g_wrap_cols`. It runs from `resolve_mode` (initial) and again
    after every `vcs_compute_markers(path)` so per-file VCS state can
    re-widen or re-narrow the budget.

  Default-style behavior is unchanged — the marker cell is always in
  play in decorated mode (its slot renders as a space outside a repo),
  so `g_wrap_cols` still resolves to `terminal − 11`. Plain mode
  (`-p`) and `--wrap=never` paths are untouched.

### Added

- **Smoke gates locking the gutter math** (`scripts/smoke.sh`):
  - `--style=no-changes -n` at 80-col fallback fits exactly 71 chars
    of content (a 71-char line does not wrap, a 72-char line does).
  - Default style (marker cell in play) preserves the 69-char budget
    — a 70-char line still wraps. Catches regressions in either
    direction.

### Notes

- DCE binary: 225,152 bytes (~220 KB; +256 bytes vs 1.1.10 — the
  new helper, the cache global, and the recompute callsite). DCE and
  non-DCE remain the same size, not byte-identical.
- `src/main.cyr`: ~1,922 → ~1,957 lines.
- vyakarana stays pinned at 1.1.0; cyrius stays at 5.9.36. The 1.2.x
  vyakarana line is on track to broaden bundled-grammar coverage —
  streaming tokenizer (the gate for raising owl's `HIGHLIGHT_MAX`)
  is *not* on the 1.2.x list, so the 2.x backlog item stays parked.

## [1.1.10] — 2026-05-08

Toolchain + tokenizer-dep refresh. No behavior change for end users;
under the hood owl now rides the latest cyrius and picks up vyakarana
1.1.0's grammar polish for C, Rust, TOML, and Markdown.

### Changed

- **Toolchain pin bumped to cyrius 5.9.36** (was 5.7.12).
  `cyrius.cyml [package].cyrius`, the `--version --verbose` banner
  in `src/main.cyr print_version`, and the install-step refs in
  `README.md` / `CONTRIBUTING.md` updated in lockstep. No owl source
  changes required — the 5.7.12 → 5.9.36 window shipped no breaking
  changes to the stdlib surface owl imports (`syscalls`, `alloc`,
  `fmt`, `io`, `fs`, `str`, `string`, `vec`, `args`, `hashmap`,
  `process`, `tagged`, `assert`).

  Notable upstream items inherited (no owl-side action needed): cyrius
  v5.9.4 switched `lib/args.cyr` to a lazy 2 MB heap-allocated argv
  buffer (was a 4 KB stack buffer); v5.9.33–v5.9.36 fixed parser /
  preprocessor / `#derive(Serialize)` codegen edge cases that owl
  doesn't currently exercise.

- **vyakarana pin bumped to 1.1.0** (was 1.0.2). Public API stable
  across the bump — token kinds, `tokenize_source(src, lang)`,
  tokenbuf accessors, and the 11-grammar bundled set all unchanged.
  Grammar polish lands automatically:
  - **C** — `unicode_ident` plus `/* … */` block-comment pair rule;
    UTF-8 bytes ≥ 0x80 in comments now coalesce instead of producing
    per-byte error tokens.
  - **Markdown** — `unicode_ident` enabled; em-dashes, smart quotes,
    and accented prose tokenize cleanly.
  - **Rust** — `ident_start` extended to include `$` so macro
    metavariables (`$expr`, `$tok`) no longer fragment.
  - **TOML** — triple-quoted (`"""…"""`, `'''…'''`) string forms
    recognized.

  Internally vyakarana's `Grammar` record grew by 8 bytes (one new
  `unicode_ident_on` field) but owl never introspects it, so no
  source change.

- **Streaming tokenizer status**: not yet shipped in vyakarana 1.1.0.
  owl's `HIGHLIGHT_MAX` cap stays parked behind that upstream
  delivery — listed in `state.md`'s Next section.

### Verified

- `cyrius deps` + `cyrius build src/main.cyr build/owl` clean
- `CYRIUS_DCE=1 cyrius build` clean
- `cyrius test` — 7/7 unit gates green
- `sh scripts/smoke.sh` — all M0–M8 behavioral gates green; banner
  reads `owl 1.1.10`
- `cyrius lint src/*.cyr` — 0 warnings
- `owl --version --verbose` reports `vyakarana 1.1.0` / `cyrius 5.9.36`

### Notes

- DCE binary: 224,896 bytes (~220 KB; +1,112 bytes vs 1.1.9's 223,992
  with the 5.9.32-only bump, +11,112 bytes vs the original 1.1.9 pin).
  Delta breakdown: ~+900 B from vyakarana 1.1.0's added grammar rules
  in `dist/vyakarana.cyr`, the rest from incremental cyrius stdlib
  growth across 5.9.33–5.9.36. DCE and non-DCE builds remain the
  same size but are not byte-identical (the 5.9.x DCE NOPs out
  dead-code spans, where the 5.7.x DCE was a no-op for owl's call
  graph).
- No changes under `src/` beyond the version-banner triple
  (`OWL_VERSION` constant, `print_version` body string, banner
  comment).

## [1.1.9] — 2026-04-27

Wrap-arrow polish.

### Changed

- **Wrap-continuation gutter now uses `↪` (U+21AA) instead of `│`.**
  In 1.1.8 the continuation glyph matched the line divider, which
  made tightly-stacked wrapped rows visually ambiguous against new
  file lines. The 1.1.9 glyph (bat's convention) keeps `│` for "this
  is the start of a new file line" and `↪` for "this is the
  continuation of the previous line", so a wrapped paragraph reads
  as one logical line at a glance (`src/main.cyr`,
  `_emit_wrap_break`).

  Smoke gate updated: continuation assertion now looks for `↪ a`
  under the wrap test instead of `│ a`.

### Notes

- DCE binary: 213,784 bytes (~209 KB; +8 bytes vs 1.1.8 — the
  arrow's UTF-8 bytes match `│` width, so the diff is just the
  string-pool slot).

## [1.1.8] — 2026-04-27

Frame containment. The 1.1.7 bat-style header rendered correctly but
long content overflowed past the right edge of the rule, breaking the
visual frame.

### Changed

- **`--wrap=auto` (default) now wraps content when the decorated
  frame is active.** Wrapped lines stay inside the bottom rule, and
  wrap-injected line breaks emit a continuation gutter (blank lineno
  + `│ ` in `lineno_color`) so wrapped text aligns under the divider.
  Highlighting survives wrap: `_emit_wrap_break` saves the active
  token color before drawing the gutter and restores it after, so a
  multi-row wrapped span keeps its syntax color throughout. Plain
  mode (`-p`) and piped output without `-n` still bypass wrap
  entirely (cat parity preserved). `--wrap=never` is the explicit
  overflow escape hatch (was effectively the pre-1.1.8 default).
  `--wrap=character` is unchanged — always-on regardless of
  decoration, still useful for scripted fixed-width capture
  (`src/main.cyr`, `_emit` / new `_emit_wrap_break` /
  `g_render_active_color`, `resolve_mode` wrap resolution,
  `render_chunk` path-1 fast-path gate, `render_highlighted_buf`
  color-state plumbing).

  Smoke gates added: `--wrap=auto` wraps a 200-char line under `-n`
  and emits the continuation gutter; `--wrap=never` leaves the same
  line on a single physical row even when decorated;
  `-p --wrap=auto` is byte-identical to `cat`.

### Notes

- DCE binary: 213,776 bytes (~209 KB; was ~208 KB at 1.1.7 — +744
  bytes for `_emit_wrap_break`, the wrap-resolution refactor, and
  `g_render_active_color` plumbing).
- `src/main.cyr`: ~1,875 → ~1,920 lines.

## [1.1.7] — 2026-04-27

Header aesthetic refresh + toolchain bump.

### Changed

- **Toolchain pin bumped to cyrius 5.7.12.** `cyrius.cyml`,
  `--verbose` banner, `CONTRIBUTING.md`, and `README.md` install
  step all updated. No source changes required for the bump.

- **File header is now a bat-style three-rule frame.** The single
  `─── File: <path> ─` ribbon is replaced with a top rule
  (`────┬────…`), an aligned `│ File: <path> (<lang>)` line, a
  middle rule (`────┼────…`), the file body, and a bottom rule
  (`────┴────…`). Rules span the actual terminal width via
  `TIOCGWINSZ` on stdout (80-col fallback when winsize is
  unavailable) and the junction column tracks the gutter divider
  (col 7 without VCS markers, col 9 with). Rules render in the
  active theme's `lineno_color`; the "File: …" label keeps
  `header_color`. New `emit_footer()` pairs with `emit_header()`
  via a `g_header_open` flag so every render path (plain stream,
  highlighted, hex, binary auto-fallback) emits a matching bottom
  rule. Plain mode (`-p`) and piped output stay byte-identical to
  `cat` — the frame is decorated-mode only (`src/main.cyr`,
  `emit_header` / new `emit_footer` / `_emit_rule` /
  `_gutter_divider_col`).

  Smoke gate updated: `── File:` substring matches now look for
  `│ File:` (the path is on a separate line under the new layout).

### Notes

- DCE binary: 213,032 bytes (~208 KB; was ~207 KB at 1.1.6 —
  +1,160 bytes for the rule helpers, footer pair, and two new
  globals).
- `src/main.cyr`: 1,795 → ~1,870 lines.

## [1.1.6] — 2026-04-26

Documentation polish + toolchain bump. Single-issue patch.

### Changed

- **`--line-range` help now calls out the head/tail idiom.** Field
  notes from cyrius-bb dogfooding flagged that users coming from
  `head(1)` muscle memory don't immediately connect the open-ended
  `:N` form with "first N lines". The help line for `--line-range`
  now carries an inline hint: `head -n N idiom: --line-range=:N`.
  No behavior change — the flag itself is unchanged
  (`src/main.cyr`, `print_help`).

- **Toolchain pin bumped to cyrius 5.7.7.** `cyrius.cyml`,
  `--verbose` banner, `CONTRIBUTING.md`, and `README.md` install
  step all updated. No source changes required for the bump.

## [1.1.5] — 2026-04-26

Pager-spawn correctness fix. Single-issue patch.

### Fixed

- **Pager spawn now forwards the parent environment.** The child
  process previously received only `PATH=/usr/local/bin:/usr/bin:/bin`,
  so `less` could not init terminfo (no `TERM`), printed
  `'unknown': I need something more specific.` to stderr and exited.
  Owl was then mid-write into the dead pipe and got `SIGPIPE` →
  `exit 141`, surfacing as a broken `owl <file>` on a TTY in any
  shell where `TERM` was the only thing the child needed. `pager.cyr`
  now reads `/proc/self/environ` in the child and rebuilds `envp`
  from it (TERM, HOME, LANG, LESS, COLORTERM, … all flow through).
  Falls back to the previous PATH-only behavior if
  `/proc/self/environ` is unreadable, so containers without `/proc`
  do not regress. Pager values still flow through `/bin/sh -c`
  exactly as before — no new shell-injection surface.

  Smoke gate added: spawned pager must capture the parent's `TERM`.

### Notes

- DCE binary: 211,800 bytes (~207 KB; was ~193 KB at 1.1.4 — +14 KB
  from the env-forward loop and 16 KiB stack envbuf).
- `src/pager.cyr`: 114 → 147 lines.

## [1.1.4] — 2026-04-25

Smarter detection + diff mode. Two contained features.

### Added

- **Content-based language detection.** Post-shebang fallback in
  `render_path` for files with no extension and no shebang. Conservative
  high-confidence patterns only:

  | Opening bytes        | Language   |
  |----------------------|------------|
  | `{` or `[` (non-alpha next) | `json`     |
  | `[<alpha>...]`       | `toml`     |
  | `---` at file start  | `yaml`     |
  | `# ` or `## `        | `markdown` |

  Programming languages (rust, python, c, etc.) are intentionally
  excluded — false-positive risk on plain text is too high for the
  payoff. The detection chain is now: extension → shebang → content
  → "plain".

- **`--diff` mode.** Filter rendered output to lines with VCS markers
  (ADD/MOD only; DEL has no surviving line in the file). Composes
  cleanly with `--line-range` and `-n`. Forces VCS computation even
  when stdout is piped (`vcs_enabled()` honors the flag), so
  `owl --diff file > changed-lines.txt` works the same in a pipeline
  as in a TTY. Files outside any git repo or with no changes emit an
  empty diff (silent, no stderr). The gutter `+`/`~`/`-` markers from
  the existing VCS layer make the changes visually obvious when `-n`
  is also set.

## [1.1.3] — 2026-04-25

Content fallbacks drop. Three contained features; no architectural
changes.

### Added

- **`--hex` / `-x` and binary auto-fallback.** `owl --hex <file>`
  emits an `xxd`-style dump (`OFFSET  16 hex bytes  |ASCII|`) on
  any file, text or binary. Binary files (NUL-byte detection in
  the first chunk) now hex-dump automatically instead of emitting
  the pre-1.1.3 `binary file (use -p to dump)` skip-notice — exit
  code is 0 with content on stdout. Plain mode (`-p`) still
  byte-streams binary verbatim (cat-parity is sacred).
- **User-installable grammars.** Drop a `.cyml` grammar file at
  `$XDG_CONFIG_HOME/owl/grammars/<name>.cyml` (or
  `~/.config/owl/grammars/<name>.cyml`) to override the bundled
  grammar of the same name. Override-only scope for v1: extending
  the language list (e.g. adding `elixir`) requires a vyakarana PR
  and an entry in `lang.cyr`. User overlay is loaded BEFORE
  bundled, so vyakarana's first-match registry returns the user
  version. Up to the 11 bundled grammar names are eligible for
  override.
- **User-installable themes.** `--theme=<name>` lazy-loads
  `$XDG_CONFIG_HOME/owl/themes/<name>.cyml` (or
  `~/.config/owl/themes/<name>.cyml`) when `<name>` doesn't match
  a bundled theme. Format is flat CYML:

  ```cyml
  # ~/.config/owl/themes/neon.cyml
  header_color = 201
  lineno_color = 240
  token.keyword = 207     # 256-color ANSI index; -1 = terminal default
  token.string  = 154
  token.number  = 220
  token.comment = 247
  vcs.add = 154
  vcs.mod = 220
  vcs.del = 196
  ```

  Single-slot scope for v1: only one user theme can be loaded per
  invocation (the one named via `--theme=`). Bundled themes still
  take priority on name collision. User themes do not appear in
  `--list-themes` (no startup dir-scan).

### Changed

- **Mixed-file partial-failure on binary input is gone.** Pre-1.1.3,
  `owl text.txt binary.bin text2.txt` exited 1 (partial) with the
  binary file skipped. Now all three render — binary inline as hex
  — and the run exits 0. The corresponding smoke gate
  (`mixed-with-binary`) was updated to assert the new shape.

## [1.1.2] — 2026-04-25

### Fixed

- **Bundled grammars now resolve via `/proc/self/exe` instead of
  cwd.** Prior to 1.1.2 the binary loaded grammars from the literal
  relative path `grammars/<name>.cyml`, so `--color=always` produced
  zero ANSI bytes when owl was invoked from any cwd that didn't
  happen to contain a `grammars/` subdirectory (cyrius repo, `$HOME`,
  `/tmp`, end-user project trees). The cyrius v5.6.45 ticket — which
  routes Claude Code's `Read(**/*.cyr)` through `Bash(owl …)` from
  the cyrius repo cwd — was the public-facing symptom.

  owl now resolves the grammars directory at first highlight need:
  `<exe-dir>/grammars/` first (installed-adjacent layout), then
  `<exe-dir>/../grammars/` (covers the dev workflow where `build/owl`
  sits next to `./grammars/`), with cwd-relative as a final fallback
  for pre-1.1.2 muscle memory. Probe is `cyrius.cyml`; on success,
  every bundled grammar pre-loads via absolute paths and vyakarana's
  lazy relative-path bootstrap is bypassed.

  The 1.1.0 stdin highlight fix was structurally correct but did not
  close the cyrius v5.6.45 ticket on its own — see the
  2026-04-25 amendment in
  [`docs/adr/0007-stdin-syntax-highlighting.md`](docs/adr/0007-stdin-syntax-highlighting.md).

## [1.1.1] — 2026-04-25

Ergonomics drop. Five small, contained CLI improvements; no
architectural changes.

### Added

- **`--version --verbose` / `-v`** — adds `vyakarana <tag>`,
  `cyrius <pin>`, and `target linux-x86_64` lines under the version
  string. Useful for bug reports; would have helped diagnose the
  cyrius v5.6.45 ticket. Order-independent (`--verbose --version`
  produces the same output).
- **`--strip-ansi=auto|always|never`** — `less -R`-style alias of
  `-r` / default. `never` matches `-r` (passthrough). `always`
  forces strip even with `-r` set. `auto` is the existing default
  (strip in decorated/colored output, passthrough otherwise). Plain
  mode (`-p`) remains byte-identical to `cat` regardless — `always`
  does not violate cat-parity.
- **`--line-range=A:B`** — print only lines A..B (1-indexed,
  inclusive). Either side may be open: `A:` prints from A to EOF,
  `:B` prints lines 1..B, `A` (no colon) prints just line A.
  Applies in plain (opt-in transform), decorated, and highlight
  paths. Render short-circuits after the end line — no extra reads.
- **Per-language extension override** — `ext.<extension> = <language>`
  in `~/.config/owl/config.cyml` remaps a file extension to a
  bundled language (e.g. `ext.conf = shell` colorizes `.conf` files
  as shell). Up to 16 entries. Consulted before the built-in
  extension table; bad language name reports `bad value` to stderr
  and continues.
- **`--wrap=character`** — hard-wrap output at terminal width
  (TIOCGWINSZ on stdout; default 80 cols when piped). Counts UTF-8
  codepoints (continuation bytes don't increment the column), so
  multi-byte chars stay intact across wraps. Plain mode (`-p`)
  preserves cat-parity — `--wrap=character` is a no-op there.

## [1.1.0] — 2026-04-25

### Changed

- **Toolchain pin** — bumped `cyrius.cyml [package].cyrius` from
  `5.6.0` to `5.6.44`. Pulls in the v5.6.34 `alloc(>1MB)`-near-brk
  SIGSEGV fix (`lib/alloc.cyr` rounds the new heap end up to a 1MB
  boundary covering `_heap_ptr` instead of stepping by exactly
  `0x100000`). Relevant for the new stdin-slurp path, which can
  alloc `HIGHLIGHT_MAX + 1` (~128 KB) into a bump arena that already
  holds a tokenbuf and ANSI-inflated output buffer.
- **Vendored deps no longer tracked.** `lib/` is now fully gitignored
  (yukti style); `cyrius deps` regenerates it from `cyrius.cyml`
  `[deps]` on demand. Removes 70 tracked stdlib files (only 14 of
  which were actually used — the rest were vestigial scaffolding
  bloat) and ensures the vendored copy always matches the manifest
  pin. Run `cyrius deps` after a fresh checkout.

### Fixed

- **stdin syntax highlighting** — `owl --color=always --language=<lang>`
  now applies token-level color when reading from stdin (`owl -` and
  bare-`owl` with piped input), matching the file-path behavior. Prior
  to 1.1.0 the stdin path went straight to `render_chunk` and ignored
  `--language` for highlighting purposes, so consumers piping owl
  (Claude Code's `Read` routing, scripted log capture, `script(1)`
  sessions) saw plain text even with explicit color + language flags.
  Slurp-then-tokenize mirrors the file-path branch: stdin is buffered
  up to `HIGHLIGHT_MAX` (128 KB), tokenized once, then byte-emitted
  with per-token color. Inputs that exceed the cap fall through to
  streaming `render_chunk` with the same stderr fallback notice
  `render_path` emits. Stdin without `--language` stays plain — there
  is no extension or path to detect from.

## [1.0.0] — 2026-04-23

First stable release. M0 through M8 shipped; full owl attack surface
audited and hardened. `-p` mode is a byte-identical drop-in for
`cat`; decorated mode adds token-highlighting via
[vyakarana](https://github.com/MacCracken/vyakarana), line-number
gutter with VCS change markers, auto-paging, and non-printable glyph
rendering.

### Security

All four OPEN findings from
[docs/audit/2026-04-23-audit.md](docs/audit/2026-04-23-audit.md)
closed in this release:

- **FINDING-001 (HIGH)** — file-origin terminal escapes are now
  stripped in decorated/colored output via a 5-state byte-level
  classifier (`g_esc_state` / `_emit_file_byte`). Closes the
  OSC-52 clipboard, title-report RCE, DA/DSR-reply, and iTerm2
  OSC-1337 attack classes. New `-r` / `--raw-control-chars` flag
  restores cat-like passthrough for users viewing trusted ANSI
  output. Precedent: CVE-2019-9535 (iTerm2), CVE-2024-32487 (less
  OSC 8), CVE-2003-0063 (xterm DECRQSS — the canonical ancestor).
- **FINDING-002 (MEDIUM)** — new `eprint_sanitized` helper
  replaces C0 control bytes and DEL with `?` on every stderr path
  that echoes user-supplied strings (`report_error`, the
  large-file fallback notice, `_cfg_err`). UTF-8 passes through.
- **FINDING-003 (MEDIUM)** — VCS markers now fork+`execve` `git
  diff` with explicit argv instead of `/bin/sh -c`. Kernel-enforced
  argv boundaries eliminate the shell-injection class entirely.
  Precedent: CVE-2022-46663 (less `LESSOPEN` metachar injection).
- **FINDING-004 (LOW)** — `waitpid` status buffers sized at 8
  bytes (were declared `var buf[1]` — 3-byte overrun of adjacent
  bump arena).
- **FINDING-005 (LOW)** — subsumed by 003. Paths containing `'`,
  `$`, spaces, or any other shell-meaningful character now render
  with VCS markers correctly.

### Added (M8)

- **M8a** — binary file detection (NUL-byte scan of first chunk;
  skip with `owl: <path>: binary file (use -p to dump)`; bypassed
  by `-p`, `-A`, `--language`); large-file highlight fallback
  notice emitted to stderr when `HIGHLIGHT_MAX` (128 KB) is
  exceeded; weird-input robustness (empty, 1-byte, no trailing
  newline, UTF-8 BOM).
- **M8b** — error-surface consistency sweep; startup bench
  verifies `--version` at 1–2 ms, tiny-file highlight at 2 ms
  (25× under the 50 ms no-op target from the spec).
- **M8c** — security hardening (see Security section).

### Added (M7)

- `src/config.cyr` — minimal `key = value` parser (no new stdlib
  dep). Keys: `theme`, `paging`, `style`, `tabs`, `wrap`.
- Config location (first hit wins): `$OWL_CONFIG` →
  `$XDG_CONFIG_HOME/owl/config.cyml` →
  `$HOME/.config/owl/config.cyml`.
- Precedence: defaults → config → env → CLI.
- Per-line parse errors emit
  `owl: <path>:<line>: <reason>` and keep loading.

### Added (M6)

- `src/vcs.cyr` — VCS change markers for the line-number gutter.
- `+` / `~` / `−` markers for added / modified / deleted lines
  with theme-aware color (`theme_change_color`).
- `--style=auto | changes | no-changes` flag; default auto (on
  when decorated and in a repo).
- Git-specific code confined to this module — swap to SIT when
  that ships is a single-file rewrite.

### Added (M5)

- `-A` / `--show-all` renders tabs as `→`, EOL as `$`, CR as `␍`,
  other controls as `^X` / `^?`.
- `--tabs=<n>` controls tab expansion width (default 4, 0 =
  literal `\t`).
- `--wrap=<auto | never | character>` parsed for spec parity
  (character wrap needs `TIOCGWINSZ`, deferred to post-v1).

### Added (M4)

- `src/pager.cyr` — auto-paging via `OWL_PAGER` →
  `PAGER` → `less -RFX`.
- `--paging=<auto | always | never>` flag.

### Added (M3)

- **M3a** — language detection from extension and shebang;
  dark + light bundled themes; `--language`, `--list-languages`,
  `--theme`, `--list-themes`, `NO_COLOR`, `--color=<when>`.
- **M3b** — token-level syntax highlighting via
  `[deps.vyakarana]` (1.0.2, git-tag pinned, vendored to
  `lib/vyakarana.cyr` by `cyrius deps`). Eleven bundled grammars
  ship as CYML: shell, python, javascript, typescript, rust, c,
  cyrius, toml, json, yaml, markdown. `HIGHLIGHT_MAX = 128 KB`
  ceiling; larger files fall back to plain streaming.
- Fixed `ansi_reset` to emit bytes explicitly — Cyrius string
  literals don't parse `\x??` hex escapes.

### Added (M2)

- Line-number gutter with theme-aware color.
- `-n` / `-N` to force numbers on/off.
- File header emitted in decorated mode; detected language
  surfaced next to the filename.
- TTY detection via `ioctl(TCGETS)` (not `fstat+S_IFCHR` — the
  latter matched `/dev/null` and mis-triggered the pager).

### Added (M1)

- Read one or more files, mix with stdin (`-` or implicit when
  no files given).
- Clean SIGPIPE handling (`owl big.log | head` exits 0 without
  "broken pipe" stderr leak).
- Exit codes per design spec §9: 0 success, 1 partial, 2 usage,
  4 all-fail.
- Error format `owl: <path>: <reason>` — matches classic Unix
  utilities.

### Added (M0)

- Initial project scaffold: `src/main.cyr`, `tests/owl.tcyr`,
  `scripts/smoke.sh`, `cyrius.cyml`, `README.md`, `LICENSE`
  (GPL-3.0-only).
- `owl --version` / `owl --help`; bare `owl` with TTY stdin
  prints help.

### Infrastructure

- `scripts/smoke.sh` gates M0 → M8 behavior end-to-end, including
  security hardening (ESC-in-path, OSC-52 strip, argv-git).
- `tests/owl.tcyr` — 7 unit assertions.
- `docs/audit/2026-04-23-audit.md` — full scaffold-hardening
  audit with class CVE references.
- `CLAUDE.md` — rewritten against agnosticos `example_claude.md`
  template.
- Startup: 1–2 ms cold run; 153 KB binary (DCE parity).

## [0.1.0]

Initial project scaffold — see `[1.0.0]` section above for the
development arc.
