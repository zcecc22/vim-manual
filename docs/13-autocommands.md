# 13 — Autocommands

*After this chapter you can write autocommands that run reliably on file events and filetypes — and, critically, that don't silently duplicate every time you reload your `.vimrc`.*

---

## `autocmd {event} {pattern} {command}`

An autocommand runs an Ex command automatically when something happens: a buffer is written, a file of a given type is opened, Insert mode is entered, and dozens of other events.

```vim
autocmd BufWritePre *.txt echom "about to write a .txt file"
```

The three parts:

- **`{event}`** — the trigger. `BufWritePre`, `FileType`, `InsertEnter`, etc.
- **`{pattern}`** — a file-glob-style pattern matched against the buffer's name (for most events) or its filetype (for `FileType`). `*` matches any buffer.
- **`{command}`** — any Ex command, including `call` into a function for anything nontrivial.

Multiple autocommands can be attached to the same event/pattern pair — they all run, in the order they were defined.

---

## `augroup` + `autocmd!` — why it matters

This is the single most important habit in this chapter, and it's not optional in practice.

**Every time `.vimrc` is sourced, every `autocmd` line in it runs again**, adding a *new* autocommand — it does not replace a previous one with the same event/pattern/command. Source your config three times (which happens constantly: `:source $MYVIMRC` while iterating, or a plugin manager reloading things) and a bare `autocmd` fires three times per trigger.

> ⚠️ **Gotcha:** verified — sourcing a file containing one bare `autocmd BufWritePre *.txt` three times, then triggering a single write, runs the attached command **three times**, not once. This is not a rare edge case; it's what happens to *every* autocommand in a `.vimrc` that doesn't guard against it, the moment you reload your config during a session.

The fix is a two-part idiom, used almost universally:

```vim
augroup mysettings
  autocmd!
  autocmd BufWritePre *.txt echom "about to write a .txt file"
augroup END
```

`augroup {name}` opens a named group; `autocmd!` (bare, with no event) inside it **clears every autocommand previously defined in that group** before the new ones are added; `augroup END` closes it. Re-sourcing this block now removes the old set before adding an identical new set — net effect, one live autocommand no matter how many times it's sourced. Verified: the same three-times-sourced test, wrapped in `augroup`/`autocmd!`/`augroup END`, fires exactly **once** per write.

> ⚠️ **Gotcha:** `autocmd!` *outside* any `augroup` block clears **every autocommand in every group**, including ones set by plugins you didn't write. Always pair it with a named group, and never call the bare form at your `.vimrc`'s top level.

Every autocommand you write should live inside a named `augroup` with a leading `autocmd!`. There's no downside to the pattern even for a single autocommand — treat it as the required boilerplate, not an optional safeguard.

---

## Common events

| Event | Fires when | Typical use |
|---|---|---|
| `BufWritePre` | Just before a buffer is written | Clean up the buffer before it hits disk (trim whitespace, format) |
| `BufWritePost` | Just after a buffer is written | Trigger an external build/lint, notify something |
| `BufEnter` | A buffer becomes the current one | Per-buffer UI adjustments |
| `BufLeave` | The current buffer is about to change | Save transient state before switching away |
| `FileType` | A buffer's `filetype` is set (or changes) | Filetype-specific options, mappings, abbreviations |
| `InsertEnter` | Insert mode is entered | Change cursor style, disable a distracting setting temporarily |
| `InsertLeave` | Insert mode is exited | Undo the above, trigger a format-on-leave |
| `VimEnter` | Vim has finished starting up | One-time setup that needs the UI fully initialized |
| `BufNewFile` / `BufReadPost` | A new file is created / an existing file is read | Template insertion, restoring last cursor position |

`FileType` deserves special note: it's not tied to a filename pattern the way most events are — the pattern matched against a `FileType` autocommand is the **filetype name itself** (`python`, `make`, `markdown`, …), set either by Vim's built-in detection or your own `:setfiletype`/`autocmd BufRead *.foo setfiletype bar`.

---

## Worked example: trim trailing whitespace on save

```vim
augroup trimwhitespace
  autocmd!
  autocmd BufWritePre * keeppatterns %s/\s\+$//e
augroup END
```

Verified against a buffer with trailing spaces and tabs on two lines and none on a third — after `:write`, all trailing whitespace is gone and the unaffected line is untouched.

Two details worth knowing:

- The `e` flag on `:s` suppresses the "pattern not found" error on lines (or whole files) with no trailing whitespace to strip — without it, a file with nothing to trim would abort the write with an error.
- `keeppatterns` keeps this substitution from overwriting your last search pattern (so `n`/`N` right after a save still repeat whatever you were actually searching for, not the whitespace pattern) — see [Ch. 09](09-substitution-and-command-line-mode.md) for `:s` in full.

A common refinement is scoping this to specific filetypes rather than every buffer (`autocmd FileType python,go,javascript autocmd BufWritePre <buffer> ...` nested, or simply narrowing the pattern), since trimming whitespace in, say, a Markdown file can remove intentional line-break-forcing trailing spaces.

---

## Worked example: filetype-specific settings

```vim
augroup filetypesettings
  autocmd!
  autocmd FileType python setlocal shiftwidth=4 expandtab
  autocmd FileType make setlocal noexpandtab
augroup END
```

Verified: opening a buffer and setting `filetype=python` leaves `shiftwidth=4` and `expandtab` on in that buffer, without touching the global defaults other buffers inherit — because the autocommand uses `setlocal`, per [Ch. 11](11-vimrc-and-options.md).

This is the standard replacement for hand-editing indent settings per project: rather than remembering to `:set expandtab` every time you open a Python file, the `FileType` event does it for you, exactly once, scoped to that buffer. For anything beyond a couple of `setlocal` lines, prefer a dedicated `~/.vim/ftplugin/python.vim` file — Vim loads it automatically on `FileType python` with no autocommand needed — but the `augroup`-wrapped form above is the right tool directly in `.vimrc` for a handful of one-liners.

---

## `InsertEnter`/`InsertLeave` for transient state

```vim
augroup insertcursor
  autocmd!
  autocmd InsertEnter * set cursorline
  autocmd InsertLeave * set nocursorline
augroup END
```

A small but genuinely useful pattern: visual state that should only apply while actively typing. The same shape — flip something on `InsertEnter`, flip it back on `InsertLeave` — covers cursor shape changes, temporarily disabling `relativenumber` (numbers jumping around while you type is distracting to some), or pausing a linter.

---

## Grouping and `:autocmd` introspection

```vim
:autocmd                    " list every autocommand, every group
:autocmd BufWritePre         " list every autocommand for this event
:autocmd trimwhitespace      " list everything in one named group
```

Useful when an autocommand appears to be firing (or not firing) and you need to see what's actually registered, as opposed to what you meant to register.

---

## Rules of thumb

- Wrap every autocommand in `augroup {name}` / `autocmd!` / `augroup END`. No exceptions, even for one line.
- Never call bare `autocmd!` outside a group — it wipes autocommands you don't own.
- `FileType` patterns match the filetype name, not a filename glob — don't confuse it with `BufRead`/`BufNewFile`.
- Use `setlocal`, not `set`, inside filetype-scoped autocommands.
- The `e` flag on a `:s` inside `BufWritePre` avoids aborting the write on files with nothing to change.
- `:autocmd {event}` or `:autocmd {group}` is how you check what's actually registered when something's misbehaving.
- Prefer a dedicated `ftplugin/` file over autocommand-based `FileType` handling once it grows past a couple of lines.

---

*Previous: [12 — Key mapping](12-key-mapping.md) · Next: [14 — Folding](14-folding.md)*
