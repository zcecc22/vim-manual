# 18 — Multi-file operations

*After this chapter you can find-and-replace across a whole project from inside Vim, without leaving to a shell script or an IDE-wide search-and-replace panel.*

---

## Two different lists, two different jobs

Vim has two mechanisms for "do something across many files," and conflating them is the most common source of confusion:

- **The arglist** (`:args`) — a list of files *you* chose, usually the whole set you're working on. You iterate it with `:argdo`.
- **The quickfix list** (`:copen`) — a list of *locations* (file + line + column) produced by a tool: `:grep`, `:vimgrep`, `:make`, a linter. You iterate it with `:cdo`.

The arglist answers "run this on every file in my project." The quickfix list answers "run this on every place that matched." They're often used together — populate the quickfix list with a search, then act on it — but they are genuinely different data structures with different navigation commands, and mixing up `:argdo` with `:cdo` when you meant the other is a common mistake.

---

## The arglist: `:args`, `:next`/`:prev`, `:argdo`

```vim
:args *.go
:args a.txt b.txt c.txt
:args           " no args: show the current list, with [current file] bracketed
```

`:args` with a glob or explicit list *replaces* the current arglist. Navigate it with:

```vim
:next   " or :n  — advance to the next file in the arglist
:prev   " or :N  — back to the previous
:first
:last
```

These are unrelated to `:bnext`/`:bprev` ([Ch. 10](10-files-buffers-windows-tabs.md)) — the arglist is a separate, ordered, user-defined subset, not "every open buffer."

### `:argdo` — run a command on every file in the arglist

```vim
:argdo %s/foo/bar/ge | update
```

This opens each file in the arglist in turn, runs `%s/foo/bar/ge` (the `e` flag suppresses "pattern not found" errors on files with no match — without it, `:argdo` aborts on the first file that doesn't match), then `update` (write only if the buffer was actually modified).

```
$ printf 'foo bar\nfoo baz\n' > a.txt
$ printf 'foo qux\nnothing here\n' > b.txt
$ printf 'no match\nfoo again\n' > c.txt
$ vim -Es -u NONE -c 'args a.txt b.txt c.txt' -c 'argdo %s/foo/FOO/ge | update' -c 'qa'
$ cat a.txt b.txt c.txt
FOO bar
FOO baz
FOO qux
nothing here
no match
FOO again
```

All three files updated in one command, including `c.txt` which needed the `e` flag since `foo` isn't the first thing matched trivially — and `b.txt`, which has only one match, still worked because of `ge`.

> ⚠️ **Gotcha:** Without `| update` (or `set hidden`), `:argdo` can fail partway through with `E37: No write since last change` the moment it tries to move to the next file while the current one still has unsaved edits. Chaining `| update` writes each buffer *before* `:argdo` advances, sidestepping the problem entirely — it's the more reliable fix, since it doesn't depend on a global option being set. `set hidden` (letting Vim hide modified buffers without complaint — [Ch. 11](11-vimrc-and-options.md)) also fixes it, but chaining `update` works regardless of that setting.

---

## `:bufdo` — same idea, over buffers instead of the arglist

```vim
:bufdo %s/TODO/DONE/ge | update
```

`:bufdo` iterates every listed buffer (`:ls` — see [Ch. 10](10-files-buffers-windows-tabs.md)), not just the arglist. In practice these often overlap (opening files puts them in both), but they diverge the moment you've closed something from the arglist without deleting the buffer, or vice versa. Same `E37` gotcha applies — chain `| update`.

---

## The quickfix list vs the location list

The **quickfix list** is a single, global list — one per Vim session (well, one per tab page, technically, but treat it as global). The **location list** is the same idea, scoped to a single **window** instead — every window can have its own. Everything about their navigation commands mirrors each other with a `c`→`l` prefix swap:

| Quickfix (global) | Location list (window-local) | Does |
|---|---|---|
| `:copen` / `:cclose` | `:lopen` / `:lclose` | open/close the list window |
| `:cnext` / `:cprev` | `:lnext` / `:lprev` | move to next/previous entry |
| `:cfirst` / `:clast` | `:lfirst` / `:llast` | jump to first/last entry |
| `:cc N` | `:ll N` | jump to entry number N |
| `:cdo {cmd}` | `:ldo {cmd}` | run `{cmd}` at every entry |
| `:cfdo {cmd}` | `:lfdo {cmd}` | run `{cmd}` once per *file*, not per entry |
| `:grep` / `:vimgrep` | `:lgrep` / `:lvimgrep` | populate the list by searching |

Reach for the location list when you want per-window results that don't stomp on each other — e.g. a linter's output in one window's location list while the quickfix list still holds your last project-wide grep. Reach for the quickfix list for anything you think of as "the" current search results, since it's what `:grep`/`:make` populate by default and what most plugins assume.

---

## `:vimgrep` and `:grep`

**`:vimgrep`** searches using Vim's own regex engine ([Ch. 16](16-regular-expressions-in-vim.md)) and populates the quickfix list with file, line, and *column*:

```
$ vim -Es -u NONE -c 'vimgrep /foo/gj *.txt' -c 'clist' -c 'qa'
 1 a.txt:1 col 1-4: foo bar
 2 a.txt:2 col 1-4: foo baz
 3 b.txt:1 col 1-4: foo qux
```

The `g` flag matches every occurrence per line (not just the first); the `j` flag stops it from jumping to the first match immediately, which is usually what you want when you're about to iterate the whole list rather than look at one hit. `:vimgrepadd` does the same thing but *appends* to the existing quickfix list instead of replacing it — useful for building up results from several searches before acting on the combined set.

**`:grep`** shells out to an external program (`'grepprg'`, default `grep -n $* /dev/null` on Unix) and parses its output into the quickfix list:

```
$ vim -Es -u NONE -c 'silent grep! foo *.txt' -c 'clist' -c 'qa'
 1 a.txt:1: foo bar
 2 a.txt:2: foo baz
 3 b.txt:1: foo qux
```

No column info — external grep's output format doesn't carry it. `:grep` is faster on large trees since it delegates to a compiled tool instead of Vim's own regex engine walking every buffer, and it respects whatever ignore rules the external tool has.

### Point `'grepprg'` at ripgrep

The default `grep` invocation is slow and doesn't respect `.gitignore`. Point it at ripgrep instead:

```vim
if executable('rg')
  set grepprg=rg\ --vimgrep\ --no-heading\ --smart-case
  set grepformat=%f:%l:%c:%m
endif
```

`--vimgrep` makes ripgrep emit `file:line:col:match` — exactly the format `'grepformat'` above expects — and `--no-heading` keeps output one match per line instead of grouped under filename headers that would confuse the parser. With this set, `:grep` becomes "ripgrep, but the results land in Vim's quickfix list and every quickfix navigation command works on them." This is Tier 2 vimrc territory ([Ch. 11](11-vimrc-and-options.md)) but belongs conceptually right here.

---

## `:cdo` — act on every quickfix entry

`:cdo {cmd}` visits every entry in the quickfix list, running `{cmd}` at each one. This is the natural finish to a `:vimgrep`/`:grep` search: find the matches, then edit at each of them.

```
$ vim -Es -u NONE -c 'set hidden' -c 'vimgrep /foo/gj *.txt' -c 'cdo s/foo/FOO/g | update' -c 'qa'
$ cat a.txt b.txt c.txt
FOO bar
FOO baz
FOO qux
nothing here
no match
FOO again
```

Same `| update`-chaining or `set hidden` requirement as `:argdo` applies here, for the same reason — `:cdo` needs to switch buffers between entries, and a modified, unsaved buffer blocks that switch. `:cfdo` is the file-granularity sibling: it runs the command once per *file* represented in the quickfix list rather than once per match, which matters when `:vimgrep`'s `g` flag put multiple entries in the same file — `:cdo %s/foo/bar/g` would redundantly re-run the substitution once per match found, while `:cfdo %s/foo/bar/g` runs it exactly once per file.

---

## Worked example: project-wide rename

Two equally valid routes to "rename `foo` to `bar` everywhere it appears in `*.go`," depending on whether you already know the file set:

**Arglist route**, when you know which files:

```vim
:args **/*.go
:argdo %s/\<foo\>/bar/ge | update
```

**Quickfix route**, when you want to see the matches first (or the set of files isn't obvious in advance):

```vim
:vimgrep /\<foo\>/gj **/*.go
:copen              " eyeball the hits, delete lines for ones you don't want touched
:cdo s/\<foo\>/bar/g | update
```

The quickfix route's advantage is that `:copen` gives you a real editable buffer of matches — deleting a line from the quickfix window removes that entry from the list, so you can prune false positives before running `:cdo`. That review step is the reason to prefer it over `:argdo` even when you already know the file set.

---

## Rules of thumb

- Arglist (`:args`/`:argdo`) is a list of *files you chose*; quickfix (`:vimgrep`/`:cdo`) is a list of *matches a search produced*. Don't reach for one when you mean the other.
- Always chain `| update` (or set `'hidden'`) on `:argdo`/`:bufdo`/`:cdo`/`:ldo` — without it, the command aborts with `E37` the moment it tries to leave a modified buffer.
- `:vimgrep` gives you column info and uses Vim's regex; `:grep` is faster and uses an external tool's regex and ignore rules.
- Point `'grepprg'` at ripgrep with `--vimgrep` for a `.gitignore`-aware, fast `:grep`.
- Location list (`l`-prefixed commands) is window-local — use it when results shouldn't collide with the global quickfix list.
- `:cdo` runs a command per *match*; `:cfdo` runs it per *file* — pick `:cfdo` when a per-match command would just repeat itself pointlessly within one file.
- `:copen` before `:cdo` lets you delete unwanted entries from the quickfix window first — a real review step, not just a preview.

---

*Previous: [17 — Advanced text objects and motions](17-advanced-text-objects-and-motions.md) · Next: [19 — Diff mode](19-diff-mode.md)*
