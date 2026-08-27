# 19 — Diff mode

*After this chapter you can review, navigate, and resolve diffs — including three-way git merge conflicts — entirely inside Vim, and you know which direction `do` and `dp` actually move text.*

---

## Starting diff mode

```
$ vimdiff a.txt b.txt
```

or equivalently:

```
$ vim -d a.txt b.txt
```

opens both files in vertical splits with diff mode active. The first file argument lands in the **left** window, the second in the **right** — this ordering is fixed by `vimdiff`/`vim -d` regardless of your `'splitright'` setting, which is what makes it worth using over manually splitting.

You can also turn diff mode on for windows you already have open, which is the route to diffing two buffers that didn't start life as a `vimdiff` invocation:

```vim
:edit a.txt
:diffthis
:vsplit b.txt
:diffthis
```

`:diffoff` turns it off for the current window; `:diffoff!` turns it off everywhere. `:diffthis`/`:diffoff` are also how you add a *third* or *fourth* window to an already-diffing pair — open another split and `:diffthis` it in, which is exactly what the three-way merge setup below does.

---

## Reading the highlighting

Diff mode highlights three things, by default with distinct colors:

- **Changed lines** — present in both files but with different content, highlighted per-line.
- **Added/deleted lines** — a filler block of `-` (or similar) appears in the window *missing* the lines, so both windows stay vertically aligned line-for-line.
- **Changed text within a changed line** — a finer-grained highlight inside the line itself, showing exactly which characters differ, not just that the line differs.

The filler lines are the detail that trips people up coming from a side-by-side GUI diff tool for the first time: they're not blank lines in the file, they're padding so the two windows scroll in lockstep. Don't try to edit them.

`:diffupdate` recomputes the diff — needed if you've made edits and the highlighting looks stale, since Vim doesn't recompute on every keystroke.

---

## Navigating: `]c` and `[c`

`]c` jumps to the start of the next change (hunk); `[c` jumps to the previous one. Both work from either window and keep the other window's cursor in sync since diff-mode windows scroll together (`'scrollbind'` is on automatically).

```
$ printf 'one\ntwo\nthree\nfour\n' > L.txt
$ printf 'one\nTWO\nthree\nfour\n' > R.txt
$ vim -d -Es -N -u NONE L.txt R.txt   # (driven by a script for this example)
```

Run from the left window, `1G]c` lands on line 2 — the one differing line — regardless of how far down the cursor started. With multiple hunks scattered through a file, `]c`/`[c` is the fast way to step through them one at a time without scrolling and eyeballing.

---

## `do` and `dp` — obtain and put

These are the two commands people get backwards, so the mnemonic is worth internalizing precisely:

- **`do`** — **d**iff **o**btain. Pulls the change from the *other* window **into** the current one. Think "obtain a copy of the other side."
- **`dp`** — **d**iff **p**ut. Pushes the current window's version **out to** the other window. Think "put my version over there."

Verified directly — starting from `L.txt` = `two` and `R.txt` = `TWO` on the differing line, cursor in the **left** window (`L.txt`):

```
$ cat L.txt
one
two
three
four
$ cat R.txt
one
TWO
three
four
```

Running `]c` then `do` in the left window:

```vim
]c
do
```

```
$ cat L.txt
one
TWO
three
four
$ cat R.txt
one
TWO
three
four
```

`L.txt` changed to match `R.txt` — `do` pulled the right window's text into the left. Reset and run `dp` instead from the same starting position, same left-window cursor on the same hunk:

```vim
]c
dp
```

```
$ cat L.txt
one
two
three
four
$ cat R.txt
one
two
three
four
```

`L.txt` stayed `two`, but `R.txt` changed to match it — `dp` pushed the left window's text out to the right. Same cursor position, same hunk, opposite direction, opposite command.

> ⚠️ **Gotcha:** It's tempting to read `do`/`dp` as "this side"/"other side" by position (left vs right) rather than by direction (obtain vs put). They're not positional — they're directional relative to the *current* window, whichever one that is. If you're in the right window, `do` pulls from the left into the right; `dp` pushes from the right into the left. Check which window has focus before you press either one.

Neither `do` nor `dp` requires the cursor to be exactly on the first line of the hunk — anywhere inside a changed block works, and with a visual selection spanning multiple hunks, `do`/`dp` apply to every hunk the selection touches.

After either command, run `:diffupdate` if the highlighting doesn't refresh on its own (usually it does automatically).

---

## Three-way merge: resolving a git conflict in Vim

When a git merge conflicts and you run `git mergetool` with vimdiff configured, or you invoke `vim -d` manually on the four files git leaves behind, you get a four-window layout: `LOCAL`, `BASE`, `REMOTE` across the top, and the file with conflict markers (`MERGED`) below, cursor starting in `MERGED`.

`:diffget {bufname}` and `:diffput {bufname}` are the multi-window analogs of `do`/`dp` — instead of "the other window" (ambiguous with three or four windows open), you name the buffer explicitly:

```
$ printf 'one\ntwo\nthree\nfour\nfive\n' > BASE
$ printf 'one\nTWO-LOCAL\nthree\nfour\nfive\n' > LOCAL
$ printf 'one\ntwo\nthree\nFOUR-REMOTE\nfive\n' > REMOTE
$ printf 'one\n<<<<<<< LOCAL\ntwo\n=======\ntwo\n>>>>>>> REMOTE\nthree\nfour\nfive\n' > MERGED
```

From the `MERGED` window, cursor on the conflict hunk (line 2, the `<<<<<<< LOCAL` marker):

```vim
:diffget LOCAL
```

```
$ cat MERGED
one
TWO-LOCAL
three
four
five
```

The entire conflicted region — markers and all — was replaced with `LOCAL`'s version of that hunk. `:diffget REMOTE` instead would have pulled `REMOTE`'s version; `:diffget BASE` would revert to the pre-conflict common ancestor's text. There's no `do`/`dp` shorthand here — with more than two diffed windows Vim can't guess which "other" one you mean, so the named form is mandatory once you're past a two-way diff.

Once every hunk is resolved (no more `]c` targets), `:wqa` writes `MERGED` and closes everything — that's what git is waiting on to consider the conflict resolved.

### Relation to `git mergetool`

`git mergetool` is a wrapper that sets up exactly this four-file, four-window layout and calls whatever diff tool you've configured. Point it at Vim with:

```
$ git config --global merge.tool vimdiff
```

after which `git mergetool` on a conflicted merge opens the `LOCAL`/`BASE`/`REMOTE`/`MERGED` arrangement automatically — everything above is what happens once that window opens; git itself only handles staging the result and cleaning up the temp files after you `:wqa`.

---

## Rules of thumb

- `vimdiff a b` / `vim -d a b` puts the first file left, second right — reliable regardless of `'splitright'`.
- Filler lines (the `-` padding blocks) aren't in the file — they're alignment padding between two diff windows. Don't try to edit them.
- `]c`/`[c` jump between hunks in either diffed window; both windows scroll together.
- `do` = **o**btain — pull the other window's version into the current one. `dp` = **p**ut — push the current window's version to the other one. Both are relative to whichever window has focus, not to "left" or "right."
- With three or more diffed windows (a three-way merge), use `:diffget {bufname}`/`:diffput {bufname}` — `do`/`dp` alone are ambiguous once there's more than one "other" window.
- `:diffupdate` forces a recompute if highlighting looks stale after an edit.
- `git config --global merge.tool vimdiff` wires `git mergetool` to open exactly the LOCAL/BASE/REMOTE/MERGED layout this chapter walks through.

---

*Previous: [18 — Multi-file operations](18-multi-file-operations.md) · Next: [20 — Formatting and spelling](20-formatting-and-spelling.md)*
