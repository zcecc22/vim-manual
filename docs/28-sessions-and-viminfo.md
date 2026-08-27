# 28 — Sessions and viminfo

*After this chapter you can save and restore an entire editing layout, and you know what Vim remembers automatically between runs even when you never asked it to.*

---

## Two different kinds of memory

Vim has two unrelated persistence mechanisms that are easy to conflate:

- **A session** (`:mksession`) is a snapshot of *one editing layout* — which files were open, in which windows, in which tabs, with which folds — that you explicitly save to a file and explicitly load later.
- **viminfo** (the `~/.viminfo` file, controlled by the `'viminfo'` option) is Vim's *always-on* memory across every invocation — marks, registers, command history, search history, and a list of recently edited files — written automatically on quit, with no file name to remember.

You reach for a session when you want to return to a specific *project layout* — "reopen these six files in these three splits across two tabs, exactly as I left them." You get viminfo for free, all the time, whether you think about it or not.

## What `:mksession` captures

```vim
:mksession! ~/project.vim
```

The `!` overwrites an existing file without prompting — worth defaulting to once you're re-saving the same session repeatedly. Here's a real session file, generated from a layout with two tabs (one holding a vertical split), then trimmed to the parts worth reading:

```vim
let SessionLoad = 1
if &cp | set nocp | endif
...
cd /tmp/sesstest
...
badd +0 a.txt
badd +0 b.txt
argglobal
%argdel
set stal=2
tabnew +setlocal\ bufhidden=wipe
tabrewind
edit b.txt
...
wincmd _ | wincmd |
split
1wincmd k
wincmd w
...
exe '1resize ' . ((&lines * 11 + 12) / 24)
exe '2resize ' . ((&lines * 10 + 12) / 24)
...
setlocal fdm=manual
setlocal fdl=0
...
keepjumps exe s:l
normal! zt
keepjumps 3
normal! 0
...
tabnext 2
...
doautoall SessionLoadPost
unlet SessionLoad
```

A session file is not a data format — it's a **generated Vimscript program** that recreates the layout by issuing the same commands you'd type by hand: `cd`, `edit`, `split`, `wincmd`, resize math based on `&lines` so it adapts to your current terminal size, per-window fold settings, and cursor position (`keepjumps exe s:l` / `normal! zt`). That's why sourcing it (rather than parsing it as data) is the only way to restore it, and why hand-editing one is reasonable — it's just code.

What actually gets captured, gated by `'sessionoptions'` (default includes most of these):

| Captured | Not captured |
|---|---|
| Open buffers, windows, tabs, and their arrangement | Undo history (unless `viewoptions` also includes `unix`/is layered via `:mkview` — see below) |
| Working directory (`cd`) | Unsaved buffer *contents* — a session restores which files were open, not in-memory edits |
| Window sizes, relative to current terminal size | Marks and registers (that's viminfo's job, not the session's) |
| Folds (with `folds` in `'sessionoptions'`) | Plugin-managed state unless the plugin hooks session save/restore itself |
| Cursor position per window | Command-line/search history |

> ⚠️ **Gotcha:** a session remembers *which files were open*, not their unsaved contents. If you `:mksession` with a modified-but-unwritten buffer, restoring the session gives you the file as it is on disk, not as it was in the editor. Write your buffers before you trust a session to preserve your work.

## Restoring a session

Two equivalent ways in:

```
$ vim -S ~/project.vim
```

```vim
:source ~/project.vim
```

`-S` is shorthand for "start Vim, then `:source` this file" — useful for a shell alias or a project-specific launcher (`vim -S .session.vim` as your "resume this project" command). `:source` from inside a running Vim is what you want when you're already editing and remember you meant to restore a layout instead.

Sourcing a session into a Vim that already has buffers open will fold your current state into the restored one in ways that are rarely what you want — `silent only` and `silent tabonly` near the top of the generated script close down existing windows/tabs first, but stray buffers can linger. Prefer starting fresh with `-S` unless you specifically want to merge.

## `'sessionoptions'` in practice

```vim
:set sessionoptions?
```

The default is a reasonable superset (`blank,curdir,folds,help,tabpages,winsize,terminal` on Vim 9.x). The flags worth knowing you can drop:

- `curdir` — includes the working directory. Drop it (or use `sesdir` instead — save the session's own directory as cwd) if you move projects around and don't want a stale absolute path baked in.
- `folds` — worth keeping; without it, every fold you'd set up manually re-collapses to whatever `'foldmethod'` computes fresh, losing manually created (`zf`) folds entirely ([Ch. 14](14-folding.md)).
- `buffers` — includes buffers that aren't in any window (background/hidden buffers). Off by default; turn it on if you routinely have more open files than visible splits and want them all back.

Set it once, in your vimrc, before you ever run `:mksession` — it's read at save time, not restore time, so a session file already encodes whichever options were active when you wrote it.

## viminfo: memory without a session

Separately from sessions, Vim writes `~/.viminfo` on every clean exit (the option is spelled `'viminfo'`; Neovim renamed the equivalent to `shada`, but this book is vanilla Vim, where it's still viminfo). No `:mksession` required — this happens automatically, controlled by:

```vim
:set viminfo?
```

A typical value: `!,'100,<50,s10,h` — read as: `!` save global uppercase-named variables, `'100` remember marks for the last 100 files, `<50` cap how many lines per register get saved, `s10` skip registers larger than 10KB, `h` don't restore `'hlsearch'` state on start. You rarely need to hand-tune this; the defaults are sane. It's worth knowing the syntax exists so a `'viminfo'` line you inherit in someone else's vimrc isn't opaque.

Here's a real (trimmed) viminfo file, generated from a session where a mark was set, a register was populated, and a search was run:

```
# This viminfo file was generated by Vim 9.1.
*encoding=utf-8

# Last Search Pattern:
~MSle0~/gamma

# Registers:
"a	CHAR	0
	hello from register a
|3,0,10,0,1,0,1787778655,"hello from register a"

# File marks:
'0  3  0  /tmp/sesstest/b.txt
|4,48,3,0,1787778656,"/tmp/sesstest/b.txt"

# Jumplist (newest first):
-'  3  0  /tmp/sesstest/b.txt
|4,39,3,0,1787778656,"/tmp/sesstest/b.txt"
```

The `|N,...` lines are the actual binary-ish encoded records; the plain-text lines above each one are a human-readable comment restating the same information — that pairing is why the file says "you may edit it if you're careful" at the top.

## What viminfo persists across restarts

- **Marks** — specifically the numbered file marks (`'0` through `'9`, most-recently-edited files) and any lowercase marks you set, keyed per file. [Ch. 08](08-marks-and-jumps.md) covers marks in depth; viminfo is *why* `` `0 `` (jump to where you were when you last exited) works at all.
- **Registers** — named registers (`"a` through `"z`) survive a restart, verified above: a register set with `:let @a = '...'` in one Vim process was still populated with the same content when a fresh process read the same viminfo file.
- **Command-line and search history** — what you typed after `:` and `/`, recoverable with the up-arrow in cmdline mode in the *next* session, not just the current one.
- **The oldfiles list** — every file path Vim has had open recently, independent of whether that file's buffer is still around.

Registers, in particular, is the one people don't expect: kill a Vim process, start a new one against the same viminfo, and `"ap` still pastes whatever you last put in register `a`, even though nothing about that feels like it should have been "saved."

## `:oldfiles` and reopening recent files

```vim
:oldfiles
```

Lists every path Vim remembers editing, most recent first — sourced from viminfo, so it persists across restarts (verified: a file opened in one Vim process appeared in `v:oldfiles` in the next process reading the same viminfo file). Two ways to act on it:

```vim
:e #<3
```

Reopen the 3rd entry from `:oldfiles`'s numbered listing (`#<N` is the oldfiles equivalent of the argument-list `#N` idiom).

```
Ctrl-o
```

At the *startup* "no file" screen (Vim opened with no arguments), `Ctrl-o` opens a picker over the oldfiles list directly — the fastest "what was I just working on" recovery path, faster than typing `:oldfiles` and then `:e #<N>` by hand.

`v:oldfiles` is also a plain Vimscript list, so it's scriptable: `:echo v:oldfiles` dumps it as-is, and it's the data source most "recent files" plugins build their fuzzy-picker UI on top of instead of reinventing.

---

## Rules of thumb

- Sessions and viminfo are unrelated: sessions are explicit and named, viminfo is automatic and file-less.
- Write your buffers before `:mksession` — a session restores which files were open, not unsaved edits.
- `vim -S file.vim` to restore from a shell; `:source file.vim` to restore mid-session.
- Keep `folds` in `'sessionoptions'` if you rely on manually created folds — otherwise they silently vanish on restore.
- Registers, marks, and search/command history persist across restarts via viminfo whether you think about it or not.
- `Ctrl-o` at Vim's empty startup screen is the fastest way into your recent-files list.
- A `.viminfo` file is safe to read or hand-edit — it's mostly self-documenting text, not an opaque binary blob.

---

*Previous: [27 — Advanced regex and substitution](27-advanced-regex-and-substitution.md) · Next: [29 — Digraphs and encoding](29-digraphs-and-encoding.md)*
