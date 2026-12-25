# owl 🦉

> **O**bservant **W**atcher of **L**ines — a file viewer for AGNOS / Cyrius

`owl` reads files and prints them to your terminal — with syntax highlighting, line numbers, and git-aware decorations when you want them, and completely out of the way when you don't. Think `cat`, but it sees more.

---

## Why owl?

`cat` is fast and universal, but it hasn't changed much since the 1970s. `owl` keeps the parts of `cat` that work (pipe-friendly, predictable, no nonsense) and adds the things you actually want when reading files at a terminal: colors, line numbers, and a pager that kicks in when it should.

Pipe `owl` into another command and it quietly steps aside — no decorations, no surprises, just bytes.

---

## Install

```sh
# AGNOS / Cyrius native package manager
pkg install owl

# From source — the Cyrius toolchain pinned in cyrius.cyml, on $PATH
git clone https://github.com/MacCracken/owl
cd owl
cyrius deps                            # populate lib/ from cyrius.cyml
cyrius build src/main.cyr build/owl    # → build/owl
```

`lib/` is gitignored and regenerated on demand from
[cyrius.cyml](cyrius.cyml) — `cyrius deps` is mandatory after a fresh
checkout.

The binary is self-contained: the 49 bundled grammars are compiled into it
(since 1.6.0), so `build/owl` can be copied anywhere on its own. Your own
grammars go in `~/.config/owl/grammars/` (or `$XDG_CONFIG_HOME/owl/grammars/`).

---

## Quick start

```sh
owl file.txt              # show a file, decorated
owl a.py b.py c.py        # show several files in order
owl -p file.txt           # plain output, no decorations (like cat)
echo "hello" | owl        # read from stdin
owl huge.log | head       # pipe-safe; no broken-pipe errors
owl -f app.log            # follow a growing file, highlighted (like tail -f)
```

If you've used `cat`, you already know how to use `owl`. The defaults just do more.

---

## What you get by default

When you run `owl file.py` in a terminal:

- **Syntax highlighting** for the language, auto-detected from the filename, shebang or content
- **Line numbers** in a narrow gutter on the left
- **A file header** so you know what you're looking at
- **Git markers** in the gutter if the file is tracked and has changes
- **Automatic paging** if the output is longer than your terminal

When you pipe `owl` somewhere else, all of that turns off automatically. You get raw bytes, same as `cat`.

---

## Common recipes

```sh
# View a config file with line numbers but no colors
owl --color never nginx.conf

# Force a language when the extension lies
owl --language yaml config.txt

# Show whitespace and non-printables
owl -A script.sh

# Read three files and pipe into a pager yourself
owl -p a.log b.log c.log | less

# Use a different theme for the session
owl --theme light README.md

# List everything owl knows how to highlight
owl --list-languages

# See available themes
owl --list-themes
```

---

## Flags cheat sheet

| Flag | What it does |
|------|--------------|
| `-n` / `-N` | Show / hide line numbers |
| `-p` | Plain mode — behaves like `cat` |
| `-A` | Show tabs, newlines, and other non-printables |
| `--color <auto\|always\|never>` | Control color output |
| `--paging <auto\|always\|never>` | Control paging |
| `--theme <name>` | Pick a syntax highlighting theme |
| `--language <lang>` | Force a language for highlighting |
| `--tabs <n>` | Render tabs as N spaces (default 4, 0 keeps literal tabs) |
| `--wrap <auto\|never\|character>` | Line wrapping behavior |
| `--style <auto\|changes\|no-changes>` | Git gutter markers |
| `--diff` | Show only the lines that changed since HEAD |
| `-h`, `-V` | Help and version |

Run `owl --help` for the full list.

---

## Configuration

`owl` reads `$OWL_CONFIG`, else `$XDG_CONFIG_HOME/owl/config.cyml`, else `~/.config/owl/config.cyml`: one `key = value` a line, no sections.

Example config:

```
theme = dark
paging = auto
tabs = 2
wrap = auto
# git gutter markers: auto, changes, no-changes
style = auto
# show *.conf files as shell
ext.conf = shell
```

A comment takes a line of its own.

Precedence, lowest to highest: built-in defaults → config file → environment variables → command-line flags. Whatever you put on the command line always wins.

### Environment variables

- `OWL_PAGER` — pager to use (overrides system default)
- `OWL_CONFIG` — path to config file
- `NO_COLOR` — set to anything to disable color everywhere
- `PAGER` — fallback if `OWL_PAGER` is unset
- `LESS` — flags for `less`. Set it, even to nothing, and owl leaves them to you

### Scrolling

Long files open in `less`, and the mouse wheel scrolls them, three lines a notch. Short files just print.

While `less` is showing a long file, select text with Shift-drag (most terminals) rather than a plain drag, because the terminal is reporting the mouse to `less`. To turn the wheel off and get plain drag back, set `LESS` yourself:

```bash
LESS= owl file.txt
```

The wheel needs a `less` that supports it. On one that doesn't, paging works as before and the arrow keys still scroll.

---

## How owl decides what to do

`owl` tries hard to do the right thing without being asked. The rule is simple: **if your terminal is going to read the output, decorate it. If anything else is going to read the output, don't.**

That means:
- `owl file.txt` at a prompt → colors, numbers, pager
- `owl file.txt | grep foo` → plain bytes, no colors
- `owl file.txt > out.txt` → plain bytes, no colors
- `owl file.txt | less -R` → colors preserved, no owl-side paging

You can override any of this with `--color always`, `--paging never`, etc.

---

## Scripting with owl

Short version: don't, use `cat`. But if you want to, use `-p`:

```sh
owl -p config.toml   # guaranteed byte-identical to cat
```

In plain mode, `owl` matches `cat`'s behavior closely enough that you can substitute it in scripts. Exit codes follow Unix conventions (see below).

---

## Claude Code integration

owl serves as Claude Code's colored-`cat` substitute when an agent reads source files in a conversation. The user adds a permission rule to `~/.claude/settings.json` that denies the `Read` tool on a file glob and explicitly allows owl via `Bash`:

```json
"permissions": {
  "deny":  ["Read(**/*.cyr)"],
  "allow": ["Bash(owl *)"]
}
```

The agent is then forced to invoke `owl --color=always --paging=never <path>` instead of the built-in Read tool. owl emits ANSI escape sequences into the conversation transcript, where the user's terminal renders them as colored output — visible regardless of whether the model itself "sees" the colors (it doesn't; it sees the raw escape bytes). The user gets a syntax-highlighted view of the source with no extra effort.

Requires owl **1.1.2+**: earlier versions resolved bundled grammars via a cwd-relative path and silently fell back to plain output when invoked from outside owl's own source repo (which is the common case when an agent is working in another project). 1.1.2 fixed this by resolving grammars relative to `/proc/self/exe`; since 1.6.0 they are compiled into the binary, so no path is involved at all. The cyrius project's [`CLAUDE.md`](https://github.com/MacCracken/cyrius/blob/main/CLAUDE.md) documents the agent-side conventions in more detail.

Extending the pattern to other source types is just a matter of adding the glob: `Read(**/*.cyr)` for cyrius, `Read(**/*.go)` for Go, etc. Each added glob assumes owl can highlight that language — see `owl --list-languages`.

---

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Everything worked |
| 1 | Some files failed but some succeeded |
| 2 | You used the command wrong (bad flag) |
| 3 | I/O error on output |
| 4 | All files failed to open |

Broken pipes (`owl big.log \| head`) exit cleanly without noise.

---

## Troubleshooting

**"Colors look wrong / ugly"**
Try a different theme: `owl --list-themes`, then `--theme <name>`, or set `theme` in your config.

**"No colors at all"**
Check `$NO_COLOR` — if it's set, colors are disabled globally. Also confirm your terminal supports 256 colors or truecolor.

**"owl is slow on huge files"**
Very large files may trigger a size-based fallback that disables highlighting. Use `-p` for raw speed, or pipe to a pager manually.

**"It shows my binary file as hex"**
By design: a file with a NUL byte near its start is shown as a hex dump, the same as `-x`. Use `-p` for the raw bytes.

**"`--diff` shows nothing"**
Usually nothing has changed. If `owl` could not compare the file, one line on stderr says why, such as `owl: file too large to diff - no diff`. Three cases print neither: a file that was emptied, which has no line left to show; standard input, which has no version in HEAD; and `style = no-changes`, which turns the markers off that `--diff` goes by.

**"`--diff` shows the whole file"**
`--diff` has no effect with `-x`, with `--format=ndjson`, with `-p` unless `--line-range` is given too, or on a binary file that is shown as hex. In any other case `owl` takes every line for new or changed. If they are not, two causes are known. Git gave the file CRLF line endings because of `core.autocrlf`, which `owl` does not read (it reads `.gitattributes`). Or `owl` cannot tell which commit HEAD is: it does not read git's reftable format, and a damaged or unreadable branch ref has the same effect.

**"Line numbers are showing up when I pipe to another command"**
Shouldn't happen. If it does, it's a bug — please report. As a workaround, `-p` or `--color never --no-number`.

---

## Reporting bugs

File issues at <https://github.com/MacCracken/owl/issues>. Helpful things to include:
- `owl --version`
- Your OS and terminal emulator
- A minimal file that triggers the issue, if possible
- The exact command and the output you got vs. what you expected

---

## Name

**owl** traces to the same Proto-Indo-European root (*\*ulū-*, "to howl/hoot") as Sanskrit **ulūka** (उलूक). In AGNOS's naming lineage — the Sanskrit wing that yields *vyakarana*, *vidya*, and *yukti* — **Uluka** is the progenitor. In the Rigveda, Ulūka is a messenger; in later tradition, the vāhana of Lakshmi: a bird that sees clearly in the dark, which is what this tool tries to do for source at a terminal.

---

## License

GPL-3.0-only. See [LICENSE](LICENSE).

---

*owl — see your files clearly.* 🦉
