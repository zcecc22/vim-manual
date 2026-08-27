# 32 — Debugging your vimrc

*After this chapter you can find out exactly which line set an option or a mapping — instead of grepping your vimrc by eye — and you have a checklist for "Vim is doing something I didn't ask for."*

---

## `:verbose set` — who last touched this option

An option has the value it has because *something* set it — your vimrc, a plugin, a filetype script, an autocommand. When that value is wrong and you don't know why, `:verbose set {option}?` tells you exactly where:

```vim
:verbose set tabstop?
```

Verified against a real config: given a vimrc setting `tabstop=2` on line 3, this produces:

```
  tabstop=2
	Last set from /tmp/vimrctest.vim line 3
```

The second line is the entire point — not just "which file" but "which line," which matters enormously once a plugin manager and a handful of `ftplugin` files are all touching the same handful of options and any one of them could be the actual culprit. This is the correct first move whenever an option has a value you didn't expect: `:verbose set {name}?`, read the file and line, go look at it directly instead of searching your vimrc for every place you might have set it.

## `:verbose map` — who defined (or overrode) this mapping

The mapping equivalent, and arguably more valuable, because mapping conflicts are silent — a later mapping to the same key just replaces the earlier one with no warning at all.

```vim
:verbose nnoremap gs
```

sends the trailing `Last set from` line for the current definition of that specific mapping, in the current mode. Verified with a genuine load-order conflict: two "plugins" (ordinary sourced scripts) both mapping `gs` in Normal mode —

```vim
" pluginA.vim
nnoremap gs :echo "from plugin A"<CR>

" pluginB.vim
nnoremap gs :echo "from plugin B"<CR>
```

sourced in that order, then queried:

```
:verbose nmap gs
n  gs          * :echo "from plugin B"<CR>
	Last set from /tmp/pluginB.vim line 1
```

Plugin B's mapping silently won — plugin A's is simply gone, with no error at load time from either plugin. `:verbose map` is how you find that out without reading every plugin's source: **"a mapping doesn't work" is almost always "a mapping got overridden by something loaded later," and `:verbose map {lhs}` names the something.** This generalizes to `imap`, `vmap`, `omap`, and every other mode-specific mapping command — always query the same mode you're testing the mapping in, since a mapping can exist in one mode and not another.

## `:scriptnames` — load order

Once `:verbose` has pointed you at a filename, `:scriptnames` tells you the order everything loaded in — which matters because "later wins" is the rule for both options and mappings when two scripts touch the same thing:

```vim
:scriptnames
```

A real listing, truncated:

```
  1: /tmp/vimrctest.vim
  2: /usr/share/vim/vim91/plugin/getscriptPlugin.vim
  3: /usr/share/vim/vim91/plugin/gzip.vim
  ...
  9 A: /usr/share/vim/vim91/autoload/dist/vim9.vim
 10: /usr/share/vim/vim91/plugin/rrhelper.vim
```

The number is the script ID (the same number that shows up in `<SNR>12_FuncName` when you see a script-local function name in an error message or a stack trace — see [Ch. 22](22-vimscript-in-practice.md) on the `s:` scope), and the order is load order top to bottom. An `A` flag (as on line 9 above) marks a script loaded via `:autoload`, on first use rather than at startup — useful to know when a script's absence from an early `:scriptnames` listing doesn't mean it never loaded, just that it hadn't been triggered yet.

## `:messages` — accumulated output

Every `:echom`/`:echomsg` call, and every error Vim printed and you dismissed with Enter before you could read it properly, is retained in the message history:

```vim
:messages
```

Verified: two `:echom` calls produce, alongside Vim's own status messages, exactly:

```
custom log message one
custom log message two
```

in order. This is the first thing to check after a `:source %` on your vimrc produces an error that flashes past too fast to read, or after a plugin silently fails partway through loading — `:messages` has the full scrollback, not just whatever was on screen when it happened.

## Pitfall: `mapleader` set after the mappings that use it

The single most common vimrc-ordering bug. `<leader>` is not a live reference to `g:mapleader` — it's substituted **at the moment the mapping is defined**. If `g:mapleader` isn't set yet, `<leader>` falls back to `\` (backslash), and it's *that* mapping — bound to `\`, not to whatever you set `mapleader` to — that gets created.

```vim
nnoremap <leader>w :echo "wrong"<CR>
let mapleader = ","
nnoremap <leader>x :echo "right"<CR>
```

Verified directly with `maparg()`:

```
maparg("\w", "n")  ->  :echo "wrong"<CR>       " bound to backslash-w
maparg(",x", "n")  ->  :echo "right"<CR>       " bound to comma-x, as intended
maparg(",w", "n")  ->  (empty — no such mapping exists)
```

`<leader>w`, defined before `mapleader` was set, is permanently bound to `\w` — setting `mapleader` afterward doesn't retroactively fix it, because the substitution already happened. `<leader>x`, defined after, correctly picked up `,`. The fix is mechanical and absolute: **`let mapleader = '...'` must be the first thing in your vimrc**, before any mapping — your own or a plugin's — that uses `<leader>`.

> ⚠️ **Gotcha:** this bites hardest when a plugin manager loads plugins (some of which define `<leader>`-based mappings of their own) before your vimrc gets to the `let mapleader` line. Set `mapleader` in the earliest possible block of your vimrc, before the plugin manager's setup call, not after it.

## Pitfall: missing `autocmd!` inside an `augroup`, duplicated on `:source`

Every time a vimrc (or any script) runs `autocmd` without first clearing the group, it **adds** another copy of that autocommand — it doesn't replace the existing one. Since editing and re-`:source`ing your vimrc while it's open is a completely normal workflow, an ungated `autocmd` silently multiplies every time you do it.

```vim
augroup MyGroupBad
  autocmd BufWritePre *.txt echo "saving!"
augroup END
```

Verified: sourcing this block three times in a row (simulating three `:source %` calls during one editing session) leaves `:autocmd MyGroupBad` listing:

```
MyGroupBad  BufWrite
    *.txt     echo "saving!"
              echo "saving!"
              echo "saving!"
```

Three separate autocommands, all identical, all firing on every write from then on — this is exactly the mechanism behind "why did that message/action happen three times" bug reports. The fix is the `autocmd!` idiom, which clears the group before redefining it:

```vim
augroup MyGroupGood
  autocmd!
  autocmd BufWritePre *.txt echo "saving!"
augroup END
```

Verified: sourced three times the same way, `:autocmd MyGroupGood` shows exactly one entry, every time — `autocmd!` inside the group wipes it clean immediately before the (single) redefinition that follows. **Every `augroup` you write should open with `autocmd!` as its first line, with no exceptions** — there's no legitimate reason to want autocommands to accumulate across re-sources, and the failure mode when you forget is genuinely confusing to debug from symptoms alone (see [Ch. 13](13-autocommands.md) for `augroup` in general).

## Pitfall: plugin load order

The `gs` mapping example above ("who defined this mapping") *is* the load-order pitfall — worth calling out on its own because it's not always two plugins fighting over one key. It's just as often one plugin's `ftplugin`-triggered mapping silently overriding a general mapping you set in your vimrc for the same key, because filetype plugins load *after* your vimrc, on `BufReadPost` (see [Ch. 13](13-autocommands.md)). If a mapping works in some files but not others, load order by filetype — not a typo in the mapping itself — is the first thing to suspect, and `:verbose map` in a buffer where it's *not* working will name exactly what's shadowing it.

## Checklist: "my vimrc is doing something I didn't ask for"

1. **Identify the symptom precisely** — a wrong option value, a mapping that does the wrong thing (or nothing), a message that appears more than once, an error on startup.
2. **If it's an option:** `:verbose set {name}?` — go to the file and line it names.
3. **If it's a mapping:** `:verbose {mode}map {lhs}` (in the mode where it's actually misbehaving) — go to the file and line it names.
4. **If neither points anywhere obvious**, check `:scriptnames` — is the file you expect to be responsible even in the list? If not, it never loaded (a plugin manager misconfiguration, a typo in a `packadd`, a guard clause in the script returning early).
5. **If a message repeats itself**, suspect a duplicated `autocmd` — `:autocmd {group}` (or `:autocmd` with no argument for everything) to check whether the same event/pattern/command trio appears more than once.
6. **Check `:messages`** for anything that flashed past during startup — a swallowed error is often the actual root cause of something that looks unrelated three steps later.
7. **When in doubt, bisect your vimrc**: comment out the second half, restart, see if the symptom persists. Repeat on whichever half still shows it. This is slower than the tools above but always works, and is the fallback when the problem is an *interaction* between two things rather than either one alone.

---

## Rules of thumb

- `:verbose set {option}?` and `:verbose {mode}map {lhs}` are the two commands that answer "who did this" — reach for them before reading your vimrc top to bottom by eye.
- `:scriptnames` shows load order and whether a file loaded at all; script IDs there match the `<SNR>N_` prefix in error messages.
- `:messages` retains everything, including errors you didn't get to read the first time.
- `let mapleader = '...'` goes first in your vimrc, full stop — before your own `<leader>` mappings and before your plugin manager loads anything that might define its own.
- Every `augroup` opens with `autocmd!`. An ungated `autocmd` duplicates itself every time the script re-sources.
- A mapping that works in some files but not others is a load-order problem (filetype plugin shadowing a general one), not a typo — `:verbose map` in the failing buffer names the shadower.
- When nothing points anywhere, bisect the vimrc. It's slow but it always narrows the search.

---

*Previous: [31 — The expression register and advanced registers](31-expression-register-and-advanced-registers.md) · Next: [33 — Becoming fluent](33-becoming-fluent.md)*
