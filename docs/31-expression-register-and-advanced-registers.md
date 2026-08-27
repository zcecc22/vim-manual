# 31 — The expression register and advanced registers

*After this chapter you can insert computed values without leaving Insert mode, manipulate registers from Vimscript directly, and stop registers from clobbering each other when you don't want them to.*

---

## The expression register: `"=`

[Ch. 07](07-registers-yank-and-paste.md) covered the named, numbered, and special registers as places text *lives*. There's one more register that's fundamentally different: `"=`, the **expression register**. Reading from it doesn't retrieve stored text — it prompts you for a Vimscript expression, evaluates it on the spot, and the *result* is what gets inserted or pasted. It has no contents of its own between uses; every read is a fresh evaluation.

## From Insert mode: `Ctrl-r =`

The most common way to reach it. In Insert mode:

```
Ctrl-r =1+1<CR>
```

Verified directly: typed after some existing text, this inserts `2` — the literal digit, computed live, not typed. The cursor drops to a one-line expression prompt at the bottom of the screen (visually similar to the `:` command line), you type any Vimscript expression, `Enter` evaluates it and inserts the result as text at the cursor.

This is the single most useful "escape hatch" in Insert mode: anything you can compute in Vimscript, you can insert without leaving Insert mode to run a substitution or shell out. A concrete pair of practical uses:

**Insert today's date**, using `strftime`:

```
Ctrl-r =strftime("%Y-%m-%d")<CR>
```

Verified: this inserted `2026-08-26` — whatever the actual current date is, computed at the moment of the keystroke, not hand-typed and immediately stale.

**Insert an incrementing counter**, backed by a small function in your vimrc:

```vim
let g:n = 0
function! NextN()
  let g:n += 1
  return g:n
endfunction
```

Then, repeatedly, in Insert mode:

```
Ctrl-r =NextN()<CR>
```

Each invocation returns the next integer — verified across two calls, producing `1` then `2`. This is the practical building block behind "renumber this list as I type" workflows that don't require a separate `:s` pass afterward.

> **Coming from a modeless editor:** this is roughly the same idea as a snippet engine's computed placeholder (`${1:$CURRENT_DATE}` in some snippet syntaxes) — except it's not a snippet feature bolted onto Vim, it's a register like any other, which is why it composes with everything else registers compose with (macros, `.`, visual-mode operations that read a register).

## From Command-line mode

`Ctrl-r =` works identically at the `:` and `/` prompts — useful for building a command or pattern out of a computed value rather than retyping it:

```
:s/foo/Ctrl-r =expand('%:t')<CR>/
```

Inserts the current file's basename (via `expand('%:t')`) directly into the substitution's replacement text at the cursor position in the command line, before you press Enter to run it.

`\=` inside a `:s` replacement — covered in [Ch. 27](27-advanced-regex-and-substitution.md) — is the same underlying mechanism used in a different spot: both evaluate a Vimscript expression and splice in the result, one at the command line as you type it, one baked into a substitution's replacement for every match.

## Reading and writing registers from Vimscript

Every register is directly accessible as a Vimscript variable, `@{name}`, and through explicit functions when you need more control than a bare assignment gives you.

```vim
:let @a = 'some text'
:echo @a
```

`@a` reads/writes register `a` as if it were a variable — the simplest form, adequate for plain characterwise content.

```vim
:call setreg('a', 'some text')
:echo getreg('a')
```

`setreg()`/`getreg()` are the function forms, and where the real control lives — specifically the register's **type**, which a bare `@a = ...` assignment can't specify.

## Register types: characterwise, linewise, blockwise — and controlling them

Every register has a type, and the type determines how a paste behaves — inline at the cursor (characterwise), as whole new lines (linewise), or as a rectangular block across several lines (blockwise, the register-level counterpart of `Ctrl-v` Visual Block mode from [Ch. 05](05-visual-mode.md)). `setreg()`'s third argument sets it explicitly:

```vim
:call setreg('a', 'hello', 'c')
:echo getregtype('a')
```
```
v
```

```vim
:call setreg('b', "line1\nline2\n", 'l')
:echo getregtype('b')
```
```
V
```

```vim
:call setreg('c', "x\ny\nz", 'b')
:echo getregtype('c')
```
```
^V1
```

`v`/`c` is characterwise, `V`/`l` is linewise, `b`/`Ctrl-v` (shown as `^V`) is blockwise — and for blockwise specifically, a trailing number sets the block's fixed *width*. Verified: `setreg('a', "X\nYY\nZ", 'b')` (no width given) produces `getregtype()` of `^V2`, auto-sized to the longest line (`YY`); `setreg('a', "X\nYY\nZ", 'b5')` forces `^V5` regardless of content width, padding shorter lines with spaces on paste.

The type isn't cosmetic — it changes what `p` actually does. Verified concretely: setting register `a` to `"X\nY\nZ"` with type `b` (blockwise), then pasting with `"ap` after the cursor's first column on a 3-line buffer of `aaa`/`bbb`/`ccc`, produced:

```
aXaa
bYbb
cZcc
```

The same register content set with type `l` (linewise) instead would have inserted `X`, `Y`, `Z` as three whole new lines below the cursor's line rather than splicing into each existing line — same text, completely different paste behavior, purely because of the type. This matters most when you're building register content programmatically (a script that assembles a block of text to paste in) — get the type wrong and the paste is syntactically valid but structurally nonsense.

## The black-hole register: `"_`

[Ch. 07](07-registers-yank-and-paste.md) named "not knowing which register your last delete landed in" as the most common paste bug in Vim: every `d`, `c`, and `x` writes to the unnamed register by default, silently overwriting whatever you'd just yanked — so a `dd` between a `yy` and a `p` replaces the very thing you meant to paste.

`"_` is the fix: the **black-hole register**. Anything deleted into it is discarded — it doesn't get stored anywhere, and critically, it doesn't touch the unnamed register either, so whatever you yanked earlier survives.

Verified directly, starting with the cursor on line 1 (as it is right after opening the file):

```vim
yy          " yank "keep this" — unnamed register now holds it
j"_dd       " delete the next line into the black hole
gg
p           " paste — still "keep this", untouched
```

Given a buffer of `keep this` / `delete this`, this sequence produced:

```
keep this
keep this
```

The deleted line (`delete this`) is simply gone — not in any register, not recoverable — and the unnamed register held `keep this` throughout, exactly as it did right after the `yy`, because `"_dd` never wrote to it. Compare a plain `dd` in the same spot: it would have overwritten the unnamed register with `delete this`, and the final `p` would have pasted the wrong thing.

The practical rule: any time you're deleting text specifically *to discard it* — clearing a line before typing something else, deleting a selection you don't want to remember — prefix the operator with `"_` rather than leaving it to write over a register you might still need. It costs two extra keystrokes and eliminates an entire category of "wait, why did my paste just insert the wrong thing" moments.

---

## Rules of thumb

- `Ctrl-r =` in Insert or Command-line mode evaluates a Vimscript expression and inserts the result — the general escape hatch for "I need a computed value here."
- `\=` in a `:s` replacement ([Ch. 27](27-advanced-regex-and-substitution.md)) is the same mechanism, applied per-match instead of once.
- `@a = 'text'` is the simple register write; `setreg()`/`getreg()` are the ones that let you control the type.
- A register's type (`v`/`c` char, `V`/`l` line, `b`/block, with an optional forced width on block) determines what `p` actually does — get it wrong and the paste is structurally wrong even with the right text.
- `"_d` (or `"_x`, `"_c`) discards text without touching the unnamed register — use it any time you're deleting something you don't want to remember.
- Building register content from a script? Set the type explicitly with `setreg()`'s third argument — don't rely on whatever type happens to fall out of string concatenation.

---

*Previous: [30 — Performance and large files](30-performance-and-large-files.md) · Next: [32 — Debugging your vimrc](32-debugging-your-vimrc.md)*
