# 12 — Key mapping

*After this chapter you can write mappings that do what you intended — in the right mode, without recursive surprises — and know when to reach for `<expr>`, `<buffer>`, or `<silent>`.*

---

## The mapping commands

`:map` and its relatives bind a key sequence (the *left-hand side*, LHS) to a replacement (the *right-hand side*, RHS). The command name encodes which mode(s) the mapping applies in:

| Command | Modes | Command | Modes |
|---|---|---|---|
| `map` | Normal, Visual, Operator-pending | `noremap` | same, non-recursive |
| `nmap` | Normal only | `nnoremap` | Normal, non-recursive |
| `vmap` | Visual/Select only | `vnoremap` | Visual/Select, non-recursive |
| `imap` | Insert only | `inoremap` | Insert, non-recursive |
| `cmap` | Command-line only | `cnoremap` | Command-line, non-recursive |
| `omap` | Operator-pending only | `onoremap` | Operator-pending, non-recursive |

**Always prefer the mode-specific command.** Plain `map`/`noremap` apply to Normal, Visual, *and* Operator-pending mode simultaneously — a mapping meant only for Normal mode leaking into Operator-pending mode is a classic way to break `d{motion}`/`c{motion}` for a key you didn't mean to touch. If you want a mapping in more than one mode, write it out per mode explicitly (`nnoremap` and `vnoremap` with the same LHS/RHS) rather than reaching for the bare `map`.

> **Coming from Emacs:** there's no single global keymap. Vim's mode split *is* the keymap split — a Normal-mode binding and an Insert-mode binding on the same key are two entirely separate mappings, not one binding consulted differently by context.

---

## `noremap` vs `map` — the recursive mapping trap

Plain `map` (and `nmap`, `vmap`, etc.) is **recursive**: if the RHS contains a key sequence that is *itself* mapped, that mapping fires too. `noremap` (and `nnoremap`, etc.) is **non-recursive**: the RHS is interpreted using each key's built-in meaning, ignoring any mapping defined on it.

> ⚠️ **Gotcha:** this bites constantly, because it's invisible until two mappings happen to compose. Verified, starting on line 2 of a 3-line buffer:
>
> ```vim
> nnoremap j k
> map H j
> " pressing H now moves UP, not down
> ```
>
> `H`'s RHS is `j`. Because `map` is recursive, that `j` is looked up again — and `j` is mapped to `k` — so `H` ends up moving the cursor up. Cursor lands on line 1.
>
> ```vim
> nnoremap j k
> noremap H j
> " pressing H now moves DOWN, as the literal key 'j' would
> ```
>
> Same setup, but `noremap` for `H` means its `j` is *not* re-looked-up — it uses `j`'s built-in "move down" behavior directly. Cursor lands on line 3.

**Default to `noremap` (and its mode-specific forms) for everything**, unless you specifically want a mapping to pick up other mappings — which is rare and worth a comment when you do it. This isn't a stylistic preference; plain `map` composing unpredictably with whatever else is mapped (including plugin mappings you didn't write) is a real, recurring source of "this used to work" bugs.

---

## `<Leader>` mappings

Covered in setup terms in [Ch. 11](11-vimrc-and-options.md); the mapping-side rule is simple once `g:mapleader` is set correctly: write `<Leader>` in the LHS like any other key notation.

```vim
let g:mapleader = ' '
nnoremap <Leader>w :w<CR>
nnoremap <Leader>q :q<CR>
```

Because `<Leader>` mappings are just ordinary mappings with an ordinary key sequence as their LHS, everything in this chapter — `noremap`, `<buffer>`, `<silent>`, `<expr>` — applies to them without exception.

---

## `<expr>` mappings

An `<expr>` mapping's RHS is a Vimscript expression, evaluated fresh every time the mapping fires; the *result* of that expression is what gets fed to Vim as keys.

```vim
inoremap <expr> <C-l> strftime('%Y')
```

Typing `Ctrl-L` in Insert mode inserts the current year — verified: `Hello <C-l>!` produces `Hello 2026!` (the literal value returned by `strftime`, not a static string).

`<expr>` is how conditional mappings are built — the classic example is making `<Tab>` context-sensitive (indent vs. trigger completion depending on what's before the cursor), which needs real logic, not a fixed RHS. The expression runs in whatever mode the mapping fires in, so it can inspect `mode()`, `col('.')`, the character before the cursor, etc., and decide what to return.

> ⚠️ **Gotcha:** an `<expr>` mapping's function **must not change buffer state or move the cursor** as a side effect — it's expected to be a pure function of the current state, returning what to type. If it needs to have side effects, do them through what it *returns* (feed the keys that would cause them), not by acting directly.

---

## `<buffer>` and `<silent>`

Both are mapping *arguments* — they go between the command and the LHS, and combine freely with any of the commands above.

```vim
nnoremap <buffer> <silent> Q :bd<CR>
```

**`<buffer>`** scopes the mapping to the current buffer only. Defined once in one buffer, it has no effect in any other buffer — this is the mechanism behind filetype-specific mappings (a Python buffer binding `<Leader>r` to "run this file" without stepping on every other buffer's `<Leader>r`). Verified: a `<buffer>`-scoped `Q` mapping fires in the buffer it was defined in and does nothing in a second buffer where it was never defined.

**`<silent>`** suppresses the mapping's command from echoing on the command line as it runs. Without it, a mapping that calls `:s/foo/bar/g` or similar flashes that Ex command in the message area every time; with it, the mapping runs invisibly. Almost every mapping that calls out to `:` commands wants this — the exception is a mapping you're actively debugging, where seeing what actually ran is the point.

`<buffer>` is typically set from a `FileType` autocommand (so it's re-applied automatically each time a buffer of that type opens) rather than hand-written per file — see [Ch. 13](13-autocommands.md).

---

## Unmapping

`:unmap` (and mode-specific `nunmap`, `vunmap`, etc.) removes a mapping.

```vim
nnoremap Q dw
nunmap Q
" Q now does nothing again — falls through to its (nonexistent) built-in meaning
```

Useful for temporarily disabling a mapping a plugin installed that conflicts with something else, or for cleaning up in a script that conditionally defines mappings. `:mapclear` (and `nmapclear`, etc.) removes *all* mappings for a mode at once — blunt, rarely what you want outside of debugging a tangled config.

---

## A worked example

Two mappings that are genuinely useful once bound, combining what this chapter covered:

```vim
let g:mapleader = ' '

" Toggle a search highlight off without losing your search pattern.
nnoremap <silent> <Leader>h :nohlsearch<CR>

" Yank the whole buffer to the system clipboard, cursor position preserved.
nnoremap <silent> <Leader>y :let saved = winsaveview()<CR>:%y+<CR>:call winrestview(saved)<CR>
```

The first is the standard fix for the "my highlighted search results won't go away" annoyance ([Ch. 06](06-search.md)) — `:nohlsearch` clears highlighting without clearing the pattern itself, so `n`/`N` still work afterward. `<silent>` keeps the `:nohlsearch` from flashing on the command line every time.

The second composes three Ex commands into one mapping: save the current scroll/cursor position, yank the entire buffer into the `+` register (system clipboard), then restore the view exactly as it was. Nothing here is `<expr>` — it's a fixed sequence of commands, which is the common case; reach for `<expr>` only when the RHS genuinely needs to differ based on context.

---

## Rules of thumb

- Prefer mode-specific commands (`nnoremap`, `vnoremap`, …) over bare `map`/`noremap`.
- Default to the `nore` forms. Only use recursive `map` deliberately, and comment why.
- Set `mapleader` before any `<Leader>` mapping ([Ch. 11](11-vimrc-and-options.md)).
- `<expr>` mappings return keys to type — they shouldn't move the cursor or edit the buffer as a side effect.
- `<buffer>` scopes a mapping to one buffer; pair it with a `FileType` autocommand for real filetype-specific keys.
- `<silent>` on any mapping that runs an Ex command — the exception is while you're actively debugging it.
- `:unmap`/`:mapclear` are your undo button when a mapping (yours or a plugin's) conflicts with something else.

---

*Previous: [11 — .vimrc and options](11-vimrc-and-options.md) · Next: [13 — Autocommands](13-autocommands.md)*
