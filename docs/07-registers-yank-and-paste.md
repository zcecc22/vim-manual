# 07 — Registers, yank, and paste

*After this chapter you know which of Vim's ten kinds of register your last delete or yank actually landed in, how to reach the specific one you need, and how to paste without silently losing what you just deleted.*

---

## There is no single clipboard

Every delete, change, and yank in Vim writes to a **register** — a named storage slot — and there isn't just one. `:help registers` organizes them into ten distinct kinds, and the single most common paste bug in Vim happens because people assume there's one clipboard (like every other editor) when there are actually several, updated by different operations, with real precedence rules between them.

```vim
"{register}{command}
```

Any register is addressed by prefixing a command with `"` followed by the register's name — `"ayy` yanks into register `a`; `"ap` pastes from register `a`. Omit the prefix and you get the **unnamed register**, `"`, which is where most day-to-day operations default to.

This chapter covers nine of the ten: the unnamed register, numbered, small-delete, named, the read-only/system group, the alternate-file register, the clipboard registers, and the black hole. The tenth — `"=`, the **expression register** — is different enough in kind (it runs Vimscript rather than storing text) that it gets its own treatment in [Ch. 31](31-expression-register-and-advanced-registers.md).

---

## The unnamed register: where things go by default

```
$ printf 'hello\nworld\n' > f.txt
$ vim -Es -c 'normal! ggyyp' -c 'wq' f.txt
$ cat f.txt
hello
hello
world
```

`yy` (no register prefix) yanked the current line into the unnamed register; `p` pasted it. This is the register every plain `d`, `c`, `x`, `s`, and `y` writes to when you don't specify one — and it's also a **mirror**: writing to most other registers (numbered, named) simultaneously updates the unnamed register to match. That mirroring is exactly what causes the classic bug below.

---

## Numbered registers: `"0` through `"9`

Numbered registers record history automatically, and — this is the detail that saves you — **yanks and deletes go to different ones**:

- `"0` always holds your **most recent yank**, and *only* yanks — deletes never touch it.
- `"1` holds your most recent **delete or change** of a line or more; each subsequent delete shifts `"1`→`"2`→`"3`, and so on down to `"9`, discarding whatever fell off the end.

```
$ printf 'aaa\nbbb\nccc\n' > f.txt
$ vim -Es -c 'normal! ggyyjdd"0p' -c 'wq' f.txt
$ cat f.txt
aaa
ccc
aaa
```

Trace it: `yy` yanks `aaa` (now in `"0`, and mirrored into the unnamed register). `j` moves down. `dd` deletes `bbb` — this shifts into `"1`, and **also overwrites the unnamed register** with `bbb`, since delete mirrors into `"` too. If you'd pressed bare `p` here, you'd paste `bbb`, not the `aaa` you yanked a moment ago — that's the bug. But `"0p` explicitly reaches past the unnamed register into the untouched yank register, correctly pasting `aaa`.

```
$ printf 'aaa\nbbb\nccc\n' > f.txt
$ vim -Es -c 'normal! ggdd' -c 'normal! "1p' -c 'wq' f.txt
$ cat f.txt
bbb
aaa
ccc
```

`dd` deleted `aaa` into `"1` (and the unnamed register). `"1p` pasted it back explicitly. In this single-delete case `"1` and bare `p` would agree — the difference only shows up once a *second* delete or yank happens in between, which is exactly the situation `"0` and `"1` exist to disambiguate.

> ⚠️ **Gotcha:** `yiw` a word, move elsewhere, `dw` a different word, then `p` — you'll paste the deleted word, not the one you yanked. This is the single most common paste bug in Vim, and it's not a bug in Vim; it's the unnamed register doing exactly what it's documented to do. The fix is a habit: once you've yanked something you intend to paste later and you know more deletes are coming before you paste it, use `"0p` instead of bare `p`.

One more numbered-adjacent register, easy to miss because nothing ever asks you to name it: **`"-`**, the small-delete register. Any delete of *less than one line* — `dw`, `x`, `s`, anything that doesn't remove a whole line — lands here instead of shifting into the `"1`-`"9` ring, which is reserved for line-and-larger deletes. Verified: `dw` on `hello world` populates `"-` with `hello ` while leaving `"1` untouched. You rarely address `"-` by name, but it's why a string of small in-line edits doesn't churn through your `"1`-`"9` history the way line deletes do.

---

## Named registers: `"a` through `"z`, and appending with `"A`–`"Z`

26 registers you control explicitly, with no automatic shifting — nothing overwrites `"a` except another operation that explicitly targets `"a`. Use lowercase to **set**, uppercase to **append**:

```
$ printf 'one\ntwo\nthree\n' > f.txt
$ vim -Es -c 'normal! gg"ayyj"Ayyj"Ayy' -c 'normal! G"ap' -c 'wq' f.txt
$ cat f.txt
one
two
three
one
two
three
```

`"ayy` set register `a` to `one`. `"Ayy` (capital) *appended* `two` to it rather than overwriting — register `a` is now `one\ntwo`. A second `"Ayy` appended `three`. `"ap` at the end pasted the accumulated three-line block in one paste. This append-with-uppercase pattern is the standard way to collect scattered lines from around a buffer (or several buffers) into one register before pasting them somewhere else as a block — far more reliable than yanking a huge range and hoping nothing in between is unwanted.

Because named registers are never touched by ordinary unprefixed deletes or yanks, they're also the right tool for "hold this out of the way while I do other editing" — stash something in `"z`, do unrelated work using the unnamed register freely, and `"z` is still exactly what you left it.

---

## The read-only and system registers

A handful of registers are populated automatically by Vim itself and can be *read* (pasted, or inserted with `Ctrl-r` from Insert/Command-line mode) but not meaningfully written to directly:

| Register | Holds |
|---|---|
| `".` | the text from your **most recent Insert-mode session** |
| `"%` | the **current file's name** |
| `"#` | the **alternate file's name** — see [Ch. 10](10-files-buffers-windows-tabs.md) |
| `"/` | your **most recent search pattern** |
| `":` | your **most recent Ex/command-line command** |

```
$ printf 'x\n' > f.txt
$ vim -Es -c 'execute "normal! Ahello\<Esc>o\<C-r>.\<Esc>"' -c 'wq' f.txt
$ cat f.txt
xhello
hello
```

Typing `hello` in one Insert session, leaving, opening a new line, then `Ctrl-r .` re-inserted the exact text of that last Insert session — without needing to have yanked or deleted it first. This is handy when you realize immediately after leaving Insert mode that you need the same text again somewhere else.

```
$ printf 'x\n' > f.txt
$ vim -Es -c 'execute "normal! o\<C-r>%\<Esc>"' -c 'wq' f.txt
$ cat f.txt
x
f.txt
```

`Ctrl-r %` inserted the buffer's own filename — useful for writing comments, commit messages, or headers referencing the file you're already in, without typing or copy-pasting it from anywhere.

```
$ printf 'needle here\nsecond line\n' > f.txt
$ vim -Es -c 'execute "normal! /needle\<CR>"' -c 'execute "normal! Go\<C-r>/\<Esc>"' -c 'wq' f.txt
$ cat f.txt
needle here
second line
needle
```

`"/ ` held the pattern from the `/needle` search; `Ctrl-r /` inserted it as literal text. This is a fast way to reuse a search pattern you just typed as an actual string in the buffer, or (more commonly) as the basis for a `:s` command — `:%s/<Ctrl-r>//replacement/g` reuses whatever you last searched for as the substitution target without retyping it.

---

## The clipboard registers: `"+` and `"*`

`"+` is the system **clipboard** — the same one Ctrl-C/Ctrl-V uses outside Vim; `"*` is the X11 **primary selection** (the "select text to copy, middle-click to paste" clipboard, on X11/Wayland systems that have one — meaningless on Windows and most default macOS setups, where it's usually aliased to the same thing as `"+`). Reach `"+` explicitly for cross-application copy/paste:

```vim
"+yy      " yank the current line to the system clipboard
"+p       " paste from the system clipboard
```

<!-- requires +clipboard -->

Both require Vim to be built with the `+clipboard` feature — check with `:echo has('clipboard')`. Many minimal or headless Vim builds (including the one used to verify the examples in this manual) are compiled *without* it, in which case `"+`/`"*` silently behave like an ordinary empty register rather than erroring, which is its own trap: a `"+yy` that appears to succeed but doesn't actually leave anything on the system clipboard, discovered only when the paste outside Vim comes up empty. If cross-application paste isn't working, `:echo has('clipboard')` is the first thing to check, before assuming you mistyped the register name.

---

## The black hole register: `"_`

`"_` discards whatever is written to it — nothing is stored, and critically, **the unnamed register is not touched either**. This is the fix for the exact bug described above: delete something you don't want to keep, without clobbering what you were planning to paste.

```
$ printf 'keep this\ndelete this\n' > f.txt
$ vim -Es -c 'execute "normal! ggyyG\"_ddp"' -c 'wq' f.txt
$ cat f.txt
keep this
keep this
```

`yy` yanked `keep this`. `"_dd` deleted `delete this` *into the black hole* instead of the unnamed register. `p` still pastes `keep this` — the delete never got a chance to overwrite it. Compare the same sequence without the black hole:

```
$ printf 'keep this\ndelete this\n' > f.txt
$ vim -Es -c 'execute "normal! ggyyGddp"' -c 'wq' f.txt
$ cat f.txt
keep this
delete this
```

Same yank, same paste position — but the ordinary `dd` overwrote the unnamed register, so `p` now pastes `delete this` instead. `"_` is the standard idiom for "replace this with what I yanked" as a single clean move: `"_diwP` (delete-into-void, then paste-before) swaps a word for whatever's in the unnamed register without a temporary named register.

---

## `p`, `P`, `gp`, `gP`

| Command | Pastes | Cursor ends up |
|---|---|---|
| `p` | after the cursor (charwise) / below the line (linewise) | on the last character/line of the pasted text |
| `P` | before the cursor (charwise) / above the line (linewise) | on the last character/line of the pasted text |
| `gp` | same as `p` | just **after** the pasted text |
| `gP` | same as `P` | just **after** the pasted text |

```
$ printf 'hello world\n' > f.txt
$ vim -Es -c 'execute "normal! yiwwviwp"' -c 'wq' f.txt
$ cat f.txt
hello hello
```

`yiw` yanked `hello`; `w` moved to `world`; `viwp` selected `world` (Visual, [Ch. 05](05-visual-mode.md)) and replaced the selection with the paste, in one motion — this is `p` acting on a Visual selection rather than the cursor position, and it's the standard way to swap one word for another already-yanked one.

```
$ printf 'aaa\nbbb\n' > f.txt
$ vim -Es -c 'execute "normal! ggyygpix\<Esc>"' -c 'wq' f.txt
$ cat f.txt
aaa
aaa
xbbb
```

```
$ printf 'aaa\nbbb\n' > f.txt
$ vim -Es -c 'execute "normal! ggyypix\<Esc>"' -c 'wq' f.txt
$ cat f.txt
aaa
xaaa
bbb
```

Same yank, same paste — the only difference is `p` vs `gp`. With `p`, the cursor lands *on* the pasted line, so the subsequent `i` inserts into it (`xaaa`). With `gp`, the cursor lands on the line *after* the pasted text, so the same `i` inserts into the original next line instead (`xbbb`). Reach for `gp`/`gP` specifically when you're about to keep typing past the paste — it saves a `j` (or equivalent) to get there yourself.

---

## Rules of thumb

- There is no single clipboard. Know which register your last delete or yank landed in before you paste — don't assume.
- `"0p` when you want your last *yank* specifically, regardless of any deletes since. This is the fix for the single most common paste bug.
- `"_` before a delete you don't want to keep, whenever you're about to paste something else afterward — `"_diwP` is the idiomatic "replace with what I yanked."
- Uppercase a named register (`"A`, `"B`, ...) to append instead of overwrite — the standard way to collect scattered lines into one paste-able block.
- `Ctrl-r {register}` inserts a register's contents from Insert or Command-line mode — `Ctrl-r %` for the filename and `Ctrl-r /` for the last search pattern are worth knowing by heart.
- `"+`/`"*` only work if Vim was built with `+clipboard` — check `:echo has('clipboard')` before assuming cross-application paste is broken.
- `gp`/`gP` over `p`/`P` when you're about to type immediately after the paste — the cursor's already where you need it.

---

*Previous: [06 — Search](06-search.md) · Next: [08 — Marks and jumps](08-marks-and-jumps.md)*
