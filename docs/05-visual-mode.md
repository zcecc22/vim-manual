# 05 — Visual mode

*After this chapter you can select text three different ways — character, line, and block — operate on the selection with the same operators from Ch. 04, insert into every line of a block at once, and recall your last selection without re-marking it.*

---

## Three shapes of selection

Visual mode has three variants, each entered with a different key, each selecting a different *shape* of text:

| Enter with | Selects | Status line |
|---|---|---|
| `v` | characters — from the anchor to the cursor, following exactly | `-- VISUAL --` |
| `V` | whole lines — from the anchor's line to the cursor's line | `-- VISUAL LINE --` |
| `Ctrl-v` | a rectangular block — a column range across a line range | `-- VISUAL BLOCK --` |

All three work the same way: press the key to set an **anchor** at the cursor, move the cursor with any motion from [Ch. 02](02-basic-motions.md) to extend or shrink the selection, then act on it. `Esc` cancels the selection and returns to Normal mode without doing anything to the buffer.

> **Coming from a modeless editor:** this inverts the usual order. You're used to select-then-act by dragging or shift-clicking, then choosing a command from a menu or shortcut — the selection exists first, independent of what you'll do with it. Vim visual mode is the same shape of workflow (select, then act), which makes it the most immediately familiar part of Vim to a mouse-and-menu user — but it's also the *least* distinctively Vim-like of the editing model, because it skips the operator+motion composition from [Ch. 04](04-operators-and-text-objects.md) that makes Vim fast. Reach for an operator+motion directly (`daw`, `ci"`) when you already know the target; reach for Visual mode when you need to *see* the selection grow before deciding, or when the target isn't a clean motion/text-object.

---

## Charwise: `v`

```
$ printf 'hello world\n' > f.txt
$ vim -Es -c 'normal! vlld' -c 'wq' f.txt
$ cat f.txt
lo world
```

`v` anchors at `h`. `ll` extends the selection two characters right, covering `hel`. `d` deletes the selection — same operator as always, just acting on a Visual-mode range instead of a motion's range.

Every operator from Ch. 04 works identically here: `y` yanks the selection, `c` changes it, `gU`/`gu`/`g~` change its case, `>`/`<` indent it (line-based, covered below).

---

## Linewise: `V`

```
$ printf 'a\nb\nc\n' > f.txt
$ vim -Es -c 'normal! ggVjd' -c 'wq' f.txt
$ cat f.txt
c
```

`V` selects the *whole* current line regardless of cursor column; `j` extends the selection down one more whole line. `d` deletes both entire lines. Use `V` whenever your target is "these lines," not "this text within these lines" — it's the Visual-mode equivalent of doubling an operator (`dd`, `cc`) but for a range you want to see grow interactively, or that spans a variable, cursor-dependent number of lines.

### Indenting a selection: `>` and `<`

```
$ printf 'one\ntwo\nthree\n' > f.txt
$ vim -Es -c 'normal! ggVj>' -c 'wq' f.txt
$ cat f.txt
	one
	two
three
```

`Vj>` selected the first two lines and shifted them right by one `shiftwidth` (a tab here, since `expandtab` is off by default — see [Ch. 11](11-vimrc-and-options.md) for making that spaces instead). `<` shifts left the same way. Both repeat cleanly with `.` ([Ch. 03](03-insert-mode-and-basic-edits.md)) and both accept a count for multiple levels: `3>` indents three `shiftwidth`s at once.

---

## Blockwise: `Ctrl-v`

`Ctrl-v` selects a **rectangle** — a column range applied uniformly across a line range, independent of each line's actual length or content. This is the tool for editing a "column" that isn't a real structural boundary — adding the same prefix to several lines, or deleting a vertical slice out of aligned columns.

### `I` and `A` in blockwise selection

Blockwise `I` inserts *before* the block on every selected line simultaneously; blockwise `A` appends *after* it on every selected line simultaneously. This is the standout blockwise feature — nothing else in Vim edits multiple lines in one keystroke sequence quite like it.

```
$ printf 'aaa\nbbb\nccc\n' > f.txt
$ vim -Es -c 'execute "normal! gg\<C-v>jjIXX\<Esc>"' -c 'wq' f.txt
$ cat f.txt
XXaaa
XXbbb
XXccc
```

`Ctrl-v` anchors a block at the top-left; `jj` extends it down two more lines (still one column wide, since the cursor hasn't moved horizontally); `I` enters Insert mode; typing `XX` and pressing `Esc` replays that same insertion on every line the block covered — not just the one the cursor was on.

```
$ printf 'aaa\nbbb\nccc\n' > f.txt
$ vim -Es -c 'execute "normal! gg\<C-v>jj$AXX\<Esc>"' -c 'wq' f.txt
$ cat f.txt
aaaXX
bbbXX
cccXX
```

`$` before `A` extends the block to the end of each line individually (a special case — normally the block stays a fixed rectangle, but `$` makes it "ragged," running to each line's actual end), then `A` appends `XX` after every line's content, in one operation.

> ⚠️ **Gotcha:** the multi-line insert from blockwise `I`/`A` only takes effect once you press `Esc`. While you're still typing, only the first (top) line shows the new text — this is normal, not a bug; don't panic and undo mid-edit because the other lines look untouched. They update the moment you leave Insert mode.

Blockwise selections combine with `d`, `c`, `y`, and `r` too — `Ctrl-v` then `jj` then `d` deletes a rectangular slice; `r` replaces every character in the block with one character at once. These are less common than `I`/`A` but follow the exact same "operator acts on the selection" rule as the other two Visual modes.

---

## `gv`: recall the last selection

`gv` re-enters Visual mode with the *same* selection you had last time — same shape, same extent — even after you've moved the cursor elsewhere or left Visual mode entirely.

```
$ printf 'aaa\nbbb\nccc\n' > f.txt
$ vim -Es -c 'execute "normal! ggVj\<Esc>Ggvd"' -c 'wq' f.txt
$ cat f.txt
ccc
```

`Vj` selected lines 1–2, `Esc` cancelled without deleting, `G` moved away to the last line, and `gv` brought the exact same two-line selection right back — `d` then deletes it. This is the fix for "I cancelled out of a selection by accident" or "I want to apply a *second* operator to the same range" (select, `y` to yank, `gv` to reselect the same text, `d` to also delete it — two operators, one selection).

---

## `o` and `O`: swap which end you're extending

While inside a Visual selection, `o` jumps the cursor to the **opposite end** of the current selection — the anchor becomes the moving end and vice versa. This lets you grow the selection from *either* side without starting over.

```
$ printf 'abcdefgh\n' > f.txt
$ vim -Es -c 'execute "normal! 0lllvllohd"' -c 'wq' f.txt
$ cat f.txt
abgh
```

`0lll` positions on `d`. `v` anchors there. `ll` extends right to `f`, selecting `def`. `o` swaps the cursor to the anchor end (`d`), leaving `f` fixed as the other end. `h` from there extends *that* side left to `c` — the selection is now `cdef`, grown backward from its original start without losing the forward extension. `d` deletes it, leaving `abgh`.

In blockwise Visual mode, `O` (capital) swaps only the *column*, keeping the line range fixed — useful when you've built a rectangle and realize you extended it from the wrong horizontal corner.

---

## Rules of thumb

- Reach for `v`/`V`/`Ctrl-v` when you need to *see* a selection grow, or the target isn't a clean text object; reach for a direct operator+motion (Ch. 04) when you already know exactly what you're targeting — it's fewer keystrokes and repeats better with `.`.
- `V` for "these whole lines," `v` for "this span of characters," `Ctrl-v` for "this column."
- Blockwise `I`/`A` is the tool for adding the same text to the start/end of several lines at once — remember the edit only appears on all lines after `Esc`.
- `gv` whenever you need to act on the same range twice, or you cancelled a selection by mistake — don't re-select by hand.
- `o` (and blockwise `O`) to grow a selection from the other end instead of cancelling and restarting.
- Every operator you already know from Ch. 04 works unchanged on a Visual selection — you aren't learning new commands here, just a new way to build the target.

---

*Previous: [04 — Operators and text objects](04-operators-and-text-objects.md) · Next: [06 — Search](06-search.md)*
