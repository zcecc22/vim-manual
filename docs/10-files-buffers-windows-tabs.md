# 10 — Files, buffers, windows, tabs

*After this chapter you know precisely what a buffer, a window, and a tab each are — and why "tabs" in Vim are not what every other editor trained you to expect.*

---

## Buffer, window, tab: the distinction that matters most

Get this wrong and half of Vim's file-handling feels arbitrary. Get it right and none of it does.

- A **buffer** is a file loaded into memory, along with its edit state. Opening a file creates a buffer; the buffer keeps existing (with your changes) whether or not anything is currently displaying it.
- A **window** is a viewport onto a buffer — a rectangle of the screen. Splitting the screen makes more windows; it does not make more buffers.
- A **tab** is a saved *layout of windows*. It is not a file, and it is not a workspace of files the way "tabs" work in every other editor you've used.

The load-bearing fact: **one buffer can be visible in more than one window at once**, and editing it in one window changes it in every window showing it — because there's only ever one copy of that text in memory. Verified:

```
$ printf 'alpha\nbeta\ngamma\n' > f.txt
$ vim -Es -c 'sp' -c 'wincmd j' -c 'normal! ggciwZETA' -c 'wincmd k' -c 'redir! > out.txt' -c 'echo getline(1)' -c 'redir END' -c 'q!' f.txt
$ cat out.txt

ZETA
```

`:sp` split the window in two, both showing `f.txt`. Moving to the *lower* window (`wincmd j`) and changing line 1 to `ZETA` there, then moving back to the *upper* window (`wincmd k`) and asking it for line 1, returns `ZETA` too — the edit happened in the one shared buffer, so both windows show it. (The file on disk is untouched until you `:w` — this is buffer state, not saved state.)

This is the concrete version of what the README promises: a buffer is the *data*; a window is a *view* of that data; a tab is a *layout* of views. Two windows can show the same buffer (as above). Two tabs can also show the same buffer — covered below, with the same kind of proof.

> **Coming from a modeless editor (VS Code, Sublime, etc.):** what that editor calls a "tab" is Vim's *buffer* — an open file, full stop. What Vim calls a "tab" is closer to a saved window layout, e.g. "the split arrangement I use while debugging." Reaching for `:tabnew` every time you want to open a new file, because that's the muscle memory from a modeless editor, works but throws away everything tabs are actually for — you end up with one giant window per tab instead of using splits and buffer-switching, which is the idiomatic way to work across many files in Vim.

---

## Opening, writing, reloading: `:e`, `:e!`, `:w`

```vim
:e path/to/file      " open (edit) a file, creating a new buffer if needed
:e!                  " re-read the current file from disk, discarding unsaved changes
:w                    " write the current buffer to its associated file
:w path/to/file       " write the current buffer's content to a *different* file
```

`:e!` is the escape hatch for "I've made a mess of this buffer and want to throw it away" — it reloads from disk unconditionally.

```
$ printf 'original\n' > f.txt
$ vim -Es -c 'normal! ciwCHANGED' -c 'e!' -c 'redir! > out.txt' -c 'echo getline(1)' -c 'redir END' -c 'q!' f.txt
$ cat out.txt

original
```

The in-memory change to `CHANGED` never got written; `:e!` discarded it and reloaded the still-unmodified file, so line 1 reads `original` again.

`:w path/to/file` writes the buffer's content to a new path but does **not** re-associate the buffer with that new file — it's a "save a copy," not a "save as" or rename:

```
$ printf 'hello\n' > orig.txt
$ vim -Es -c 'w copy.txt' -c 'redir! > out.txt' -c 'echo bufname("%")' -c 'redir END' -c 'q!' orig.txt
$ cat out.txt

orig.txt
$ cat copy.txt
hello
```

`copy.txt` now exists with the buffer's content, but the buffer itself is still named (and will still save by default to) `orig.txt`. If you actually want to rename the buffer going forward, that's `:saveas path/to/file` — a distinct command, not `:w` with an argument.

> ⚠️ **Gotcha:** without `set hidden` ([Ch. 11](11-vimrc-and-options.md)), switching away from a modified buffer with `:e`, `:bn`, or similar fails outright with `E37: No write since last change`. This is by far the most common "Vim won't let me open another file" complaint from new users — the fix is either `set hidden` in your `.vimrc`, or `:w` first, or force it with `!` (`:e!`, `:bn!`) if you specifically want to discard the changes.

---

## Listing and switching buffers

```vim
:ls                   " or :buffers — list every loaded buffer
:bn                    " next buffer in the list (wraps around)
:bp                    " previous buffer in the list
:b {N}                  " switch to buffer number N
:b {name}               " switch to buffer by (partial, unambiguous) name
:bd {name-or-N}          " delete (unload) a buffer from the list entirely
```

```
$ printf 'x\n' > a.txt; printf 'y\n' > b.txt
$ vim -Es -c 'edit a.txt' -c 'edit b.txt' -c 'redir! > out.txt' -c 'ls' -c 'redir END' -c 'q!'
$ cat out.txt

  1 #    "a.txt"                        line 1
  2 %a   "b.txt"                        line 1
```

The flag column: `%` marks the current buffer, `#` marks the *alternate* buffer (the last one you left — the same one `Ctrl-^` toggles back to), `a` marks a buffer that's both loaded and active in a window, and `h` (not shown here) marks a buffer that's loaded but hidden — not currently displayed anywhere.

```
$ printf 'A\n' > A.txt; printf 'B\n' > B.txt; printf 'C\n' > C.txt
$ vim -Es -c 'edit A.txt' -c 'edit B.txt' -c 'edit C.txt' -c 'bn' -c 'redir! > out.txt' -c 'echo bufname("%")' -c 'redir END' -c 'qa!'
$ cat out.txt

A.txt
```

Three buffers opened in order (A, B, C — C is current); `:bn` from the last buffer in the list wraps back around to the first, `A.txt`.

`:bd` is a genuinely different operation from just switching away — it removes the buffer from the list entirely, discarding its undo history and marks:

```
$ vim -Es -c 'edit A.txt' -c 'edit B.txt' -c 'bd A.txt' -c 'redir! > out.txt' -c 'ls' -c 'redir END' -c 'qa!'
$ cat out.txt

  2 %a   "B.txt"                        line 1
```

After `:bd A.txt`, `A.txt` no longer appears in `:ls` at all — not hidden, gone. Use `:bn`/`:bp`/`:b {name}` for "I'm done looking at this for now"; use `:bd` for "I'm done with this buffer, full stop."

---

## Splits: `:sp`, `:vsp`, and `Ctrl-w`

```vim
:sp [file]     " split horizontally (new window above); opens [file] if given, else the current buffer
:vsp [file]    " split vertically (new window beside)
```

```
$ printf 'one\n' > f.txt
$ vim -Es -c 'sp' -c 'vsp' -c 'redir! > out.txt' -c 'echo winnr("$")' -c 'redir END' -c 'qa!' f.txt
$ cat out.txt

3
```

`:sp` then `:vsp` produced three windows total, all showing `f.txt` — remember, a split doesn't create a second buffer, it creates a second *viewport* on the one that already exists.

Once you have more than one window, `Ctrl-w` is the prefix for everything about managing them:

| Keys | Effect |
|---|---|
| `Ctrl-w h`/`j`/`k`/`l` | move focus to the window in that direction |
| `Ctrl-w s` | split horizontally (same as `:sp`) |
| `Ctrl-w v` | split vertically (same as `:vsp`) |
| `Ctrl-w c` | close the current window |
| `Ctrl-w o` | close every window **except** the current one (**o**nly) |
| `Ctrl-w =` | resize all windows to equal width/height |
| `Ctrl-w +` / `-` | grow / shrink the current window's height |
| `Ctrl-w <` / `>` | shrink / grow the current window's width |

`Ctrl-w hjkl` mirrors the motion keys you already have in muscle memory ([Ch. 02](02-basic-motions.md)) — it's directional focus movement, not a separate scheme to learn. `Ctrl-w o` is the fast way out of a tangle of splits you no longer want, short of closing them one at a time with repeated `Ctrl-w c`.

> **Coming from Emacs:** `Ctrl-w` here is Vim's window prefix, playing the same structural role as `C-x` followed by a window letter (`C-x 2`, `C-x 3`, `C-x o`) — a chord prefix rather than a mode, but organizing the same set of operations (split, close, focus-move, resize).

---

## Tabs: a layout, not a file

```vim
:tabnew [file]   " open a new tab, optionally with [file]
gt                " go to the next tab
gT                " go to the previous tab
:tabonly          " close every tab except the current one
```

The point worth internalizing: a tab holds a window layout, and that layout's windows point at buffers — the same way any window does. Nothing stops two different tabs from showing the same buffer, each in its own layout:

```
$ printf 'shared\n' > f.txt
$ vim -Es -c 'tabnew' -c 'edit f.txt' -c 'tabnew' -c 'edit f.txt' -c 'normal! ggciwCHANGED' -c 'tabprevious' -c 'redir! > out.txt' -c 'echo getline(1)' -c 'redir END' -c 'qa!'
$ cat out.txt

CHANGED
```

Both new tabs opened the same `f.txt` buffer. Changing line 1 to `CHANGED` in the second tab, then switching back to the first tab and reading line 1 there, returns `CHANGED` too — same buffer, same edit, two entirely separate tab layouts. This is exactly the buffer/window sharing from the top of this chapter, just one layer up: a tab is not "a file," it's a workspace arrangement that happens to be looking at some set of buffers, and those buffers are shared session-wide regardless of which tab (or window) is looking at them.

```
$ vim -Es -c 'tabnew' -c 'tabnew' -c 'redir! > out1.txt' -c 'echo tabpagenr("$")' -c 'redir END' -c 'tabonly' -c 'redir! > out2.txt' -c 'echo tabpagenr("$")' -c 'redir END' -c 'qa!'
$ cat out1.txt out2.txt

3

1
```

Three tabs existed; `:tabonly` collapsed the session down to just the current one — the layout equivalent of `Ctrl-w o` for windows.

> **Coming from a modeless editor (VS Code, Sublime, etc.):** resist the urge to open one tab per file. That's using a layout mechanism as a file-switcher, and it works, but it throws away what tabs are for — one tab holding your three-way diff layout, another holding your test-runner-plus-source split, switched between with `gt`/`gT`, while individual files inside each are reached with `:b {name}` or `Ctrl-w` motions. Tabs organize *arrangements you want to jump between*; buffers are how you get to specific files within whichever arrangement you're currently in.

---

## Rules of thumb

- Buffer = data in memory. Window = a viewport on a buffer. Tab = a saved layout of windows. Keep those three nouns straight and the rest of this chapter is just syntax.
- Two windows (or two tabs) can show the same buffer at once — an edit in one appears in the other immediately, because there's only one copy of the text.
- `set hidden` before you need it — without it, switching away from a modified buffer fails with `E37` the moment you try.
- `:bd` removes a buffer from the list entirely; `:bn`/`:bp`/`:b {name}` just move your view of the list around.
- `:w {file}` saves a copy without renaming the buffer; `:saveas {file}` is the actual "save as."
- `Ctrl-w hjkl` for focus, `Ctrl-w o` to collapse a tangle of splits back to one — both mirror commands you already know.
- Don't use tabs as a file switcher. Use buffers and splits for files; use tabs for whole layouts you want to jump between with `gt`/`gT`.

---

*Previous: [09 — Substitution and command-line mode](09-substitution-and-command-line-mode.md) · Next: [11 — .vimrc and options](11-vimrc-and-options.md)*

*Tier 1 complete.*
