# 09 — Substitution and command-line mode

*After this chapter you can rewrite text precisely across exactly the lines you mean, drive Normal-mode commands from an Ex command, and edit a long or wrong command line instead of retyping it from scratch.*

---

## `:s` anatomy

The substitute command has four parts, all optional except the pattern and replacement:

```vim
:s/pattern/replacement/flags
```

- **range** (before `s`) — which lines it runs on; defaults to the current line only. Covered next.
- **pattern** — a Vim regex. [Ch. 16](16-regular-expressions-in-vim.md) covers the syntax in depth; this chapter treats it as a black box.
- **replacement** — literal text, plus a few special sequences: `&` is the whole match, `\1`–`\9` are capture groups, `~` is the replacement string used by the *previous* `:s`.
- **flags** — modify how the substitution runs; covered below.

The delimiter doesn't have to be `/`. Any non-alphanumeric, non-whitespace character works, which matters the moment your pattern or replacement contains a literal `/`:

```vim
:s#/usr/local#/opt#
```

is far more readable than escaping every slash as `\/usr\/local\/`.

```
$ printf 'foo bar foo\nfoo baz\n' > f.txt
$ vim -Es -c '%s/foo/QUX/' -c 'wq' f.txt
$ cat f.txt
QUX bar foo
QUX baz
```

`%` here is a range meaning "every line" (below) — without a range, `:s` alone only touches the current line. Notice also that only the *first* `foo` on each line changed; that's the g-flag gotcha, also below.

---

## Ranges: which lines `:s` runs on

A range goes immediately before the command name:

| Range | Meaning |
|---|---|
| *(none)* | current line only |
| `:5` | line 5 |
| `:1,5` | lines 1 through 5 |
| `:%` | the whole file (shorthand for `:1,$`) |
| `:'<,'>` | the most recent Visual selection |
| `:.,+3` | current line through 3 lines below |
| `:'a,'b` | from mark `a` to mark `b` |

`.` means "current line" and `$` means "last line" — `+N`/`-N` after either one just adds or subtracts from it.

```
$ printf '1\n2\n3\n4\n5\n6\n' > f.txt
$ vim -Es -c 'normal! 2G' -c '.,+3s/^/X/' -c 'wq' f.txt
$ cat f.txt
1
X2
X3
X4
X5
6
```

The cursor started on line 2; `.,+3` covered lines 2 through 5.

`:'a,'b` uses marks ([Ch. 08](08-marks-and-jumps.md)) the same way — set two marks, then run a range between them without counting line numbers by hand:

```
$ printf '1\n2\n3\n4\n5\n6\n' > f.txt
$ vim -Es -c 'normal! 2Gma' -c 'normal! 4Gmb' -c "'a,'bs/^/M/" -c 'wq' f.txt
$ cat f.txt
1
M2
M3
M4
5
6
```

`:'<,'>` is the one you'll type without thinking about it: select lines in Visual mode, press `:`, and Vim fills in `'<,'>` for you automatically — you never type the marks yourself.

```
$ printf '1\n2\n3\n4\n5\n6\n' > f.txt
$ vim -Es -c "execute \"normal! 2GVjj\<Esc>\"" -c "'<,'>s/^/V/" -c 'wq' f.txt
$ cat f.txt
1
V2
V3
V4
5
6
```

`V` selected line 2, `jj` extended the selection down to line 4, and `<Esc>` left Visual mode — which is exactly what sets the `<` and `>` marks. The range then covers precisely what was highlighted, no more and no less.

> **Coming from a modeless editor (VS Code, Sublime, etc.):** this is Vim's "replace in selection." There's no separate UI toggle — leaving Visual mode with a selection active and immediately pressing `:` is the entire feature.

---

## Flags: `g c i I`

| Flag | Effect |
|---|---|
| `g` | replace **every** match on a line, not just the first |
| `c` | confirm each substitution interactively |
| `i` | force case-**i**nsensitive matching for this command |
| `I` | force case-sensitive matching, overriding `ignorecase`/`smartcase` |

> ⚠️ **Gotcha:** `:s` without `g` replaces only the **first** match per line, no matter how many times the pattern appears on that line. Coming from tools where "replace" already means "replace all," this is the single most common `:s` surprise.

```
$ printf 'foo bar foo\nfoo baz\n' > f.txt
$ vim -Es -c '%s/foo/QUX/g' -c 'wq' f.txt
$ cat f.txt
QUX bar QUX
QUX baz
```

Same command as the very first example, `g` added — now both `foo`s on line 1 changed. "Replace this pattern everywhere in the file" is `%s/.../.../g` — both pieces are required, one for *which lines*, one for *how many matches per line* — and forgetting either half is a distinct, common mistake.

`i`/`I` override whatever `ignorecase`/`smartcase` ([Ch. 11](11-vimrc-and-options.md)) happen to be set to, for this one command:

```
$ printf 'Foo foo FOO\n' > f.txt
$ vim -Es -c '%s/foo/X/gi' -c 'wq' f.txt
$ cat f.txt
X X X
```

```
$ printf 'Foo foo\n' > f.txt
$ vim -Es -c '%s/foo/X/gI' -c 'wq' f.txt
$ cat f.txt
Foo X
```

Same pattern, `foo`, opposite outcome — `i` matched every case variant present, `I` matched only the exact lowercase spelling, regardless of the session's `ignorecase` setting either way.

`c` makes the substitution interactive: for each match, Vim highlights it and waits for one of:

```
replace with QUX (y/n/a/q/l/^E/^Y)?
```

- `y` — replace this one, move to the next
- `n` — skip this one, move to the next
- `a` — replace this one and **all** remaining matches without asking again
- `q` / `Esc` — stop entirely, leaving later matches untouched
- `l` — replace this one, then stop (**l**ast)
- `Ctrl-e` / `Ctrl-y` — scroll the window without deciding, for when you need more context first

Reach for `c` whenever a pattern is *probably* right but not confident enough to run unattended across a whole file.

---

## `:normal` and `:normal!`

`:normal {commands}` runs `{commands}` as if you'd typed them in Normal mode — which means any Normal-mode sequence, including operators and motions, can be driven from an Ex command, a range, or a script.

```vim
:%normal A;
```

Appends `;` to the end of every line in the file: `%` supplies the range, `:normal` runs `A;<Esc>` (the trailing `<Esc>` is implicit) once per line.

The trailing `!` matters more than it looks like it should:

> ⚠️ **Gotcha:** `:normal` (no `!`) **uses your mappings** — if a key in `{commands}` happens to be remapped, `:normal` runs *your* mapping instead of the key's built-in meaning. `:normal!` **ignores all mappings** (though not abbreviations) and always runs Vim's built-in behavior for each key. Verified:

```
$ printf 'abc\n' > f.txt
$ vim -Es -c 'nnoremap x dw' -c 'normal x' -c 'wq' f.txt
$ cat f.txt

```

```
$ printf 'abc\n' > f.txt
$ vim -Es -c 'nnoremap x dw' -c 'normal! x' -c 'wq' f.txt
$ cat f.txt
bc
```

Same remap (`x` → `dw`), same input line, opposite result: plain `normal x` ran the mapping and deleted the whole word, leaving an empty line; `normal! x` ignored the mapping and ran built-in `x` (delete one character under the cursor), leaving `bc`.

This is why nearly every script, plugin, and shared `:normal` invocation you'll encounter uses `:normal!` — a command that only works correctly in the *absence* of the user's own mappings is fragile in a way that has nothing to do with what it's actually trying to accomplish. Reach for plain `:normal` only when you deliberately want the current user's mappings to apply.

> ⚠️ **Gotcha:** if any key in `{commands}` fails — a motion that can't move because it's already at the start/end of the line or buffer, a search that finds nothing — `:normal`/`:normal!` **aborts immediately** and every key still queued after it is simply never typed. There's no error dialog for a script to catch; the run just stops short, silently. Verified:
>
> ```
> $ printf 'ab\n' > f.txt
> $ vim -Es -c 'normal! $ljjxx' -c 'wq' f.txt
> $ cat f.txt
> ab
> ```
>
> `$` moves to `b`, the last character. `l` then fails — there's nowhere right to go — and the entire rest of the string, `jjxx`, never runs: the buffer comes back completely untouched, not partially edited. The same rule applies to a macro played with `@a`; a fixed-count motion that runs off the end of a shorter-than-expected line doesn't garble that one line, it kills every line after it too. This is exactly why [Ch. 15](15-macros.md) prefers search-based motions over fixed counts inside anything meant to repeat across lines of varying shape.

---

## Editing the command line

The command line (after `:`, `/`, `?`) is its own small mode with its own editing tools, worth knowing once a command runs longer than a few characters.

**`Ctrl-r {register}`** inserts a register's contents at the cursor without leaving the command line:

```
$ printf 'target line\n' > f.txt
$ vim -Es -c 'let @a = "REGVAL"' -c 'call feedkeys(":s/^/" . "\<C-r>a" . "/" . "\<CR>", "tx")' -c 'wq' f.txt
$ cat f.txt
REGVALtarget line
```

Register `a` held `REGVAL`; `Ctrl-r a` on the command line spliced it directly into the `:s` replacement text. This works for any register, including `"` (unnamed) and `%` (current filename) — the full register set is [Ch. 07](07-registers-yank-and-paste.md).

**`Ctrl-r Ctrl-w`** is the special case worth memorizing on its own: it inserts the word currently under the cursor *in the buffer*, no yank required first.

```
$ printf 'hello world\n' > f.txt
$ vim -Es -c 'call feedkeys(":s/^/[" . "\<C-r>\<C-w>" . "]/" . "\<CR>", "tx")' -c 'wq' f.txt
$ cat f.txt
[hello]hello world
```

The cursor was on `hello`; `Ctrl-r Ctrl-w` pulled it straight into the substitute command without leaving the command line to yank it first — the fast path for building a `:s/\<word\>/.../g`-style command against whatever the cursor happens to be sitting on.

**History.** Every command you've run is kept in a per-mode history — one for `:`, a separate one for `/`. `<Up>`/`<Down>` (and `Ctrl-p`/`Ctrl-n`, identical by default) recall older/newer entries whose *beginning* matches what you've already typed: type `:%s` and press `<Up>` repeatedly to cycle only through past substitutions, not your entire command history.

**`q:`** opens the **command-line window**: a real, scrollable, editable buffer holding your command-line history, one entry per line. Edit any line like ordinary text — motions, operators, undo, even a `:s` run against the command itself — then press `<CR>` on a line to execute it. Reach for this the moment a command has gotten long or fiddly enough that single-line editing is the wrong tool. `q/` and `q?` open the equivalent window for search history instead of command history.

> **Coming from Emacs:** `q:` is close in spirit to popping a minibuffer command out into a full, editable buffer — every editing command you already know applies to the command itself before you commit it, rather than being limited to backspace and retype.

---

## Rules of thumb

- `:s` without `g` replaces only the first match per line — `%s/.../.../g` is "replace everywhere," and both halves are required for that meaning.
- Select in Visual mode first, then press `:` — Vim fills in `'<,'>` for you; don't type the marks by hand.
- `:'a,'b` runs a range between two marks when you know *where* but not *which line numbers*.
- Use `:normal!`, not `:normal`, in anything you write down, share, or script — it's immune to whatever mappings happen to be active in whoever's session runs it.
- Reach for `c` on `:s` when a pattern is probably right but not proven; drop it once you trust the pattern.
- `Ctrl-r Ctrl-w` on the command line beats yanking a word first just to reuse it in a `:s` or `:g`.
- `q:` when a command-line edit needs real text-editing tools, not just backspace and retype.

---

*Previous: [08 — Marks and jumps](08-marks-and-jumps.md) · Next: [10 — Files, buffers, windows, tabs](10-files-buffers-windows-tabs.md)*
