# 02 — Basic motions

*After this chapter you can move the cursor anywhere in a buffer without touching the arrow keys or the mouse, using the same commands that later become operator targets.*

---

## Why not the arrow keys

The arrow keys work in Vim. Nobody is taking them from you. But `hjkl` sit on the home row, and every motion you learn in this chapter is not just "a way to move" — it's also a **target for operators** in [Ch. 04](04-operators-and-text-objects.md). `d` + a motion deletes exactly what that motion covers. If you never learn the motions properly because arrow keys "already work," you never get the operator grammar either, and that grammar is most of what makes Vim fast. Learn the motions as motions, independent of moving — the payoff comes later.

```vim
h    " left
j    " down
k    " up
l    " right
```

That's it for `hjkl` itself — the reason to use them is everything downstream, not the keys themselves.

---

## Word motions: `w b e ge`

| Motion | Moves to |
|---|---|
| `w` | start of the next word |
| `b` | start of the previous (or current) word |
| `e` | end of the current or next word |
| `ge` | end of the previous word |

```
$ printf 'foo bar baz\n' > f.txt
$ vim -Es -c 'normal! 0e' -c 'normal! a|' -c 'wq' f.txt
$ cat f.txt
foo| bar baz
```

`e` lands on the last character of the current word, not one past it. This matters: `e` is inclusive of the last letter, which is why `de` deletes through the end of the word instead of stopping short.

**A word, by Vim's definition, is a maximal run of "word characters" (letters, digits, underscore) OR a maximal run of "other non-blank characters" (punctuation) — never a mix, and whitespace is always a boundary.** That's why `-` splits a word in two:

```
$ printf 'foo-bar baz\n' > f.txt
$ vim -Es -c 'normal! 0w' -c 'normal! i|' -c 'wq' f.txt
$ cat f.txt
foo|-bar baz
```

`w` from the start of `foo-bar` stops at the `-`, because punctuation is its own word class distinct from `foo`.

---

## WORD motions: `W B E gE`

Uppercase versions treat **any contiguous non-blank run as a single WORD**, ignoring punctuation boundaries entirely. Same file, same starting position, uppercase `W`:

```
$ printf 'foo-bar baz\n' > f.txt
$ vim -Es -c 'normal! 0W' -c 'normal! i|' -c 'wq' f.txt
$ cat f.txt
foo-bar |baz
```

`W` skipped straight past the whole `foo-bar` token to `baz`, because WORD motions only care about whitespace, not punctuation.

> ⚠️ **Gotcha:** this distinction bites hardest in code, where identifiers are full of `.`, `_`, `->`, `::`, and `(`. `dw` on `foo.bar()` deletes only `foo`, stopping at the `.`; `dW` deletes the whole `foo.bar()` token. Neither is "more correct" — pick the one that matches what you're actually trying to select. When in doubt for code, text objects ([Ch. 04](04-operators-and-text-objects.md)) are usually a better fit than either.

---

## Line motions: `0 ^ $ g_`

| Motion | Moves to |
|---|---|
| `0` | column 1, literally — the very first character, including leading whitespace |
| `^` | the first *non-blank* character on the line |
| `$` | the last character on the line |
| `g_` | the last *non-blank* character on the line |

```
$ printf '   foo bar   \n' > f.txt
$ vim -Es -c 'normal! $'  -c 'normal! i|' -c 'wq' f.txt; cat f.txt
   foo bar  | 
$ vim -Es -c 'normal! g_' -c 'normal! a|' -c 'wq' f.txt; cat f.txt
   foo bar|   
$ vim -Es -c 'normal! ^'  -c 'normal! i|' -c 'wq' f.txt; cat f.txt
   |foo bar
```

On a line with leading and trailing whitespace, `0` lands before the leading spaces, `^` lands on `f`, `$` lands on the final trailing space, and `g_` lands on the final `r`. Reach for `^` instead of `0` by default — you almost always want the first real character, not the literal start of the line, and for indented code `^` saves you from having to skip past the indent yourself.

---

## Screen motions: `H M L`, `Ctrl-d/u/f/b`

These move relative to what's currently *visible*, not relative to the file:

| Motion | Moves to |
|---|---|
| `H` | top of the visible window (**H**igh) |
| `M` | middle of the visible window |
| `L` | bottom of the visible window (**L**ow) |
| `Ctrl-d` | scroll **d**own half a screen |
| `Ctrl-u` | scroll **u**p half a screen |
| `Ctrl-f` | scroll **f**orward a full screen |
| `Ctrl-b` | scroll **b**ackward a full screen |

`Ctrl-d`/`Ctrl-u` (half-screen) are the ones you'll actually reach for day to day — full-screen jumps with `Ctrl-f`/`Ctrl-b` tend to lose your place, since nothing from the previous screen stays visible for context.

---

## File motions: `gg G`, `:N`

| Motion | Moves to |
|---|---|
| `gg` | first line of the file |
| `G` | last line of the file |
| `{count}G` or `{count}gg` | that specific line number |
| `:N` (Ex command, e.g. `:42`) | line N |

```
$ printf 'line1\nline2\nline3\nline4\n' > f.txt
$ vim -Es -c 'normal! 3G' -c 'normal! I|' -c 'wq' f.txt
$ cat f.txt
line1
line2
|line3
line4
```

`3G` jumped straight to line 3. `:set number` (covered in [Ch. 11](11-vimrc-and-options.md)) makes these targets visible as you work; `:set relativenumber` shows the count you'd need for a motion like `5j` at a glance, which is genuinely worth turning on early.

---

## Counts prefix any motion

Every motion in this chapter (and in the rest of the manual) accepts a leading count that repeats it:

```
$ printf 'one two three four five\n' > f.txt
$ vim -Es -c 'normal! 03w' -c 'normal! i|' -c 'wq' f.txt
$ cat f.txt
one two three |four five
```

`3w` moved three words forward in one command instead of three separate `w` presses. This isn't a special case — it's a general rule that applies uniformly to motions, operators, and the combination of the two (`d3w`, `3dw`, `5j`, `10G`). Counts are covered again, combined with operators, in [Ch. 04](04-operators-and-text-objects.md) — the two combine multiplicatively (`2d3w` deletes six words), which is rarely useful but is a good way to confirm you understand how counts nest.

---

## Character search: `f F t T` and `; ,`

These search *within the current line only* for a specific character:

| Motion | Effect |
|---|---|
| `f{char}` | forward, land **on** the next `{char}` |
| `F{char}` | backward, land **on** the previous `{char}` |
| `t{char}` | forward, land **just before** the next `{char}` |
| `T{char}` | backward, land **just before** (i.e. just after, going backward) the previous `{char}` |
| `;` | repeat the last `f`/`F`/`t`/`T`, same direction |
| `,` | repeat the last `f`/`F`/`t`/`T`, opposite direction |

```
$ printf 'the quick brown fox\n' > f.txt
$ vim -Es -c 'normal! 0fq' -c 'normal! i|' -c 'wq' f.txt
$ cat f.txt
the |quick brown fox
$ vim -Es -c 'normal! 0tq' -c 'normal! i|' -c 'wq' f.txt
$ cat f.txt
the| quick brown fox
```

`fq` lands the cursor directly on `q`; `tq` stops one short, on the space before it. The `t`/`T` pair exists specifically because "everything up to but not including a delimiter" is a common editing target — `dt,` deletes up to (not including) the next comma, which is a very common way to trim a function argument.

`;` and `,` chain repeats without retyping the character:

```
$ printf 'a.b.c.d\n' > f.txt
$ vim -Es -c 'normal! 0f.;' -c 'normal! i|' -c 'wq' f.txt
$ cat f.txt
a.b|.c.d
```

`f.` found the first `.`; `;` repeated it and found the second. Each additional `;` walks one more occurrence forward; `,` would walk back the other way.

> ⚠️ **Gotcha:** `;` and `,` are relative to the *last* `f`/`F`/`t`/`T` you issued, in whatever mode — if you switch from searching for `,` to searching for `x` via a fresh `fx`, subsequent `;`/`,` now repeat *that* search, not the old one. There's no history stack; only the most recent character search is remembered.

---

## Rules of thumb

- Use `hjkl` for single-character nudges; for anything longer, reach for a motion with intent (`w`, `f{char}`, `3j`) instead of holding a direction key down.
- Default to `^` over `0` — you almost always want the first real character, not the literal column 1.
- Lowercase `w`/`b`/`e` respect punctuation boundaries; uppercase `W`/`B`/`E` don't. Pick based on whether you care about the punctuation.
- `t{char}` (stop before) pairs naturally with `d` and `c` for "everything up to this delimiter"; `f{char}` (land on) pairs naturally with plain navigation.
- Prefix any motion with a count before reaching for repeated keypresses: `5j`, `3w`, `2fx`.
- `;`/`,` save retyping the character in a repeated `f`/`t` search — use them instead of reissuing `fx` over and over.

---

*Previous: [01 — Orientation](01-orientation.md) · Next: [03 — Insert mode and basic edits](03-insert-mode-and-basic-edits.md)*
