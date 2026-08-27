# 30 — Performance and large files

*After this chapter you can find out why Vim feels slow — at startup or against a specific file — instead of guessing, and you know which settings actually help versus which ones are cargo-culted.*

---

## Measuring startup: `--startuptime`

```
$ vim --startuptime /tmp/st.log -c 'q' somefile.txt
```

Writes a millisecond-by-millisecond trace of everything Vim did before it was ready to edit. **Absolute numbers are entirely machine-dependent** — treat everything below as *shape*, not targets. Here's a real trace from this environment (Vim 9.1, no custom vimrc, stock Debian plugin set):

```
000.005  000.005: --- VIM STARTING ---
000.245  000.240: locale set
000.565  000.318: inits 1
000.724  000.000: sourcing vimrc file(s)
001.164  000.054  000.054: sourcing /usr/share/vim/vim91/plugin/getscriptPlugin.vim
001.435  000.102  000.102: sourcing /usr/share/vim/vim91/plugin/openPlugin.vim
001.593  000.077  000.077: sourcing /usr/share/vim/vim91/plugin/tohtml.vim
...
001.671  000.584: loading plugins
001.729  000.058: loading packages
002.026  000.259: opening buffers
002.028  000.001: editing files in windows
```

Total: about **2ms** to a ready editor. Each line is `{cumulative clock} {self+sourced} {self}: {what}` — the middle column is what to scan for outliers. Reading this trace:

- **`sourcing vimrc file(s)`** at `000.000` self-time means the vimrc itself was trivial here (no custom one loaded) — in your real setup, this is where your `.vimrc`'s own logic shows up, separately from any plugin it loads.
- **Individual `sourcing /path/to/plugin.vim` lines**, one per file, each with its own self-time — this is the single most useful part of the log. A plugin with an outsized self-time here is your prime suspect for a slow startup, by name, not by guesswork.
- **`loading plugins`** (584μs here) is the aggregate cost of everything under `plugin/` and `~/.vim/plugin/`-equivalent directories — if this line is large and no single `sourcing` line explains it, you likely have *many* small plugins rather than one slow one.
- **`opening buffers`**, near the end, is the cost of actually reading the file(s) you asked to edit — this is where large-file cost shows up, separate from anything configuration-related above it.

The workflow: run `--startuptime` with your real vimrc, sort mentally by the `self` column (or `grep -v '^0'` for anything with two- or three-digit self-times), and you have a ranked list of exactly what to trim, not a vague feeling that "Vim got slower somewhere along the way."

## What's usually slow

In rough order of how often each is the actual culprit:

1. **Plugin count**, not plugin size. Fifty small plugins each sourcing a few files adds up faster than one large plugin, because each `sourcing` call has fixed overhead beyond just running its code. A plugin manager with lazy-loading (load on filetype, load on command, load on keypress) turns this from "cost at every startup" into "cost only when actually used."
2. **Syntax highlighting on a huge file.** Vim's regex-based syntax engine re-evaluates as you scroll; on a multi-megabyte file, or a file with pathologically long lines (minified JS, a single-line JSON blob), this can make scrolling itself stutter, independent of startup time.
3. **A specific regex pattern with catastrophic backtracking**, usually inside a syntax file or a plugin's own pattern matching, not something you wrote yourself in a `:s` command — though a hand-written substitution with nested unbounded quantifiers can do it too.
4. **Reading a large file at all** — the `opening buffers` line above; for a large enough file this dominates everything else in the trace combined.

## Settings for large files

None of these are things to put in your vimrc unconditionally — they're what you reach for (via an autocommand gated on file size, or by hand for a one-off) when a specific file is big enough to hurt:

```vim
:syntax off
```

The single biggest lever for a huge file. Syntax highlighting is the most expensive per-character thing Vim does on a normal basis; turning it off on a 500MB log file is usually the difference between usable and not.

```vim
:set synmaxcol=200
```

A softer version of the above: keep syntax highlighting, but stop applying it past column 200 on any line. Cheap for normal code, and it caps the cost of the one pathological long line (a minified bundle, a huge JSON array on one line) without disabling highlighting everywhere else.

```vim
:set foldmethod=manual
```

`foldmethod=syntax` or `foldmethod=expr` re-evaluate on every edit and every scroll — expensive at scale for the same reason syntax highlighting is. `manual` (Vim computes nothing until you fold something yourself with `zf`) has effectively zero ongoing cost. See [Ch. 14](14-folding.md) for the fold methods in general.

```vim
:set lazyredraw
```

Vim skips redrawing the screen while a macro or script is running, and only redraws once it's done. Doesn't help interactive scrolling, but makes a difference on macros ([Ch. 15](15-macros.md)) or `:g` commands ([Ch. 09](09-substitution-and-command-line-mode.md)) that touch thousands of lines — without it, Vim is repainting the screen after every single intermediate change.

Putting it together as a size-gated autocommand ([Ch. 13](13-autocommands.md)) is the idiomatic way to apply these only when they're needed:

```vim
augroup LargeFile
  autocmd!
  autocmd BufReadPre * if getfsize(expand('<afile>')) > 10*1024*1024 |
        \ setlocal syntax=off foldmethod=manual |
        \ endif
augroup END
```

## `:profile` for scripts

For "why is *my Vimscript* slow" rather than "why is Vim slow" — a plugin you're writing, a function in your vimrc, a slow autocommand:

```vim
:profile start /tmp/profile.log
:profile func *
:source myfunctions.vim
:profile pause
```

Real output from profiling a trivial function that sums `range(1000)` twice:

```
FUNCTION  SlowFunc()
    Defined: /tmp/profme.vim:1
Called 2 times
Total time:   0.003570513
 Self time:   0.003570513

count     total (s)      self (s)
    2                 0.000012810   let l:sum = 0
 2002                 0.000963641   for i in range(1000)
 2000                 0.001589312     let l:sum += i
 2002                 0.000694010   endfor
```

Line-by-line, with call counts — the `for i in range(1000)` loop header alone accounts for roughly 27% of the function's self time here, which is the kind of thing you'd never guess from reading the source. `:profile func *` profiles every function; narrow it to a pattern (`:profile func MyPlugin*`) once you know roughly where to look. There's an equivalent `:profile file *` for per-script (not per-function) timing when the slow thing is top-level script code rather than something inside a function.

## When to just not open Vim

Vim is a text *editor* — it holds the whole buffer, builds an undo tree, and (by default) applies syntax highlighting. None of that is free, and none of it is what you need for a lot of "I just need to look at this file" tasks. Reach for something else when you're not actually going to edit:

| Task | Better tool |
|---|---|
| Skim a huge log file | `less +F` (follow mode), or plain `less` |
| Find lines matching a pattern in a huge file | `grep`/`ripgrep` — Vim's `:g`/`:vimgrep` ([Ch. 18](18-multi-file-operations.md)) load the whole file first |
| Transform every line of a huge file | `sed`/`awk` — streaming, doesn't hold the file in memory at all |
| Just check "is this file even text, and how big" | `file`, `wc -l`, `head` |

`less` in particular is worth knowing well enough that it's not just "the pager `git log` dumps you into" — `less +F somefile.log` is a genuinely good substitute for `tail -f` with the ability to stop following and search backward, and it never reads the whole file into memory the way opening it in Vim does. The rule of thumb: if the task is "read," reach for `less`; if it's "edit," that's when Vim's cost is worth paying, and even then, the settings above exist for exactly the case where a file crosses from "fine" to "actively painful."

---

## Rules of thumb

- `--startuptime` gives you a ranked, per-plugin breakdown — use it before touching your vimrc, not after guessing.
- Many small plugins cost more in aggregate than one large one; lazy-loading is the fix, not fewer features.
- `:syntax off` is the single biggest lever for a huge file; `synmaxcol` is the softer version for one pathological long line.
- `foldmethod=manual` has near-zero cost; `syntax`/`expr` fold methods recompute constantly.
- `lazyredraw` helps scripted bulk edits (macros, `:g`), not interactive scrolling.
- `:profile func *` for "why is my Vimscript slow" — it's line-by-line and call-counted, not a guess.
- If you're not editing, don't open Vim — `less`, `grep`, and `sed` don't pay the buffer/undo/highlighting cost at all.

---

*Previous: [29 — Digraphs and encoding](29-digraphs-and-encoding.md) · Next: [31 — The expression register and advanced registers](31-expression-register-and-advanced-registers.md)*
