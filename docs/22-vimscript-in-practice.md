# 22 — Vimscript in practice

*After this chapter, you can read and write the scope prefixes real configs use without guessing, structure a growing `.vimrc` with `autoload/`, and ship one small, real command from scratch.*

---

## Scope prefixes: the piece with no analog elsewhere

Ch. 21 mentioned `a:` for function arguments. That's one of eight scope prefixes Vimscript uses to disambiguate *which* `count` or `config` you mean, because Vimscript has no lexical block scoping the way Python or JS does — a bare `let count = 1` inside a function and a bare `let count = 1` at your `.vimrc`'s top level are only in different scopes because you tell Vim so, explicitly, with a prefix.

| Prefix | Scope | Lifetime |
|---|---|---|
| `g:` | Global | Session-wide, visible everywhere. The default for plugin options (`g:loaded_myplugin`). |
| `s:` | Script-local | Private to the sourced file that defines it. The closest thing Vimscript has to a private/module scope. |
| `l:` | Function-local | Local to the currently executing function. Only valid inside a `function`/`endfunction` body. |
| `a:` | Function argument | The parameter as passed. Read-mostly by convention. |
| `b:` | Buffer-local | Attached to the current buffer; a `filetype`-triggered variable is the classic use. |
| `w:` | Window-local | Attached to the current window (not buffer) — survives switching buffers in that window, dies when the window closes. |
| `t:` | Tab-local | Attached to the current tab page. |
| `v:` | Vim predefined | Built-in variables Vim itself sets (`v:count`, `v:version`, `v:exception` — you saw this last one in the `try`/`catch` section below). |

Verified on a real 9.1 build inside one function, all seven non-`v:` prefixes resolving to distinct values simultaneously: `g:global-value s:script-value l:local-value b:buf-value w:win-value t:tab-value v:vim` (the last is `v:progname`).

A bare `let count = 1` with no prefix is legal **only at the top level of a script or in `:` command-line context**, where it behaves like `g:` would in older Vim (best avoided — write `g:` explicitly). Inside a function, an unprefixed `let x = 1` is genuinely function-local, equivalent to `l:x` — but the moment you need to be unambiguous (e.g. `a:count` exists as a parameter and you also want a local `count`), the prefix is not optional:

> ⚠️ **Gotcha:** `l:` only works inside a function. `let l:x = 1` typed at the top level of a sourced script — outside any `function`/`endfunction` — is a hard error (`E461: Illegal variable name: l:x`), not a no-op. This bites people who copy a snippet out of a function into their bare `.vimrc`.

---

## `s:` and why autoloading needs it

`s:` is the scope that matters most once your config grows past a few dozen lines. Every sourced file — your `.vimrc`, a file under `plugin/`, a file under `autoload/` — gets its own private script ID (visible via `:scriptnames`, covered in [Ch. 32](32-debugging-your-vimrc.md)). An `s:`-prefixed function or variable defined in one file is completely invisible to another file, even one sourced immediately after it, unless it's explicitly exposed (via a `g:`-scoped wrapper, a `:command!`, or a mapping).

This is deliberate: it's Vimscript's substitute for "module-private." Helper functions that exist only to support one public command should be `s:`-scoped so they don't leak into global namespace and collide with some other plugin's `Helper()` function.

Inside a mapping's right-hand side, you can't write `s:Helper()` directly and expect it to resolve — the mapping is evaluated in whatever script context defined *the mapping itself*, so as long as the `:map` command lives in the same file as the `s:` function, plain `s:Helper()` works. But Vim also gives you `<SID>` for the rare case you need the script ID explicitly, e.g. constructing a `:command!` or an autocmd body from a different context:

```vim
function! s:Helper()
  return 'helped'
endfunction
nnoremap <leader>h :call <SID>Helper()<CR>
```

`<SID>` expands to that script's unique ID at map-definition time, so the mapping keeps working no matter which order plugins load in.

---

## Your `.vimrc` is a Vimscript program

Tie this back to [Ch. 11](11-vimrc-and-options.md): `~/.vimrc` isn't a config-file-format Vim parses — it's a Vimscript script Vim runs top to bottom with `:source`. That means everything in this chapter and Ch. 21 — `if`, `for`, functions, `try`/`catch` — is legal directly inside it, not just inside "plugin code." A conditional based on platform or feature availability is completely ordinary:

```vim
if has('unix')
  set shell=/bin/bash
endif

if !exists('g:loaded_my_config_extras')
  let g:loaded_my_config_extras = 1
  " one-time setup here — guards against double-sourcing
endif
```

That `exists('g:...')` guard is the idiomatic way to make a script safe to `:source` more than once — you'll see it at the top of nearly every real plugin file.

---

## Organizing config: `plugin/` vs `autoload/`

A `.vimrc` that grows past a couple hundred lines is better split into files under `~/.vim/plugin/` (or, on packages, under a package's `plugin/` directory) — anything there is sourced unconditionally, in filename order, every time Vim starts. That's fine for small utilities but wasteful for anything with a nontrivial amount of code that's only used occasionally.

`~/.vim/autoload/` solves that: a function defined there is **not loaded until the first time it's called**, via a strict naming convention that lets Vim map a function name straight to a file path without you registering anything:

```
~/.vim/autoload/myplugin.vim
```
```vim
function! myplugin#greet(name)
  return 'hello, ' . a:name
endfunction
```

Calling `myplugin#greet('world')` from anywhere — before `autoload/myplugin.vim` has ever been sourced — makes Vim find and source that exact file automatically, because the `#` in the function name is the convention: `myplugin#greet` means "look in `autoload/myplugin.vim` for this." A nested name like `myplugin#sub#greet` maps to `autoload/myplugin/sub.vim`. Verified: with `autoload/myplugin.vim` on the runtimepath defining `myplugin#greet()`, calling it cold (no prior `:source`) returns `hello, world` — Vim locates and loads the file transparently on first call.

This is *the* mechanism that makes large plugins start instantly: a plugin with a hundred commands can define one thin `plugin/myplugin.vim` that just registers `:command!`s pointing at `autoload#`-namespaced functions, and none of the actual logic loads until a command is actually used.

---

## A complete small plugin, end to end

Put these together into one real, useful command: strip trailing whitespace from the whole buffer without disturbing your cursor position or search history.

```vim
function! s:StripTrailingWhitespace()
  let l:save = winsaveview()
  keeppatterns %s/\s\+$//e
  call winrestview(l:save)
endfunction

command! StripTrailingWhitespace call s:StripTrailingWhitespace()
```

Verified end to end: a file with trailing spaces on three lines, run through `:StripTrailingWhitespace`, comes back with every trailing space removed and no other change. Three things worth noticing:

- **`winsaveview()`/`winrestview()`** save and restore cursor position, scroll offset, and fold state — a substitution moves the cursor to the last match otherwise, which is a jarring side effect for a "cleanup" command.
- **`keeppatterns`** prevents the substitution from polluting your last-search-pattern register (so pressing `n` right after doesn't jump through trailing-whitespace matches).
- **`command!`** (note the trailing `!`, same redefinition rule as `function!`) is what turns a private `s:` function into something typeable as `:StripTrailingWhitespace` — by convention, command names are `CamelCase` to avoid colliding with any of Vim's lowercase built-in Ex commands.

A second, visual-mode-oriented example — wrap the current selection in a character, e.g. for quoting a chunk of text — shows the same shape applied to a `vnoremap`:

```vim
function! s:WrapSelection(char)
  let l:save = @z
  normal! gv"zy
  let @z = a:char . @z . a:char
  normal! gv"zp
  let @z = l:save
endfunction

vnoremap <silent> <leader>" :<C-u>call <SID>WrapSelection('"')<CR>
```

Verified: selecting `hello world` visually and invoking this yields `"hello world"` in the buffer, with the previous contents of register `z` restored afterward. The `:<C-u>` in the mapping is the idiom from [Ch. 12](12-key-mapping.md) that clears the automatically-inserted `'<,'>` range before the `:call` runs, and it's what causes Vim to exit Visual mode and set the `'<`/`'>` marks that `gv` reselects inside the function.

If you want this to accept an argument from the command line too (not just a mapping), `-nargs=1` on `:command!` exposes it:

```vim
command! -range -nargs=1 WrapSel call s:WrapSelection(<q-args>)
```

`<q-args>` is the quoted, unparsed rest of the command line as a single String — the standard way a custom command receives free-form text.

---

## Error handling: `try`/`catch`/`finally`/`throw`

Vimscript's exception handling looks like Python's, with Vim-flavored spelling. `catch` takes an optional pattern matched against the error string; a bare `catch` matches anything:

```vim
try
  let x = [1, 2, 3]
  echo x[10]
catch /E684/
  echo 'index out of range: ' . v:exception
catch
  echo 'some other error: ' . v:exception
finally
  echo 'always runs'
endtry
```

Verified: indexing past the end of a 3-element List with `x[10]` raises `Vim(...):E684: List index out of range: 10`, which the `/E684/` pattern catches; `finally` runs regardless of whether an exception was thrown or caught.

`v:exception` holds the full text of whatever was caught, inside the `catch` block only. Every Vim runtime error has a stable `E`-number, which is why matching on `/E684/` rather than the whole message text is the idiomatic pattern — the surrounding wording can change across Vim versions, the number doesn't.

You can `throw` your own errors, conventionally prefixed so callers can distinguish your plugin's errors from Vim's own and from other plugins':

```vim
try
  throw 'MyPlugin: config file not found'
catch /^MyPlugin:/
  echo 'caught: ' . v:exception
endtry
```

Verified: this pattern round-trips correctly — the custom string is both thrown and caught by the anchored prefix match.

---

## Rules of thumb

- Prefix every variable explicitly (`g:`, `s:`, `l:`, `b:`, `w:`, `t:`) once you're outside a trivial script — bare names inside a function are `l:`-equivalent, but bare names elsewhere silently behave like `g:` and invite collisions.
- Use `s:` for anything that isn't meant to be part of your plugin's public surface; expose the public surface through `:command!` or a mapping instead.
- Reach for `autoload/` (the `name#function` convention) as soon as a config file has code that isn't needed on every single startup.
- Guard `.vimrc` fragments and plugin files that might get sourced twice with `if !exists('g:...')`.
- Match exceptions on their `E`-number pattern (`/E684/`), not the full message text, since wording can drift across Vim versions.
- Give your own thrown errors a stable string prefix (`'MyPlugin: ...'`) so callers can `catch` them specifically without swallowing unrelated errors.

*Previous: [21 — Vimscript basics](21-vimscript-basics.md) · Next: [23 — The plugin ecosystem](23-the-plugin-ecosystem.md)*
