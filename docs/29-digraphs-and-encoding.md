# 29 — Digraphs and encoding

*After this chapter you can type characters that aren't on your keyboard, and diagnose the two encoding bugs — wrong character set, wrong line ending — that show up as garbled text and mysterious `^M`s.*

---

## Entering characters your keyboard doesn't have: `Ctrl-k`

In Insert mode (or Command-line mode), `Ctrl-k` followed by a two-character code inserts the character that code maps to — Vim's own mnemonic system, independent of any OS input method:

```
i<C-k>e'
```

Typed in Insert mode, `Ctrl-k` then `e` then `'` inserts `é`. Verified directly: inserting `Ctrl-k` `e` `'` after the word `hello` produces `helloé`. A few more, all real entries from Vim's built-in digraph table:

| Code | Result | Mnemonic |
|---|---|---|
| `e'` | é | e + acute accent |
| `a:` | ä | a + umlaut/diaeresis |
| `n~` | ñ | n + tilde |
| `Co` | © | copyright |
| `Rg` | ® | registered |
| `TM` | ™ | trademark |

The pattern generalizes: the second character is usually a mnemonic for the diacritic or symbol (`'` acute, `:` diaeresis, `~` tilde, `!` grave in some layouts, `>`/`<` for guillemets). You don't need to memorize the table — you need to know `Ctrl-k` exists and reach for `:digraphs` when you need a specific one.

## Listing digraphs: `:digraphs`

```vim
:digraphs
```

Dumps the entire table — hundreds of entries, three columns per row: the two-character code, the resulting character, and its decimal codepoint. A representative slice from a real run:

```
Co ©  169   cO ©  169   -a ª  170
<< «  171   NO ¬  172   -, ¬  172
Rg ®  174   'm ¯  175
14 ¼  188   12 ½  189   34 ¾  190
a: ä  228   e' é  233   n~ ñ  241
```

It's long enough that `:digraphs` is more useful as a search target than a read-top-to-bottom reference: `:digraphs` then `/©` (search the command output) or, more directly, if you already know roughly what you want (a fraction, an accented vowel, a currency symbol), grep the output of `:digraphs` piped through `:redir` to a scratch buffer rather than scanning by eye.

You can also define your own with `:digraph {char1}{char2} {codepoint}` in your vimrc — useful for domain-specific symbols (math, IPA) you type often enough to want a two-keystroke shortcut for.

## Raw codepoints: `Ctrl-v{decimal}` and `Ctrl-v u{hex}`

`Ctrl-k` requires the character to already have a digraph mnemonic. For anything else — or when you already know the exact codepoint and don't want to think of a mnemonic — `Ctrl-v` takes a numeric codepoint directly:

```
Ctrl-v u00e9      " é, by 4-digit hex Unicode codepoint
Ctrl-v 233        " é, by decimal codepoint
```

Verified: both `Ctrl-v u00e9` and `Ctrl-v 233` inserted the same character, `é` (UTF-8 bytes `0xC3 0xA9` in the resulting file) — two spellings of the identical codepoint 233. `Ctrl-v u{hex}` takes exactly 4 hex digits (use `Ctrl-v U{hex}` with 8 digits for codepoints beyond the Basic Multilingual Plane, e.g. emoji); `Ctrl-v {decimal}` takes up to 3 decimal digits.

`Ctrl-v` is also how you insert a literal control character or the literal keypress of something that would otherwise be intercepted as a mapping or command — `Ctrl-v Ctrl-k` inserts a literal `Ctrl-k` byte instead of triggering digraph mode, `Ctrl-v Tab` inserts a real tab even if `Tab` is mapped to something else. It's the general-purpose "I mean this exact byte/keypress, not whatever it usually does" escape hatch.

## `encoding` vs `fileencoding` vs `fileencodings`

Three similarly-named options that control three different things, and confusing them is the source of most Vim mojibake:

| Option | Scope | Meaning |
|---|---|---|
| `'encoding'` | global | How Vim represents text **internally** — in the buffer, in registers, in Vimscript strings. Set once at startup; changing it mid-session is unsupported and rarely what you want. |
| `'fileencoding'` | per-buffer | What encoding **this specific file** is (or will be) on disk. Read: what it was detected as. Write: what it'll be converted to on save. |
| `'fileencodings'` | global | An ordered **list of encodings to try** when a file is opened and its encoding isn't otherwise known — the detection candidates, tried in order. |

Verified end to end: with `'encoding'` at its default `utf-8` and `'fileencodings'` at its default (`ucs-bom,utf-8,default,latin1` on this build), opening a file containing the single byte `0xE9` (which is `é` in Latin-1, but not valid standalone UTF-8) produced:

```
:echo &encoding . " | " . &fileencoding
utf-8 | latin1
```

`'encoding'` stayed `utf-8` — Vim's internal representation never changed. `'fileencoding'` (this buffer only) came back `latin1` — Vim tried `utf-8` first, it failed to decode validly, fell through to `latin1`, which always succeeds since every byte is valid Latin-1. The buffer displayed the character correctly as `é`, transcoded on the fly from the on-disk Latin-1 byte to the internal UTF-8 representation.

> ⚠️ **Gotcha:** if `'fileencodings'` doesn't include a fallback that can decode the file's real encoding, Vim doesn't error loudly — it silently substitutes `?` for bytes it can't interpret as valid UTF-8. Verified: forcing `fileencodings=utf-8` (no fallback) against the same Latin-1 file turned `café` into `caf?` on load, with `'fileencoding'` left blank — no warning, just quietly wrong data that you save right back to disk, now permanently lossy. If you work with any legacy-encoded files (old Windows-1252 exports, Latin-1 database dumps), keep a fallback in `'fileencodings'` — the default already includes `latin1` for exactly this reason; don't narrow it without knowing why.

## Line endings: `fileformat` and `fileformats`

The Unix/Windows/classic-Mac line-ending split has a direct analog to the encoding options above, and works the same way:

| Option | Scope | Meaning |
|---|---|---|
| `'fileformat'` | per-buffer | This file's line-ending convention: `unix` (`\n`), `dos` (`\r\n`), or `mac` (`\r` alone — essentially unused today). |
| `'fileformats'` | global | Ordered list of formats to try detecting, same idea as `'fileencodings'`. |

With the default `'fileformats'` (`unix,dos`), opening a file whose lines end in `\r\n` auto-detects as `dos` — verified directly. Force it to be read as `unix` instead (`:e ++ff=unix file`, or narrow `'fileformats'` to just `unix` before opening) and the `\r` bytes don't disappear — they stay as literal characters at the end of every line, and Vim displays them:

```
line1^M
line2^M
```

That `^M` is Vim's standard notation for an embedded carriage-return control character, and it shows up **regardless of `'list'`** — it isn't a whitespace-visibility feature, it's just how Vim always renders a literal `0x0D` byte sitting in the middle of a line's content instead of being consumed as part of the line ending. Seeing `^M` at the end of every line is the single most recognizable symptom of a DOS-formatted file that got misread (or hand-edited by a tool that assumed Unix line endings) — it means the file's real line ending is `\r\n` but something forced Vim (or another editor) to treat only the `\n` as the terminator, leaving the `\r` behind as visible garbage.

The fix is almost always to just let auto-detection work (don't force `'fileformats'` down to one option) and, if a file needs converting outright:

```vim
:set fileformat=unix
:w
```

This doesn't touch what's currently *displayed* — it changes what gets written on the next `:w`, converting every line ending to `\n` on save.

## Making whitespace and hidden characters visible

```vim
:set list
:set listchars=tab:>-,trail:.,eol:$
```

`'list'` toggles visibility of otherwise-invisible characters; `'listchars'` controls exactly how each category renders. Verified with a file containing a tab and trailing spaces:

```
foo	bar   
baz
```

renders as:

```
foo>----bar...$
baz$
```

The tab (`\t`) shows as `>` followed by fill dashes out to the next tabstop, trailing spaces show as `.`, and end-of-line shows as `$` on every line — which makes a line's true extent unambiguous even when there's invisible trailing whitespace on it. Useful `listchars` keys beyond the three shown: `tab`, `trail`, `eol`, `nbsp` (non-breaking space — a frequent copy-paste-from-a-webpage gremlin that looks like an ordinary space but isn't), and `extends`/`precedes` (markers when a line runs off-screen horizontally with wrapping off).

`'list'` is the right first move whenever whitespace-sensitive text (YAML, Python, Makefiles) is failing to parse for reasons you can't see — trailing whitespace, a stray tab where spaces were expected, or a non-breaking space masquerading as a regular one all become visible immediately instead of requiring you to guess.

---

## Rules of thumb

- `Ctrl-k{code}` for a character you know the digraph mnemonic for; `Ctrl-v u{hex}` or `Ctrl-v{decimal}` when you know the codepoint instead.
- `:digraphs` to browse or search the full table rather than guessing mnemonics.
- `'encoding'` is internal and essentially fixed; `'fileencoding'` is per-file and is what actually varies; `'fileencodings'` is the detection order that decides it.
- A narrowed `'fileencodings'` silently corrupts bytes it can't decode (`?` substitution) instead of erroring — don't strip the `latin1` fallback without a reason.
- `^M` at end of line means a `dos`-formatted file got read with `unix` line endings — it's always visible, with or without `'list'`.
- `:set fileformat=unix` then `:w` normalizes line endings on the next save; it doesn't retroactively fix what's on screen.
- `:set list` first, always, when whitespace-sensitive text is misbehaving for no visible reason.

---

*Previous: [28 — Sessions and viminfo](28-sessions-and-viminfo.md) · Next: [30 — Performance and large files](30-performance-and-large-files.md)*
