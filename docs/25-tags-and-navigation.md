# 25 — Tags and navigation

*After this chapter you can jump to any function or variable's definition across a whole project, get back to where you were, and resolve the ambiguous cases — all without a language server.*

---

## Generating tags with `ctags`

Vim doesn't generate tags itself — a separate program reads your source tree and writes a `tags` file describing where every identifier is defined. The de facto standard is **Universal Ctags** (usually installed as `ctags`; some distros ship the older Exuberant Ctags under the same name). Run it from the root of a project:

```
$ ctags -R .
```

`-R` recurses into subdirectories. The result is a plain-text `tags` file in the current directory — one line per identifier, giving its name, the file it's defined in, and a search pattern (or line number) to find it. The format itself is simple enough to read by eye:

```
widget	lib.txt	/^widget/
```

That's tag name, filename, then an ex-style search pattern to locate the exact line — tab-separated. (Shown here as a hand-written, three-field illustration of the format, not `ctags` output — `ctags` itself wasn't available to run for this chapter, but the file it produces is exactly this shape, just generated automatically and typically including extra fields like `kind` after a `;"`.) Regenerating tags is a one-shot command you re-run after a meaningful amount of code changes — either by hand, from a build script, or via a plugin that reruns `ctags` on save; Vim has no opinion on how often you regenerate, only on how it reads the result.

---

## The `'tags'` option: how Vim finds the tags file

`'tags'` tells Vim where to look. The default:

```
./tags,./TAGS,tags,TAGS
```

Verified on this build. Read left to right: look for `tags` (or `TAGS`) relative to the current file's directory, then relative to Vim's current working directory. Notably, **the default does not search upward through parent directories** — if you run `ctags -R .` at your project root but open a file three directories deep, the plain default won't find it.

Adding a trailing `;` to an entry turns on upward search — Vim walks up through parent directories until it finds a match (or hits the filesystem root):

```vim
:set tags=./tags;
```

Verified: with a `tags` file two directories above the file being edited, and `'tags'` set to `./tags;`, `Ctrl-]` on a tag correctly located and jumped to the definition — the plain default (no `;`) fails on the identical layout with `E433: No tags file`. This is the setting to reach for in any project where you edit files at varying depths but generate one `tags` file at the root — which is the common case — so it's worth putting `set tags=./tags;` in your `.vimrc` rather than relying on the stock default.

---

## Jumping to a definition: `Ctrl-]`

With the cursor on (or before) an identifier, `Ctrl-]` jumps straight to its definition, using whichever tags file `'tags'` resolved. Verified: cursor on `widget` in a call site, `Ctrl-]` jumps to the exact line `widget`'s tags entry points at, in the file the tags entry names — a cross-file jump in one keystroke, no fuzzy searching, no grep.

`Ctrl-]` works from Normal mode on the word under the cursor; `:tag {name}` is the Ex-command equivalent when you want to jump to a name that isn't sitting under your cursor right now — useful from the command line when you already know what you're looking for by name.

> **Coming from a modeless editor:** this is the same feature as "Go to Definition" — the difference is that it's driven entirely by a static tags file that you (or your build) regenerate periodically, not by a language server maintaining a live model of your code. Faster and dependency-free; also means it can point at a stale location if the file changed since the last `ctags -R .` and the line numbers shifted.

---

## The tag stack: `Ctrl-t` and `:tags`

Every `Ctrl-]` push the location you jumped *from* onto a stack, so you can chain jumps (definition, into another definition it calls, and so on) and unwind them in order. `Ctrl-t` pops one level — back to exactly where you were before the last jump, cursor position included.

Verified end to end: cursor on line 2 of `main.txt` (a call site for `widget`), `Ctrl-]` jumps to `lib.txt` line 2 (widget's definition); `Ctrl-t` immediately after returns to `main.txt` line 2 — the exact file and line the jump started from.

`:tags` shows the stack itself without jumping anywhere, which is useful when you've chained several jumps deep and want to see how you got there before deciding how far to pop back:

```
  # TO tag         FROM line  in file/text
  1  1 widget              2  main.txt
>
```

The `>` marks your current position in the stack. Each additional `Ctrl-]` from a new location adds another row; `Ctrl-t` (or `:pop`) walks back up one row at a time.

---

## Ambiguous tags: `g]` and `:tselect`

Some identifiers legitimately have more than one tags entry — an overloaded name, a method defined similarly in multiple types, or just two unrelated things that happen to share a name. Plain `Ctrl-]` jumps to the *first* match in that case, silently, which is occasionally exactly wrong. `g]` is the version that shows you the choice instead of guessing:

```vim
g]
```

is Normal-mode shorthand for `:tselect` on the word under the cursor. Verified: with two tags entries both named `gadget`, `:tselect gadget` (equivalently, `g]` on that word) produces a numbered list instead of jumping immediately:

```
  # pri kind tag               file
  1 F        gadget            lib.txt
               gadget
  2 F        gadget            lib.txt
               another gadget
Type number and <Enter> (q or empty cancels):
```

Type the number of the match you actually want, or `q` to cancel. Reach for `g]` by habit on any name common enough that you're not fully confident it's unique in the project — `init`, `run`, `Config` — rather than discovering after the fact that `Ctrl-]` took you to the wrong one of several candidates.

---

## `cscope`, briefly

For C and C++ codebases specifically, `cscope` goes further than `ctags`-based tags: beyond "where is this defined," it answers "where is this *called from*," "what does this function call," and "where is this text used," building a proper cross-reference database rather than a flat definition list. Vim has built-in `cscope` support (`+cscope`, present on this build) via `:cs add`, `:cs find`, and a set of `Ctrl-]`-adjacent mappings people conventionally set up themselves — but it's a genuinely deeper tool with its own database format and command set, oriented specifically at C-family call-graph questions that `ctags` doesn't attempt to answer. If `ctags` and `Ctrl-]` start feeling too shallow for a large C/C++ codebase, that's the tool to look into next; it's out of scope to teach its command set here.

---

## Rules of thumb

- `ctags -R .` at your project root, re-run after significant changes, is the entire generation step — no daemon, no config file required.
- Put `set tags=./tags;` in your `.vimrc` — the semicolon enables upward search through parent directories, which the stock default doesn't do.
- `Ctrl-]` jumps to a definition; `Ctrl-t` (or `:pop`) undoes exactly that jump, cursor position included.
- `:tags` shows the whole stack when you've chained several jumps and want to see how you got there before popping back.
- Reach for `g]` instead of `Ctrl-]` on any common enough name that more than one tags entry might exist — it shows you the candidates instead of silently picking the first.
- `cscope` is the tool to reach for in C/C++ once you need "who calls this," not just "where is this defined" — a genuinely different, deeper database than a tags file.

---

*Previous: [24 — Completion](24-completion.md) · Next: [26 — Terminal and external commands](26-terminal-and-external-commands.md)*
