# 08 — Marks and jumps

*After this chapter you can bookmark exact positions and return to them precisely or by line, retrace your recent cursor jumps without hunting for where you were, and jump straight back to your last few edits across the whole buffer.*

---

## Setting and using marks

A mark is a named bookmark for a single position: line and column. Set one with `m{letter}`, jump to it with either `` ` `` (backtick, **exact position**) or `'` (apostrophe, **start of that line**).

```vim
ma          " set mark 'a' at the cursor
`a          " jump to the exact line and column of mark 'a'
'a          " jump to the first non-blank of mark a's line
```

```
$ printf 'one\ntwo three\nfour\n' > f.txt
$ vim -Es -c 'execute "normal! ggjfhma"' -c 'execute "normal! G`ai|\<Esc>"' -c 'wq' f.txt
$ cat f.txt
one
two t|hree
four
```

Mark `a` was set on the `h` inside `three`. Jumping back with `` `a `` from the last line landed the cursor on that *exact character* — column and all.

```
$ printf 'one\ntwo three\nfour\n' > f.txt
$ vim -Es -c 'execute "normal! ggjfhma"' -c 'execute "normal! G\x27aI|\<Esc>"' -c 'wq' f.txt
$ cat f.txt
one
|two three
four
```

Same mark, but `'a` (apostrophe) landed on the first non-blank of that line instead — the column information is discarded. This mirrors the `` ` ``/`'` split you already know from `` `` ``/`` '' `` (below) and from `^` vs a column-precise motion: backtick variants are exact, apostrophe variants are linewise.

Lowercase marks (`ma`–`mz`) are **local to the buffer** they were set in. Uppercase marks (`mA`–`mZ`) are **global** — they work across files, and jumping to one automatically opens the file it was set in if it isn't already loaded. Use lowercase for "come back to this spot in this file"; use uppercase for a handful of genuinely cross-file bookmarks (a config file and its main entry point, for instance) you want reachable from anywhere.

---

## Automatic marks

Vim maintains several marks for you, without any `m{letter}` on your part:

| Mark | Meaning |
|---|---|
| `` `` `` | position before the **last jump** |
| `` `. `` | position of the **last change** |
| `` `^ `` | position where you **last left Insert mode** |
| `` `[ `` | start of the **last change or yank** |
| `` `] `` | end of the **last change or yank** |

```
$ printf 'one\ntwo\nthree\nfour\nfive\n' > f.txt
$ vim -Es -c 'execute "normal! ggG``i|\<Esc>"' -c 'wq' f.txt
$ cat f.txt
|one
two
three
four
five
```

`gg` then `G` is a jump (line 1 to line 5). `` `` `` (double backtick) jumped straight back to line 1 — where the cursor was *before* that jump. This is the fastest way to say "take me back to wherever I just came from," and it's genuinely reflexive once it's in your fingers: jump somewhere to check something, `` `` `` to return.

```
$ printf 'one\ntwo\nthree\n' > f.txt
$ vim -Es -c 'execute "normal! ggjccXX\<Esc>gg`.i|\<Esc>"' -c 'wq' f.txt
$ cat f.txt
one
|XX
three
```

`cc` on line 2 changed it to `XX` — that's the last change. `` `. `` from line 1 jumped straight to it. This is the tool for "where was I editing a moment ago," independent of the jumplist below, and it survives things that don't count as jumps (ordinary insertion, small in-place edits).

```
$ printf 'hello world\n' > f.txt
$ vim -Es -c 'execute "normal! ggyiw`]a|\<Esc>"' -c 'wq' f.txt
$ cat f.txt
hello| world
```

`yiw` yanked `hello`. `` `] `` jumped to the *end* of what was just yanked — useful after a yank or a paste to immediately continue editing right where that text stopped, without recalculating the position yourself. `` `[ `` is the same idea for the *start* of the last change/yank.

---

## The jumplist: `Ctrl-o` / `Ctrl-i`, `:jumps`

Vim automatically records a **jumplist** — a history of positions you've jumped *from*, not every cursor movement, but genuinely large motions: `G`, `gg`, searches, marks, `%`, and a few others (`hjkl` and small motions don't count). `Ctrl-o` steps backward through it, `Ctrl-i` steps forward again — the same relationship as browser back/forward.

```
$ printf 'one\ntwo\nthree\nfour\nfive\n' > f.txt
$ vim -Es -c 'execute "normal! ggG\<C-o>\<C-i>i|\<Esc>"' -c 'wq' f.txt
$ cat f.txt
one
two
three
four
|five
```

`gg` then `G` jumped from line 1 to line 5 (recording line 1 in the jumplist). `Ctrl-o` went back to line 1; `Ctrl-i` went forward again to line 5, where the `|` landed — a full round trip through the jumplist, confirming both directions work as a genuine history, not just a single "undo the last jump."

`:jumps` lists the whole history:

```
$ vim -Es -c 'execute "normal! ggG"' -c 'redir! > out.txt' -c 'jumps' -c 'redir END' -c 'q!' f.txt
$ cat out.txt

 jump line  col file/text
   2     5    0 five
   1     1    0 one
>
```

Each row is a recorded position; the `>` marks your current place in the list. Numbers count outward from `>` in both directions — `2` here means "two `Ctrl-o` presses away." Reach for `:jumps` when `Ctrl-o` alone isn't finding what you want fast enough and you'd rather see the whole list at once.

> **Coming from Emacs:** the jumplist is close in spirit to Emacs's mark ring (`C-u C-SPC` repeatedly), but it's populated *automatically* by "big" motions rather than requiring you to push a mark yourself before every move. You don't need to plan ahead — the jumplist is already there once you've been navigating for more than a few seconds.

---

## The changelist: `g;` / `g,`, `:changes`

Related but distinct: the **changelist** tracks positions of your recent *edits*, not your recent *jumps*. `g;` steps backward through it (older changes), `g,` steps forward (more recent changes) — the mnemonic is that `;`/`,` already mean "repeat"/"repeat reversed" from character search ([Ch. 02](02-basic-motions.md)), reused here for a different kind of history.

```
$ printf 'one\ntwo\nthree\n' > f.txt
$ vim -Es -c 'execute "normal! ggxGxgg"' -c 'execute "normal! g;i|\<Esc>"' -c 'wq' f.txt
$ cat f.txt
ne
two
|hree
```

`x` on line 1 and `x` on line 3 are two changes. After navigating away to line 1 with `gg`, `g;` jumped straight to the position of the *most recent* change — line 3 — without needing a mark or the jumplist.

`:changes` lists them the same way `:jumps` lists the jumplist:

```
$ vim -Es -c 'execute "normal! ggxGx"' -c 'redir! > out.txt' -c 'changes' -c 'redir END' -c 'q!' f.txt
$ cat out.txt

change line  col text
    1     3    0 hree
>
```

Use `` `. `` (above) when you want "my single most recent edit, right now." Use `g;`/`g,`/`:changes` when you want to walk *back through several* recent edits in sequence — after a refactor that touched five places, `g;` five times retraces every one of them in order, which `` `. `` alone can't do since it only ever points at the latest.

---

## Rules of thumb

- `` `` `` (double backtick) to snap back after checking something far away — it's the fastest "take me back" in the whole manual.
- `` `. `` for "where did I just edit," independent of how you got there.
- Lowercase marks are per-buffer bookmarks; uppercase marks are global and will open the file for you — use uppercase sparingly, for the handful of places you genuinely want reachable from anywhere.
- `Ctrl-o`/`Ctrl-i` for retracing *navigation* history; `g;`/`g,` for retracing *edit* history — they're separate lists tracking separate things, and reaching for the wrong one is a common early confusion.
- `:jumps` / `:changes` when you need to see the whole list at once instead of stepping blindly.
- `` `[ ``/`` `] `` right after a yank or paste to continue editing exactly where that text starts or ends, without recalculating the position by hand.

---

*Previous: [07 — Registers, yank, and paste](07-registers-yank-and-paste.md) · Next: [09 — Substitution and command-line mode](09-substitution-and-command-line-mode.md)*
