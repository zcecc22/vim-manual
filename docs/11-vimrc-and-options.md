# 11 — .vimrc and options

*After this chapter you can set up a `.vimrc` that persists across sessions, understand the difference between `set` and `setlocal`, and know which dozen options are worth turning on immediately.*

---

## Where `.vimrc` lives

Vim looks for a user config file in a fixed search order and stops at the first one it finds. On Linux/macOS:

1. `~/.vimrc`
2. `~/.vim/vimrc`
3. XDG: `~/.config/vim/vimrc` (only if `~/.vim` doesn't exist and `$XDG_CONFIG_HOME` is respected — this depends on how Vim was compiled; check with `:echo $MYVIMRC` after startup)

```
$ vim -c 'echo $MYVIMRC' -c 'q'
```

`$MYVIMRC` is the authoritative answer: it's set to whichever file Vim actually loaded. Don't guess — echo it.

> **Coming from a modeless editor (VS Code, Sublime, etc.):** There's no in-app settings UI backing this file by default (`:options`, covered below, is the closest thing). The file is plain Vimscript, executed top to bottom, every time Vim starts.

Most people use `~/.vimrc` — a single flat file. `~/.vim/vimrc` matters once you want your whole config (colors, autoload functions, plugin directories) to live under `~/.vim/` as one unit; `~/.vimrc` can then just `source ~/.vim/vimrc` or you skip the top-level dotfile entirely. There's no functional difference beyond organization — Vim only loads one of them.

> ⚠️ **Gotcha:** if both `~/.vimrc` and `~/.vim/vimrc` exist, only `~/.vimrc` loads. The other file sits there silently unused — a common source of "I changed my config and nothing happened" confusion when people have leftover files from a previous setup.

---

## `set`, `setlocal`, and querying options

`:set` changes an option for the whole session (or, for some options, the current window/buffer — see below). `:setlocal` restricts the change to the current buffer or window only, leaving the global value untouched.

```vim
:set number          " number column on, everywhere
:setlocal wrap        " wrap on, only in this buffer
```

This distinction matters because Vim options come in three scopes:

| Scope | Example | Meaning |
|---|---|---|
| Global-only | `hidden`, `wildmenu` | One value for the whole session |
| Window-local | `number`, `wrap`, `scrolloff` | Each window can differ; `set` sets both the global default and the current window |
| Buffer-local | `expandtab`, `shiftwidth`, `filetype` | Each buffer can differ; `set` sets both the global default and the current buffer |

For window/buffer-local options, `:set` actually does two things at once: it sets the value for the current window/buffer *and* changes the default new windows/buffers inherit. `:setlocal` only does the first. This is why filetype plugins use `setlocal` almost exclusively — a Python file setting `shiftwidth=4` shouldn't change the default for every other buffer you open afterward.

### Booleans, strings, numbers

Options have one of three types, and the syntax differs:

```vim
:set number            " boolean: turn on
:set nonumber          " boolean: turn off
:set number!           " boolean: toggle
:set invnumber         " boolean: toggle (equivalent, older spelling)
:set shiftwidth=4      " number: assign
:set shiftwidth+=2      " number: add
:set clipboard=unnamedplus   " string: assign
:set clipboard+=unnamed      " string: append to a comma-separated list
```

### Querying

```vim
:set number?           " prints "number" or "nonumber"
:set shiftwidth?        " prints "shiftwidth=4"
:set all                " every option and its current value
:set all&                " reset every option to its Vim default
:verbose set number?    " also prints *where* it was last set
```

`:verbose set {option}?` earns a permanent place in your muscle memory the first time two plugins fight over the same option — it names the exact file and line that won.

---

## `mapleader` and `maplocalleader`

`<Leader>` is not a real key. It's a placeholder that Vim substitutes, **at the moment a mapping is defined**, with the current string value of `g:mapleader` (or a backslash if `g:mapleader` isn't set).

```vim
let g:mapleader = ' '
nnoremap <Leader>w :w<CR>
```

This defines a mapping on `<Space>w` — because `g:mapleader` was `' '` when `nnoremap` ran. Nothing about the mapping is "live-linked" to the variable afterward.

> ⚠️ **Gotcha:** `mapleader` must be set **before** any mapping that uses `<Leader>`, not after. If you set it later, earlier `<Leader>` mappings stay bound to whatever `g:mapleader` was at *their* definition time (a backslash, by default) — not the new value. Verified:
>
> ```vim
> " mapping defined before mapleader is set
> nnoremap <Leader>x dw
> let g:mapleader = ','
> " pressing ",x" now does nothing — the mapping is still on "\x"
> ```
>
> ```vim
> " correct order
> let g:mapleader = ','
> nnoremap <Leader>x dw
> " pressing ",x" now runs dw, as intended
> ```
>
> This is why every `.vimrc` you'll find online sets `mapleader` in the first few lines, before anything else.

`maplocalleader` works identically but is meant for filetype-specific mappings (typically set inside `ftplugin` files via `<LocalLeader>`), so a Python-specific leader mapping doesn't collide with your global one. Covered further in [Ch. 13](13-autocommands.md) alongside `FileType`.

A common choice is `<Space>` for `mapleader` — it does nothing useful on its own in Normal mode, so claiming it costs you nothing. Comma is the other popular choice, since it overloads a rarely-used built-in (repeat last `f`/`t`/`F`/`T` backward — see [Ch. 02](02-basic-motions.md)).

---

## Options worth setting on day one

These aren't exhaustive — they're the ones that pay for themselves in the first hour and rarely surprise you later.

```vim
set number relativenumber   " absolute number on current line, relative elsewhere
set expandtab                " Tab key inserts spaces
set shiftwidth=4             " width used by >>, <<, and indent-aware commands
set softtabstop=4            " Tab key inserts this many spaces (with expandtab)
set ignorecase smartcase     " case-insensitive search, UNLESS pattern has a capital
set hidden                   " allow switching buffers with unsaved changes
set wildmenu                 " visual completion menu for command-line
set scrolloff=8              " keep 8 lines of context above/below cursor
set clipboard=unnamedplus    " yank/delete go to the system clipboard too
```

**`number relativenumber` together** gives you the current line's *absolute* number and every other visible line's *distance* from it — exactly the input `5j` or `12k` wants ([Ch. 02](02-basic-motions.md)). `relativenumber` alone (without `number`) shows `0` on the current line instead of its absolute number, which most people find less useful.

**`expandtab` + `shiftwidth` + `softtabstop`**: without `expandtab`, pressing Tab inserts a literal tab character. With it, Tab inserts `softtabstop` spaces, and `shiftwidth` controls how far `>>`/`<<` and auto-indent shift a line. Keep `shiftwidth` and `softtabstop` equal unless you have a specific reason not to.

**`ignorecase` + `smartcase`**: `smartcase` only does anything when `ignorecase` is also on. Together: `/hello` matches `Hello`, `hello`, and `HELLO`; `/Hello` — because the pattern contains an uppercase letter — matches only exact-case `Hello`. Verified: searching `hello` across a buffer with `Hello`/`hello`/`HELLO` lines matches all three; searching `Hello` matches only the line typed exactly that way.

**`hidden`**: without it, `:edit`/`:buffer` to another file while the current buffer has unsaved changes fails outright:

```
E37: No write since last change (add ! to override)
```

With `set hidden`, the same switch just works — the modified buffer goes into the background instead of blocking you. Verified against both settings. Almost everyone wants this on; leaving it off is the single most common reason people conclude "Vim won't let me switch files."

**`wildmenu`**: turns `:e <Tab>` and similar command-line completion from a bare cycle-through into a visible menu bar. Costs nothing, helps constantly.

**`scrolloff`**: keeps the cursor from ever touching the very top or bottom edge of the window, so you always have context. `8` is a reasonable default; some people run it much higher (`999`, which centers the cursor permanently).

**`clipboard=unnamedplus`**: makes yank/delete/paste use the system clipboard by default instead of Vim's own unnamed register, so `y` in Vim and `Cmd/Ctrl-V` elsewhere just work together. Requires the `+clipboard` feature — check with `:echo has('clipboard')`. On a build without it (some minimal server installs), this option silently does nothing; registers are covered fully in [Ch. 07](07-registers-yank-and-paste.md).

> **Coming from a modeless editor (VS Code, Sublime, etc.):** there is no single "clipboard" in Vim by default — `unnamedplus` is what makes Vim behave like the editor you're used to. Without it, `y` and `p` use Vim's *own* clipboard, invisible to every other application, which is the most common "my copy-paste is broken" complaint from new users.

---

## `:options` — a browsable alternative

`:options` opens a split window listing every option, grouped by category, each with a one-line description and (for most) a clickable-in-terminal way to toggle or edit it right there. It's slower than editing `.vimrc` directly but useful for discovery — skimming it once is a reasonable way to find options you didn't know existed.

```vim
:options
```

It edits the *running* session's values, same as typing `:set`. It does not write anything to disk — you still have to copy anything you like into `.vimrc` yourself.

---

## Load order and `:scriptnames`

`.vimrc` is one file among several Vim sources at startup — system defaults, then your `.vimrc`, then (if you use one) a plugin manager's own bootstrapping, then filetype/syntax/indent scripts as buffers are opened. `:scriptnames` lists every script Vim has sourced so far, in load order, numbered:

```vim
:scriptnames
```

```
  1: /usr/share/vim/vim91/defaults.vim
  2: ~/.vimrc
  3: /usr/share/vim/vim91/ftplugin.vim
  ...
```

This is the tool for "which file actually set this" once your config grows past a single flat file — full debugging workflow (`:verbose`, tracing a broken option back to its source, common misconfiguration patterns) is [Ch. 32](32-debugging-your-vimrc.md).

---

## Rules of thumb

- Confirm which file you're editing with `:echo $MYVIMRC` — don't assume.
- Set `g:mapleader` (and `g:maplocalleader` if you use it) as the *first* thing in your `.vimrc`, before any `<Leader>` mapping.
- Use `setlocal` inside filetype-specific config; use `set` for global defaults.
- `:verbose set {option}?` tells you where a value came from — reach for it before guessing.
- Start with `hidden`, `ignorecase`+`smartcase`, `wildmenu`, and `expandtab`+`shiftwidth` — they cost nothing and remove real friction.
- `clipboard=unnamedplus` needs the `+clipboard` feature; verify with `:echo has('clipboard')` before assuming it's silently failing for another reason.
- `:options` is for discovery, not persistence — anything you like still has to go into `.vimrc` by hand.

---

*Previous: [10 — Files, buffers, windows, tabs](10-files-buffers-windows-tabs.md) · Next: [12 — Key mapping](12-key-mapping.md)*
