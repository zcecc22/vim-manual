# 20 — Formatting and spelling

*After this chapter you can reflow paragraphs and comments to a line width without a plugin, and catch and fix spelling mistakes as you write, all with built-in Vim.*

---

## `gq{motion}` — reflow to `'textwidth'`

`gq` is an operator like `d` or `c`: it takes a motion or text object and reformats those lines to wrap at `'textwidth'` columns, breaking and rejoining lines as needed.

```
$ printf 'This is a long line of text that should wrap because it exceeds the textwidth setting we configure here.\n' > f.txt
$ vim -Es -u NONE -c 'set textwidth=30' -c 'normal! gqq' -c 'wq' f.txt
$ cat f.txt
This is a long line of text
that should wrap because it
exceeds the textwidth setting
we configure here.
```

`gqq` is `gq` applied to the current line (the doubled-letter shorthand pattern, same as `dd`/`yy`). The two you'll use constantly:

- `gqap` — reflow the current paragraph (`ap`, from [Ch. 17](17-advanced-text-objects-and-motions.md)).
- `gqG` — reflow from the cursor to end of file.

`gq` with no `'textwidth'` set (the default, `0`) falls back to wrapping at the window width, which is rarely what you want for prose — set `'textwidth'` explicitly for any file you intend to reflow.

---

## `gw` — reflow without moving the cursor

`gq` leaves the cursor at the end of the reformatted text. `gw` does the identical reflow but restores the cursor to the same word it was on before — useful when you're reflowing a paragraph in passing and want to keep editing from where you were, not from wherever the reflow happened to leave you.

```
$ printf 'aaa bbb ccc ddd eee fff ggg hhh\n' > f.txt
$ vim -Es -u NONE -c 'set textwidth=10' -c 'normal! wwgwapix|' -c 'wq' f.txt
$ cat f.txt
aaa bbb
x|ccc ddd
eee fff
ggg hhh
```

Cursor moved forward two words to `ccc`, `gwap` reflowed the whole paragraph, and the cursor was still sitting on `ccc` afterward — now on line 2 because of the rewrap, but on the same *word*. The inserted `x|` marker confirms it. With `gq` instead of `gw`, the cursor would have ended up at the end of the reformatted block, on `hhh`.

---

## `'formatoptions'`: the flags that matter day to day

`gq`'s behavior — what counts as a paragraph, whether comment leaders get preserved, whether numbered lists stay separate — is controlled by `'formatoptions'`, a string of single-letter flags. There are more flags than are worth memorizing; these are the ones that come up constantly:

| Flag | Effect |
|---|---|
| `t` | Auto-wrap normal text using `'textwidth'` as you type |
| `c` | Auto-wrap comments too, and `gq` reinserts the comment leader on every wrapped line |
| `q` | Allow `gq` to format comments at all (without it, `gq` skips lines it thinks are comments) |
| `n` | Recognize numbered lists (per `'formatlistpat'`) — keeps list items as separate paragraphs instead of merging them |
| `o` | Pressing `o`/`O` on a comment line continues the comment leader on the new line |
| `1` | Don't break a line right after a one-letter word — pull it to the next line instead |

Filetype plugins usually set a sensible `'formatoptions'` per language (`c` and `o` on for code with comments, off for plain text). Setting it globally in your vimrc for prose files:

```vim
autocmd FileType markdown,text setlocal formatoptions=tcq textwidth=80
```

### `c` in action: comment leaders survive rewrapping

```
$ printf '// This is a long comment that should wrap and keep the comment leader on\n' > f.txt
$ vim -Es -u NONE -c 'set textwidth=30' -c 'set comments=://' -c 'set formatoptions=croq' -c 'normal! gqq' -c 'wq' f.txt
$ cat f.txt
// This is a long comment that
// should wrap and keep the
// comment leader on
```

Every wrapped line got its own `// ` — this is what makes `gqap` safe to run inside a block comment without leaving later lines un-prefixed. `'comments'` defines what counts as a leader (here, `://` for a `//`-style line comment); `'formatoptions'`'s `c` flag is what tells `gq` to look at it.

### `n` in action: numbered lists don't merge into one paragraph

Without `n`, `gq` treats consecutive non-blank lines as one paragraph — including a numbered list, which it'll happily glue back together into a run-on mess:

```
$ printf '1. First item text that is long enough to wrap across more than a single output line for sure.\n2. Second item text that is also long enough to wrap across more than one line as well.\n' > f.txt
$ vim -Es -u NONE -c 'set textwidth=30' -c 'set formatoptions=tq' -c 'normal! gggqap' -c 'wq' f.txt
$ cat f.txt
1. First item text that is
long enough to wrap across
more than a single output line
for sure.  2. Second item text
that is also long enough to
wrap across more than one line
as well.
```

Item 2 got swallowed into item 1's reflow — `for sure.  2. Second item text` on one line. With `n` added:

```
$ printf '1. First item text that is long enough to wrap across more than a single output line for sure.\n2. Second item text that is also long enough to wrap across more than one line as well.\n' > f.txt
$ vim -Es -u NONE -c 'set textwidth=30' -c 'set formatoptions=tqn' -c 'normal! gggqap' -c 'wq' f.txt
$ cat f.txt
1. First item text that is
   long enough to wrap across
more than a single output line
for sure.
2. Second item text that is
   also long enough to wrap
across more than one line as
well.
```

Item 2 now starts on its own line. This is the flag to add the moment you write Markdown or any numbered-list prose you intend to reflow.

### `1` in action: don't strand a one-letter word

```
$ printf 'go to a store and buy milk\n' > f.txt
$ vim -Es -u NONE -c 'set textwidth=9' -c 'set formatoptions=tq' -c 'normal! gqq' -c 'wq' f.txt
$ cat f.txt
go to a
store and
buy milk
```

Without `1`, the break falls right after the lone `a`. With it:

```
$ printf 'go to a store and buy milk\n' > f.txt
$ vim -Es -u NONE -c 'set textwidth=9' -c 'set formatoptions=tq1' -c 'normal! gqq' -c 'wq' f.txt
$ cat f.txt
go to
a store
and buy
milk
```

`a` moved to the start of the next line instead of ending a line by itself — a small typographic nicety some style guides care about.

### `o` in action: comment leader on a new line

```
$ printf '// a comment\ncode line\n' > f.txt
$ vim -Es -u NONE -c 'set comments=://' -c 'set formatoptions=cro' -c 'normal! ggoNEXT' -c 'wq' f.txt
$ cat f.txt
// a comment
// NEXT
code line
```

`o` on the comment line opened a new line already prefixed with `// ` — without the `o` flag in `'formatoptions'`, the new line would start bare, forcing you to retype the leader by hand every time you comment multiple lines in a row.

---

## Spell checking

Spell checking is built in — no plugin required.

```vim
:set spell
:set spelllang=en_us    " or en_gb, de, fr, etc. — comma-separated for multiple
```

With `'spell'` on, misspelled words get underlined (or highlighted, depending on your color scheme) as you type or move through existing text. Turn it off with `:set nospell`, or scope it to certain filetypes:

```vim
autocmd FileType markdown,gitcommit setlocal spell
```

leaving it off for source code, where `'spell'` would flag every identifier that isn't an English word.

### Navigating errors: `]s` / `[s`

`]s` jumps forward to the next misspelled word; `[s` jumps backward.

```
$ printf 'This is a corect sentence with an eror in it.\n' > f.txt
$ vim -Es -u NONE -c 'set spell spelllang=en' -c 'normal! gg]siX' -c 'wq' f.txt
$ cat f.txt
This is a Xcorect sentence with an eror in it.
```

`]s` from the top of the file landed on `corect`, the first misspelling; the inserted `X` confirms exactly where. Repeated `]s` walks through every flagged word in order, the same way `n` walks search matches.

### Fixing: `z=`, `zg`, `zw`

- **`z=`** — show a numbered list of suggested corrections for the word under the cursor; type the number to accept one, or `<Esc>` to cancel without changing anything.
- **`Nz=`** — same, but auto-accepts suggestion number `N` without showing the list or prompting.

```
$ printf 'teh cat sat\n' > f.txt
$ vim -Es -u NONE -c 'set spell spelllang=en' -c 'normal! gg1z=' -c 'wq' f.txt
$ cat f.txt
Tea cat sat
```

> ⚠️ **Gotcha:** `1z=` takes the *first-ranked* suggestion without asking — and Vim's ranking doesn't always match what you meant. Here it picked `Tea` over the far more likely `the`. `1z=` is a good bet inside a macro or a `:g` sweep over many known typos where you've verified the top suggestion is right, but for a one-off fix, plain `z=` and eyeballing the list is safer.

- **`zg`** — add the word under the cursor to your personal dictionary (the "good words" list), so it's never flagged again. Persists across sessions (written to a spellfile, by default under `~/.vim/spell/`).
- **`zw`** — the opposite: mark the word under the cursor as *always* wrong, even if it's a normal dictionary word.

```
$ printf 'corect\n' > f.txt
$ vim -Es -u NONE -c 'set spell spelllang=en' -c 'normal! ggzg' -c 'q!' f.txt
```

```
$ printf 'corect\n' > f2.txt
$ vim -Es -u NONE -c 'set spell spelllang=en' -c 'normal! gg]s' -c 'normal! ix|' -c 'wq' f2.txt
$ cat f2.txt
x|corect
```

After `zg` added `corect` to the personal dictionary in the first session, a fresh session's `]s` found no misspelling at all — cursor never moved off column 1, confirmed by `x|` landing right at the start rather than on the word. `zw` works the same way in reverse:

```
$ printf 'color\n' > f.txt
$ vim -Es -u NONE -c 'set spell spelllang=en' -c 'normal! ggzw' -c 'q!' f.txt
```

```
$ printf 'color word\n' > f2.txt
$ vim -Es -u NONE -c 'set spell spelllang=en' -c 'normal! gg]s' -c 'normal! ix|' -c 'wq' f2.txt
$ cat f2.txt
x|color word
```

`color` — a perfectly normal word — is now flagged, because `zw` marked it wrong. Handy for enforcing house style (banning a spelling variant your team doesn't use) without touching the underlying dictionary.

> **Coming from a modeless editor:** This is the same feature as "Add to dictionary" in a word processor's spellcheck context menu, minus the mouse — `zg` under the cursor is the keyboard equivalent, and it's genuinely faster once it's muscle memory.

---

## Rules of thumb

- `gq{motion}`/`gqq`/`gqap` reflow to `'textwidth'`; `gw{motion}` does the same but restores the cursor instead of leaving it at the end.
- Set `'textwidth'` explicitly for anything you intend to reflow — `gq` falls back to window width otherwise, which is rarely what you want.
- Add `c` and `o` to `'formatoptions'` for any commented code you write by hand — comment leaders then survive both `gq` rewraps and `o`/`O` new lines.
- Add `n` the moment you write numbered lists you intend to reflow — without it, `gq` merges list items into one paragraph.
- Add `1` if you care about not stranding one-letter words at line ends.
- `set spell spelllang=...` turns on spell checking with no plugin; scope it with `autocmd FileType` rather than leaving it global, since it flags every non-English identifier in source code.
- `]s`/`[s` navigate errors; `z=` shows suggestions, `Nz=` auto-picks suggestion N — but check the list once before trusting `1z=` on real prose.
- `zg` permanently allow-lists a word; `zw` permanently flags one. Both persist across sessions via your spellfile.

---

*Previous: [19 — Diff mode](19-diff-mode.md) · Next: [21 — Vimscript basics](21-vimscript-basics.md)*

*Tier 3 complete.*
