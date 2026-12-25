# owl — Grammar coverage

A reader-friendly index of what won't highlight perfectly in
each bundled grammar. **Source of truth lives in the grammar
file headers themselves** (`grammars/*.cyml`) — this doc
aggregates those notes so you don't have to read 49 files to
find out whether your Python f-strings or Vue directives will
render the way you'd expect.

owl bundles **49 grammars** as of 1.6.2 (vyakarana
2.10.2). Each one was designed against a real or stand-in
corpus that round-trips with zero `TK_ERROR` tokens; the gaps
below are places where the tokenization is *correct* but
cosmetically less rich than a hand-tuned grammar would
produce.

---

## Reading this doc

| Column                | Meaning                                                                                                                                                                |
|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Language**          | Grammar name as listed by `owl --list-languages`.                                                                                                                      |
| **Gap**               | One-line description. The grammar file header has the full rationale.                                                                                                  |
| **Severity**          | `cosmetic` — coverage holds, themes look slightly off; `semantic` — wrong content classification or token boundary affects parse.                                       |
| **In sample corpus?** | `yes` — the gap is exercised by the test/stand-in corpus the grammar was designed against; `no` — documented in advance, no real input has tripped it yet.            |
| **ADR**               | Pointer to the upstream vyakarana ADR (`docs/adr/NNNN-…`) when the gap is governed by an explicit design decision; `—` when it's a future-ADR candidate or just a note. |

Coverage holds in every row regardless of severity: owl
renders the file end to end, every byte of it. The gap is about
*which* token kind a span lands in, not about whether
tokenization succeeds. The most an odd quote leaves is a
one-byte `TK_ERROR` (nix's `'''`).

---

## Universal patterns

A few gap shapes recur across many grammars. Reading them
once here means the per-grammar table doesn't have to repeat
the rationale:

- **String interpolation isn't re-tokenized.** Inside a
  `"…${expr}…"` / `"…#{expr}…"` / `"…$var…"` / `"…\(expr)…"`
  string, the embedded expression stays inside the string-pair
  span as part of the surrounding `TK_STRING`. Per
  [vyakarana ADR 0003](https://github.com/MacCracken/vyakarana/blob/main/docs/adr/0003-string-expansion-not-retokenized.md);
  affects shell, JS, TS, Python f-strings, Ruby, PHP, Elixir,
  Crystal, Julia, Swift, PowerShell, C#, Kotlin, Lean, Nix,
  Terraform, SCSS. It has one visible cost: an expression that
  holds the string's own quote (`"${f("x")}"`) ends the string
  at that quote.
- **Variable-length delimiters (heredocs, long brackets, raw
  strings).** Since vyakarana 2.9.5 a rule can compute its
  closer from the opener
  ([vyakarana ADR 0030](https://github.com/MacCracken/vyakarana/blob/main/docs/adr/0030-heredoc-computed-closers.md)),
  so Rust `r#"…"#`, Swift `#"…"#`, Lua `[==[…]==]`, C++
  `R"d(…)d"`, Lean `r#"…"#` and Ruby / PHP heredocs are one
  string token each; shell heredocs have been one string since
  2.6.0
  ([vyakarana ADR 0023](https://github.com/MacCracken/vyakarana/blob/main/docs/adr/0023-heredoc-rule.md)),
  and a Terraform heredoc's body since 2.10.2. Still read as
  code: Crystal and Dockerfile heredocs, OCaml
  `{tag|…|tag}`, PostgreSQL `$tag$ … $tag$`.
- **Nestable block comments close at the first closer.** The
  pair-rule scanner is greedy, so `/* a /* b */ c */` ends at
  the first `*/` and ` c */` tokenizes as code. Affects every
  grammar whose spec nests comments: Haskell `{- -}`, OCaml
  `(* *)`, Rust, Swift and Kotlin `/* */`, Julia `#= =#`,
  Lean `/- -/`. Unnested comments are unaffected.
- **Regex literals aren't distinguished.** `/pat/flags` is
  context-sensitive vs. division; tokenizes as op + body +
  op. A quote inside one opens a string over the code after it.
  Affects JS, TS, Ruby, Crystal, Swift's bare `/…/`.
- **A quote in prose.** Since vyakarana 2.10.2, html, xml, vue,
  svelte, yaml, ini, markdown and mdx open a string or a code
  span only where one can start, so `it's` is plain text. The
  grammars that read prose or another language's text as code
  still open a string at such an apostrophe: PHP outside
  `<?php … ?>`, Dockerfile, makefile, `pragma` lines in
  OpenQASM. The rows below name each.
- **Compose-rule start markers must be literal.**
  `<script>` and `<style>` route through compose rules to
  JavaScript / CSS, and in HTML so do
  `<script type="text/javascript">`, `<script type="module">`
  and `<style type="text/css">` since vyakarana 2.10.2. A tag
  with any other attribute, like `<script lang="ts">`, falls
  back to plain outer-grammar tokenization
  ([vyakarana ADR 0013 §When to revisit](https://github.com/MacCracken/vyakarana/blob/main/docs/adr/0013-grammar-composition-rule.md)).
  Affects HTML, Vue, Svelte.
- **Predeclared identifiers aren't keywords.** Built-in
  names that are *shadowable* in the language stay as
  `TK_IDENT` rather than `TK_KEYWORD` per
  [vyakarana ADR 0004](https://github.com/MacCracken/vyakarana/blob/main/docs/adr/0004-shell-builtins-as-ident.md):
  `len` / `iota` / `nil` in Go, `@import` in Zig, shell
  builtins, opcodes and registers in the asm and NASM
  grammars, etc. Themes can apply secondary palettes by
  token text.
- **Numbers, char literals and string prefixes are one token.**
  Since vyakarana 2.7.0
  ([ADR 0026](https://github.com/MacCracken/vyakarana/blob/main/docs/adr/0026-number-literal-shapes.md))
  floats, exponents, digit separators (`1_000_000`, C++
  `1'000'000`) and TOML / YAML date-times are one `number`
  token, and since 2.9.7 so are type suffixes (`100u32`, `1UL`,
  `42L`, `1.5f`, Python `1j`) and, where a grammar enables it,
  leading-dot `.5`. `char_literal = true`
  ([ADR 0010](https://github.com/MacCracken/vyakarana/blob/main/docs/adr/0010-char-literal-default.md))
  is on in every C-family grammar, so `'x'` is one
  `TK_STRING`. String prefixes join their string
  ([ADR 0027](https://github.com/MacCracken/vyakarana/blob/main/docs/adr/0027-prefixes-lead-bytes-next-byte-rules.md)):
  Python `f"…"` / `rb"…"`, Rust `b"…"` / `r"…"`, C `L"…"` /
  `u8"…"` since 2.7.1, C# `$"…"` / `@"…"` since 2.9.6. The
  number rows left below are grammar-specific, hexadecimal
  floats (`0x1p-3`) the commonest.

---

## Per-grammar gaps

| Language    | Gap                                                                            | Severity | In sample corpus? | ADR      |
|-------------|--------------------------------------------------------------------------------|----------|-------------------|----------|
| asm_aarch64 | Float literals (`1.5`) split as `number(1)` + `ident(.5)`                      | cosmetic | no                | —        |
| asm_aarch64 | `;` instruction-separator tokenizes as punctuation                             | cosmetic | no                | —        |
| asm_aarch64 | C preprocessor lines in a `.S` file (`#define X 1`) read as code               | cosmetic | no                | —        |
| asm_aarch64 | `0b`, a jump back to the local label `0:`, is one number                       | cosmetic | no                | —        |
| asm_x86_64  | Float literals (`1.5`) split as `number(1)` + `ident(.5)`                      | cosmetic | no                | —        |
| asm_x86_64  | C preprocessor lines in a `.S` file (`#define X 1`) are `#` comments           | semantic | no                | —        |
| asm_x86_64  | `0b`, a jump back to the local label `0:`, is one number                       | cosmetic | no                | —        |
| c           | Preprocessor (`#include`, `#define`) tokenizes as `#` op + ident               | cosmetic | yes               | —        |
| c           | Hexadecimal floats split at the `p` (`0x1p-3`)                                 | cosmetic | no                | —        |
| c           | `.h` is read as C: C++-only words are idents, `R"(a"b)"` closes early          | semantic | no                | —        |
| cpp         | User-defined literal suffixes (`42_km`, `"x"sv`) — suffix splits as ident      | cosmetic | no                | —        |
| cpp         | Preprocessor directives — same shape as C                                      | cosmetic | yes               | —        |
| cpp         | Hexadecimal floats split at the `p` (`0x1p-3`)                                 | cosmetic | no                | —        |
| cpp         | Digraphs (`<:`, `%:`) come back as their single bytes                          | cosmetic | no                | —        |
| crystal     | Heredoc bodies (`<<-EOF … EOF`) read as code; a quote in one opens a string    | semantic | no                | —        |
| crystal     | Regex and percent literals (`/"/`, `%(6" pipe)`) — same                        | semantic | no                | —        |
| crystal     | String interpolation `#{expr}` stays inside string span                        | cosmetic | yes               | ADR 0003 |
| crystal     | Macro markers `{% %}` and `{{ }}` not distinguished                            | cosmetic | no                | —        |
| crystal     | `n!=0` without spaces is `n!` + `=` + `0`; `&-` is two operators               | cosmetic | no                | —        |
| csharp      | Raw string `"""a "b" c"""` on one line, or opened by 4+ quotes, splits         | semantic | no                | —        |
| csharp      | Quote inside an interpolation hole (`$"{(c ? "x" : "y")}"`) ends the string    | semantic | no                | ADR 0003 |
| csharp      | `>>>` is `>>` + `>`                                                            | cosmetic | no                | —        |
| css         | `url(...)` body parsed as nested punctuation, not URL-aware                    | cosmetic | yes               | —        |
| cyml        | Setext heading `===` ambiguity with `---` separator (rare edge case)           | semantic | no                | —        |
| cyml        | A single-bracket `[table]` header right after a body reads as body text        | semantic | no                | —        |
| cyml        | A `"""…"""` string that ends in its own quote closes one quote early           | semantic | no                | —        |
| cyrius      | A directive takes its whole line, code after it included (`#inline fn f()`)    | cosmetic | no                | —        |
| cyrius      | A variable named `loop` is a keyword                                           | cosmetic | no                | —        |
| dockerfile  | Heredoc bodies (`RUN <<EOF`) read as code; a quote in one opens a string       | semantic | no                | —        |
| dockerfile  | An apostrophe in plain text (`MAINTAINER Pat O'Neil`) opens a string           | semantic | no                | —        |
| dockerfile  | Outside `RUN`, ` #` in mid-line starts a comment, where Docker reads data      | semantic | no                | —        |
| dockerfile  | Parser directives `# syntax=…` / `# escape=…` are plain `#` line comments      | cosmetic | yes               | —        |
| elixir      | Sigils (`~r/.../`, `~w()`, `~s(it's)`) are op + body; a quote opens a string   | semantic | no                | —        |
| elixir      | String interpolation `#{expr}` stays inside string span                        | cosmetic | yes               | ADR 0003 |
| elixir      | Atoms `:foo` split as `:` punct + `foo` ident                                  | cosmetic | yes               | —        |
| go          | Predeclared identifiers (`len`, `iota`, `nil`, `make`) tokenize as ident       | cosmetic | yes               | ADR 0004 |
| go          | Hexadecimal floats split at the `p` (`0x1p-3`)                                 | cosmetic | no                | —        |
| graphql     | Custom directive bodies — themes can re-pair by token text                     | cosmetic | yes               | —        |
| graphql     | In a block string, `\\"""` closes the string early                             | semantic | no                | —        |
| haskell     | Layout-sensitive parsing (where / let / do off-side rule) — parser-level       | cosmetic | yes               | —        |
| haskell     | Nested block comments `{- a {- b -} c -}` close at the first `-}`              | semantic | no                | —        |
| haskell     | Pragmas `{-# LANGUAGE … #-}` treated as block comments                         | cosmetic | yes               | —        |
| haskell     | A `--` that ends an operator (`\|--`), and `--->`, start a comment             | semantic | no                | —        |
| haskell     | `"""…"""` (MultilineStrings) is three strings; an unpaired `"` in it inverts   | semantic | no                | —        |
| haskell     | Quasi-quotes `[r\|…\|]` and the prose of a `.lhs` file read as code            | semantic | no                | —        |
| haskell     | User-defined operators with rare punctuation may fragment                      | cosmetic | no                | —        |
| html        | DOCTYPE declarations split as `<` + `!` + ident + ident + `>`                  | cosmetic | yes               | —        |
| html        | Conditional comments (`<!--[if IE]>…<![endif]-->`) — not in stand-in           | cosmetic | no                | —        |
| html        | Numeric character references (`&#8212;`) split into 4 tokens                   | cosmetic | yes               | —        |
| html        | A `"` after a blank in text, with no partner, runs to the next `"`             | semantic | no                | —        |
| html        | Single quotes open a string only right after `=`, `(`, `[` or `,`              | cosmetic | no                | —        |
| html        | A `<script>` / `<style>` tag with other attributes than `type` — HTML inside   | cosmetic | no                | ADR 0013 |
| ini         | A value that begins with an apostrophe (`msg = 'n Fout`) runs to the next one  | semantic | no                | —        |
| ini         | Multi-line values via line-continuation (`\` at EOL)                           | cosmetic | no                | —        |
| ini         | `.properties`: `!` comments unrecognised; `;` / `#` in a value opens one       | semantic | no                | —        |
| ini         | `KEY[]` repeated-key array syntax (PHP-style ini)                              | cosmetic | no                | —        |
| java        | `non-sealed` is `non` + `-` + keyword `sealed`                                 | cosmetic | no                | —        |
| java        | Hexadecimal floats split at the `p` (`0x1p-3`)                                 | cosmetic | no                | —        |
| javascript  | Template literal interpolation `${expr}` flat string                           | cosmetic | yes               | ADR 0003 |
| javascript  | A template nested in `${…}` ends the outer one at its first backtick           | semantic | no                | ADR 0003 |
| javascript  | Regex literals `/pat/flags` not distinguished; a quote in one opens a string   | semantic | yes               | —        |
| javascript  | JSX read as plain JavaScript — no bundled grammar covers it                    | n/a      | no                | —        |
| julia       | Nested block comments `#= a #= b =# c =#` close at first `=#` (greedy)         | semantic | no                | —        |
| julia       | Unicode operators (`≠`, `≤`, `∈`) tokenize as ident                            | cosmetic | yes               | —        |
| julia       | String interpolation `$var` / `$(expr)` stays in string span                   | cosmetic | yes               | ADR 0003 |
| julia       | String macros beyond `raw` / `r` / `b` / `v` (`html"…"`) split off as ident    | cosmetic | no                | —        |
| julia       | `n!=0` without spaces is `n!` + `=` + `0`; `1.` and `1f0` split                | cosmetic | no                | —        |
| julia       | An adjoint two bytes before another `'` opens a char literal (`x'y'`)          | semantic | no                | —        |
| kotlin      | A raw string that ends in its own quote (`"""say "hi""""`) closes early        | semantic | no                | —        |
| kotlin      | Nested block comments `/* a /* b */ c */` close at the first `*/`              | semantic | no                | —        |
| lean        | Nested block comments `/- a /- b -/ c -/` close at the first `-/`              | semantic | no                | —        |
| lean        | Unicode operators (`→`, `∀`, `≤`) tokenize as ident                            | cosmetic | yes               | —        |
| lean        | Interpolation holes in `s!"…{x}…"` stay inside string span                     | cosmetic | yes               | ADR 0003 |
| lean        | A comment or string opened on a `#eval` line and closed below it is cut        | semantic | no                | —        |
| llvm_ir     | C-string syntax `c"a\00"` — `c` is an ident before the string                  | cosmetic | yes               | —        |
| llvm_ir     | Aggregate constants `<{ … }>` (packed structs)                                 | cosmetic | no                | —        |
| llvm_ir     | Vector types `<4 x i32>` — `<`, `x`, `>` all separate tokens                   | cosmetic | yes               | —        |
| llvm_ir     | A block named like a keyword (`cleanup:`) is a keyword; `0xK4000` splits       | cosmetic | no                | —        |
| lua         | Hexadecimal floats (`0x1p4`) and LuaJIT `1LL`, `2i`, `0b101` split             | cosmetic | no                | —        |
| makefile    | `define VAR … endef` bodies tokenize as ordinary code, not one span            | cosmetic | no                | —        |
| makefile    | Recipe lines (after a tab) are not routed to the shell grammar                 | cosmetic | yes               | —        |
| makefile    | `#` in a recipe's shell word (`$${x#y}`) starts a comment                      | semantic | no                | —        |
| makefile    | An apostrophe in plain text (`$(info can't)`) opens a string                   | semantic | no                | —        |
| markdown    | Setext underlines (`===`, `---`) are 3-byte ops — same token as a `---` rule   | cosmetic | yes               | —        |
| markdown    | Tables don't get a distinguished kind                                          | cosmetic | yes               | —        |
| markdown    | Prose tokenizes as ident runs (no `prose` kind in 10-kind palette)             | cosmetic | yes               | —        |
| markdown    | A code span opened by two or more backticks is not one span                    | cosmetic | no                | —        |
| markdown    | Snake_case prose words fragment (`_` is emphasis here)                         | cosmetic | yes               | —        |
| mdx         | `{…}` expressions end at the first `}` — a nested `{ {a: 1} }` ends early      | semantic | no                | —        |
| mdx         | JSX tags (`<Chart …>`) tokenize as markdown ops / idents, as raw HTML does     | cosmetic | yes               | —        |
| nasm        | Suffixed hex with a letter digit (`0FFh`) is `number(0)` + `ident(FFh)`        | cosmetic | no                | —        |
| nix         | Indented-string escapes (`''${`, `'''`, `''\n`) close the string early         | semantic | no                | —        |
| nix         | String interpolation `${expr}` stays inside string span                        | cosmetic | no                | ADR 0003 |
| nix         | Path literals (`./foo`, `~/cfg`, `<nixpkgs>`) split as punct + ident           | cosmetic | no                | —        |
| nix         | URL literals (`https://foo`) split as ident + `:` + `//` + path tail           | cosmetic | no                | —        |
| nix         | Leading-dot floats (`.5`) split as `.` + `number`                              | cosmetic | no                | ADR 0026 |
| ocaml       | Nested block comments `(* a (* b *) c *)` close at the first `*)`              | semantic | no                | —        |
| ocaml       | Tagged quoted strings `{tag\|…\|tag}` read as code (`{\|…\|}` is one string)   | semantic | no                | ADR 0030 |
| ocaml       | Polymorphic variants `` `Foo `` (backtick prefix)                              | cosmetic | yes               | —        |
| openqasm    | Floats with a bare dot (`.5`, `2.`) split                                      | cosmetic | no                | ADR 0026 |
| openqasm    | Timing literals (`100ns`, `2us`, `1dt`) split as `number` + `ident`            | cosmetic | no                | —        |
| openqasm    | `pragma` / `cal` text reads as OpenQASM; an apostrophe opens a string          | semantic | no                | —        |
| php         | String interpolation (`"$x"`, `"{$x}"`) stays inside string span               | cosmetic | yes               | ADR 0003 |
| php         | Text outside `<?php … ?>` reads as PHP; an apostrophe in it opens a string     | semantic | no                | —        |
| php         | `?>` inside a `//` or `#` comment does not end the comment                     | semantic | no                | —        |
| php         | A member that spells a keyword (`$q->list()`) is a keyword                     | cosmetic | no                | —        |
| powershell  | `-` joins the variable before it: `$i-1` and `$i--` are one ident each         | semantic | no                | —        |
| powershell  | String interpolation `$var` / `$(expr)` stays inside string span               | cosmetic | yes               | ADR 0003 |
| powershell  | Cmdlet-parameter context — `-Path`, `-Recurse` split as `-` + ident            | cosmetic | yes               | —        |
| powershell  | A backtick outside a string escapes nothing; `#` in a word is a comment        | semantic | no                | —        |
| protobuf    | Custom options bodies tokenize as nested k/v ident pairs                       | cosmetic | yes               | —        |
| protobuf    | A field named like a keyword (`option`, `max`) is a keyword                    | cosmetic | no                | —        |
| python      | F-string interpolation `{expr}` stays inside string span                       | cosmetic | yes               | ADR 0003 |
| python      | An f-string that reuses its quote inside `{…}` (PEP 701) ends there            | semantic | no                | ADR 0003 |
| python      | `match` and `case` are keywords everywhere, also as names (`re.match`)         | cosmetic | no                | —        |
| ruby        | Regex literals `/.../` not distinguished; a quote in one opens a string        | semantic | yes               | —        |
| ruby        | Percent literals (`%q(it's)`, `%w[a' b]`, `%r{"}`) — same                      | semantic | no                | —        |
| ruby        | `?'`, `?"`, `$'`, `$"` open a string; other `?C` literals are `?` + ident      | semantic | no                | —        |
| ruby        | Text after `__END__` reads as code                                             | semantic | no                | —        |
| rust        | Nested block comments `/* a /* b */ c */` close at the first `*/`              | semantic | no                | —        |
| scss        | Sass placeholder selectors `%placeholder` split as `%` op + ident              | cosmetic | yes               | —        |
| scss        | A `//` comment glued to both neighbours (`10px//note`) reads as code           | cosmetic | no                | —        |
| shell       | A `"` nested in an expansion (`"$(cmd "x")"`) ends the outer string            | semantic | no                | ADR 0003 |
| shell       | `$"…"` is `$` + a string; `sed` and `awk` programs are plain strings           | cosmetic | no                | —        |
| sql         | Dollar-quoted strings (PostgreSQL `$$ … $$`, `$tag$ … $tag$`) read as SQL      | semantic | no                | —        |
| sql         | Doubled-quote escape `'it''s'` comes back as two adjacent strings              | cosmetic | no                | —        |
| sql         | MySQL: `\'` escapes only in `E'…'`, and `#` is an operator, not a comment      | semantic | no                | —        |
| svelte      | Logic blocks `{#if}` / `{:else}` / `{/if}` tokenize as raw braces + idents     | cosmetic | yes               | —        |
| svelte      | Single-brace interpolation `{expression}` not routed through JS                | cosmetic | yes               | —        |
| svelte      | Reactive declarations `$:` split as `$` + `:`                                  | cosmetic | yes               | —        |
| svelte      | Event handlers / bindings (`on:click`, `bind:value`) split on `:`              | cosmetic | yes               | —        |
| svelte      | Attribute-bearing block tags `<script lang="ts">` — fall back to HTML          | cosmetic | yes               | ADR 0013 |
| svelte      | A quote after a blank in text (`'tis`) with no partner runs to the next        | semantic | no                | —        |
| swift       | String interpolation `\(expr)` stays inside string span                        | cosmetic | yes               | ADR 0003 |
| swift       | Extended-delimiter escape `\#"` not read — `#"\#"#"#` closes at first `"#`     | semantic | no                | ADR 0030 |
| swift       | Bare regex literals `/x"y/` read as code; `#/…/#` takes one or two `#`         | semantic | no                | —        |
| swift       | Nested block comments `/* a /* b */ c */` close at the first `*/`              | semantic | no                | —        |
| swift       | Hexadecimal floats split at the `p` (`0x1p-3`)                                 | cosmetic | no                | —        |
| swift       | Attribute syntax (`@available`, `@objc`) — `@` in ident_start                  | n/a      | yes               | —        |
| terraform   | String interpolation `${expr}` stays inside string span                        | cosmetic | yes               | ADR 0003 |
| terraform   | A heredoc ends at the first line that begins with its delimiter's name         | semantic | no                | —        |
| terraform   | Splat shorthand `aws_instance.web.*.id` — `*` is 1-byte op amid dotted access  | cosmetic | yes               | —        |
| toml        | A multi-line string that ends in its own quote closes one quote early          | semantic | no                | —        |
| typescript  | Template literal interpolation `${expr}` flat string                           | cosmetic | yes               | ADR 0003 |
| typescript  | A template nested in `${…}` ends the outer one at its first backtick           | semantic | no                | ADR 0003 |
| typescript  | Regex literals `/pat/flags` not distinguished; a quote in one opens a string   | semantic | no                | —        |
| typescript  | JSX / TSX elements (`.tsx`) — not mapped; no bundled grammar covers them       | n/a      | no                | —        |
| vue         | Vue directives (`v-if`, `v-for`, …) tokenize as plain attribute idents         | cosmetic | yes               | —        |
| vue         | Shorthand prefixes (`:`, `@`, `#`) split before attribute name                 | cosmetic | yes               | —        |
| vue         | Mustache `{{ expr }}` interpolation tokenizes as raw braces                    | cosmetic | yes               | —        |
| vue         | Attribute-bearing block tags `<script lang="ts">` — fall back to HTML          | cosmetic | yes               | ADR 0013 |
| vue         | A quote after a blank in text (`'tis`) with no partner runs to the next        | semantic | no                | —        |
| vue         | Custom elements (`<my-component>`) — plain idents (HTML5-compatible)           | n/a      | yes               | —        |
| xml         | DTDs (`<!ELEMENT …>`, `<!ATTLIST …>`)                                          | cosmetic | no                | —        |
| xml         | Single quotes open a string only after `=`; a DTD's `'x.dtd'` is punct + words | cosmetic | no                | —        |
| xml         | A `"` after a blank in text, with no partner, runs to the next `"`             | semantic | no                | —        |
| xml         | XML Schema / XSLT keywords tokenize as plain idents                            | cosmetic | no                | —        |
| yaml        | Block scalars `\|` / `>` — the content lines fragment into plain idents        | cosmetic | no                | —        |
| yaml        | A string glued to a word (`r'x: '`) is not one, and its closer can open one    | semantic | no                | —        |
| yaml        | Document markers `---` / `...` split into three 1-byte tokens each             | cosmetic | no                | —        |
| yaml        | Tags `!!str` / `!foo` split as `!` operator(s) + ident                         | cosmetic | no                | —        |
| zig         | `@`-prefixed builtins (`@import`) tokenize as ident, not keyword               | cosmetic | yes               | ADR 0004 |
| zig         | Quoted identifiers (`@"while"`) split as `@` + string                          | cosmetic | no                | —        |
| zig         | Hexadecimal floats split at the `p` (`0x1p-3`)                                 | cosmetic | no                | —        |

---

## Grammars with no documented gaps

This grammar round-trips its corpus cleanly without any
documented limitation in the file header. That doesn't mean
it's gap-free — it means the maintainer hasn't surfaced any
yet, and real-world inputs may still reveal edge cases worth
opening an issue against vyakarana for.

- **json** — Strict spec, no syntactic variation.

---

## How this doc stays current

Source of truth: the gap-note headers in
`grammars/*.cyml`. owl's bundled grammars are vendored from
[vyakarana](https://github.com/MacCracken/vyakarana) at every
`[deps.vyakarana].tag` bump in `cyrius.cyml`; this doc is
refreshed in the same patch that adds, removes, or rewires a
grammar.

If you find a gap not listed here — either because a real
input trips it or because a grammar header documents it but
this doc doesn't reflect the language yet — the right fix is
upstream in vyakarana's grammar source, with a follow-up
sync in owl.
