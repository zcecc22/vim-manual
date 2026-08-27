# 14 — Folding

*After this chapter you can collapse and navigate folds by hand or automatically, and judge when folding is actually worth configuring for a given file.*

---

## What a fold is

A **fold** is a range of lines collapsed into a single displayed line. The buffer's actual content is unchanged — folding is purely a *display* feature, like collapsing a region in an IDE. Motions, search, and substitution still see every line underneath a closed fold unless you explicitly restrict them.

> **Coming from a modeless editor (VS Code, Sublime, etc.):** IDE code folding is usually automatic and syntax-driven, with no equivalent of Vim's manual mode. Vim supports both — and, unlike most IDEs, folding is a first-class navigable structure with its own motions (`zj`, `zk`, below), not just a fold/unfold toggle in the gutter.

---

## Fold methods

`'foldmethod'` controls how Vim decides where folds go:

| Method | How folds are determined |
|---|---|
| `manual` | You create them explicitly with `zf{motion}` (default) |
| `indent` | Lines are grouped by indentation depth |
| `syntax` | Folds follow the syntax highlighting definition for the filetype |
| `expr` | A Vimscript expression (`'foldexpr'`) computes the fold level of each line |
| `marker` | Folds are delimited by literal text markers in the file (`{{{`/`}}}` by default) |
| `diff` | Set automatically in diff mode ([Ch. 19](19-diff-mode.md)) — folds unchanged regions |

```vim
set foldmethod=indent
```

**`manual`** is the default and the one you'll reach for interactively — create a fold over exactly the lines you want, right now, with no configuration.

**`indent`** groups by leading-whitespace depth relative to `'shiftwidth'`. Verified against a small Python snippet: a `def` line at indent 0 has fold level 0; the two body lines indented one `shiftwidth` deeper have fold level 1; a top-level line after the function drops back to 0. Works reasonably for consistently-indented code (Python especially) with zero configuration, but breaks down on files that mix indentation for reasons unrelated to logical nesting (continuation lines, deeply nested JSON).

**`syntax`** relies on the filetype's syntax file defining fold regions — works well where the syntax file bothers to define them (many do, for things like function bodies or comment blocks), does nothing where it doesn't.

**`expr`** is the escape hatch when neither built-in method fits — you write a function returning a fold level per line. This is Tier 4 territory ([Ch. 22](22-vimscript-in-practice.md)); most people never need it.

**`marker`** looks for literal `{{{`/`}}}` pairs (configurable via `'foldmarker'`) in the text itself — most useful in files *about* structure rather than code: a long `.vimrc`, notes, a README with major sections. Verified: a buffer with `" {{{` on one line and `" }}}` five lines later folds exactly that span, closed by default.

```vim
" {{{ Section one
these lines are inside the fold
}}}
```

`'foldmethod'` is typically set per-filetype (via `FileType` autocommand or `ftplugin`, [Ch. 13](13-autocommands.md)) rather than globally — `syntax` or `indent` for code, `marker` for your own config files.

---

## Creating, opening, and closing folds

| Command | Effect |
|---|---|
| `zf{motion}` | Create a fold over `{motion}`'s range (manual method only) |
| `zf{count}j`/`zfip`, etc. | Same, with any motion or text object |
| `zo` | Open the fold under the cursor |
| `zc` | Close the fold under the cursor |
| `za` | Toggle the fold under the cursor |
| `zO`/`zC`/`zA` | Same, but recursively through nested folds |
| `zd` | Delete the fold under the cursor (manual method) |
| `zE` | Delete all folds in the buffer |

```vim
zf3j        " fold this line plus the next 3
zfip        " fold the current paragraph
```

A freshly created fold is **closed by default**, immediately — you don't create it and then close it separately. Verified: `zf3j` over a 5-line buffer starting at line 1 leaves `foldclosed(1)` reporting the fold is closed, spanning lines 1–4.

`za`/`zo`/`zc` act on **the fold under the cursor**, not a range — position the cursor anywhere inside a fold (open or closed) and it applies. Verified: `zo` on a closed fold opens it (`foldclosed()` then reports "not closed"); `zc` immediately after re-closes it.

---

## Fold-level commands: `zR`, `zM`

These act on the *entire buffer* at once, not just the fold under the cursor:

```vim
zR      " open all folds (Reduce fold level to 0 — nothing stays closed)
zM      " close all folds (Maximum fold level — everything closes)
```

Verified against a buffer with two separate manual folds: `zR` opens both simultaneously; `zM` closes both again. This pair is the practical "get me out of fold hell" — when you've opened and closed things piecemeal and lost track of state, `zM` resets to fully collapsed and `zR` to fully expanded.

`zm`/`zr` (lowercase) do the same thing incrementally, one fold-level at a time, useful with `'foldlevel'` — see below.

---

## Moving between folds: `zj`, `zk`

```vim
zj      " move to the start of the next fold
zk      " move to the end of the previous fold
```

These move the cursor by *fold*, not by line — useful once a file has enough closed folds that scrolling line-by-line to find the next collapsed section is tedious. Verified: with two closed folds at lines 1–3 and 5–7, `zj` from inside the first jumps directly to line 5 (the start of the second). Note it moves to the *next* fold's start, not simply "down one fold" — from a cursor already sitting on a fold's start line, `zj` looks past it for the next one.

---

## `'foldlevel'` and `'foldenable'`

`'foldlevel'` sets **how many levels of nesting stay open** when a file is loaded or folds are recomputed — `0` means everything starts fully collapsed, a high number (`99` is a common idiom) means everything starts fully expanded, since no real file nests folds that deep.

```vim
set foldlevel=99    " open by default; still foldable, just not pre-collapsed
```

`'foldenable'` is the master on/off switch — `nofoldenable` (or `zn`) disables fold display entirely without discarding the folds themselves; `zN` (or `set foldenable`) turns display back on with everything exactly as it was. `zi` toggles `'foldenable'`.

The common complaint "every file I open is fully collapsed and I have to `zR` every time" is almost always `'foldlevel'` set to `0` somewhere (often a plugin default) — `set foldlevel=99` in `.vimrc` is the standard fix.

---

## When folding is actually worth it

Be honest about this: folding is one of the most *configured-and-never-used* features in Vim. Setting `foldmethod=syntax` and moving on is easy; building the habit of reaching for `zo`/`zc`/`zj`/`zk` while actually editing is a separate, harder thing that most people skip.

It earns its keep specifically when:

- **Navigating a large, unfamiliar file** — collapse everything (`zM`) to see top-level structure, then open (`zo`) only the parts you're working in.
- **A long config or notes file with real sections** — `marker` folding on a 2,000-line `.vimrc` or a structured Markdown document makes jumping between sections fast.
- **Reviewing a diff** — diff mode's automatic folding of unchanged regions ([Ch. 19](19-diff-mode.md)) is the single most consistently useful application of folding in this whole chapter.

It's usually *not* worth configuring for:

- **Small-to-medium files you already know** — the overhead of managing fold state exceeds the benefit; plain scrolling and search (`/`, [Ch. 06](06-search.md)) are just as fast.
- **As a substitute for actual code organization** — collapsing a 400-line function to make it feel manageable treats a symptom, not the problem.

If you're not sure whether folding will earn a place in your workflow, don't front-load configuring `'foldmethod'` for every filetype. Start with `manual` (the default, zero config) for the rare cases you want a temporary fold, and only invest in `indent`/`syntax` per-filetype once you notice yourself wanting it.

---

## Rules of thumb

- Folding hides lines from view only — every other command still operates on the real content underneath.
- `manual` needs no setup; reach for it for one-off collapses.
- `indent` and `syntax` are per-filetype defaults worth setting once you know you want folding for that filetype — not globally by default.
- A fold closes itself the moment it's created; `zo`/`zc`/`za` act on whatever fold the cursor is inside.
- `zR`/`zM` are the whole-buffer reset — reach for them when fold state feels tangled.
- `set foldlevel=99` if "every file opens fully collapsed" bothers you; it keeps folding available without pre-collapsing.
- Don't configure folding you won't actually use — it's the classic "set once, never touch again" Vim feature.

---

*Previous: [13 — Autocommands](13-autocommands.md) · Next: [15 — Macros](15-macros.md)*
