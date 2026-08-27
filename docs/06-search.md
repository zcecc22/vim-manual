# 06 — Search

*After this chapter you can search forward and backward, jump between matches, search for the word under your cursor with a single keystroke, and land the cursor precisely relative to a match using search offsets.*

---

## `/` and `?`

`/` searches forward, `?` searches backward, both from the cursor position. Type the pattern and press Enter.

```vim
/needle
?needle
```

Search is a **motion** — it obeys the operator grammar from [Ch. 04](04-operators-and-text-objects.md) exactly like `w` or `f{char}` does. `d/needle<CR>` deletes from the cursor up to (not including) the next match of `needle`; `y?foo<CR>` yanks backward to the previous `foo`. This is one of the most useful facts in this chapter: you rarely need to search *and then* separately operate — you compose the operator with the search directly.

Search wraps around the end (or start) of the file by default (`wrapscan`, on by default) — searching forward from the last match on screen finds the *first* match in the file, not "no more matches." A message like `search hit BOTTOM, continuing at TOP` in the status line tells you this happened.

---

## `n` and `N`: repeat the last search

`n` repeats the last search in the *same* direction it was originally issued; `N` repeats it in the *opposite* direction. Direction here means "the direction of the search command," not "forward"/"backward" absolutely — after a `?` search, `n` continues backward and `N` goes forward.

```
$ printf 'foo bar foo baz foo\n' > f.txt
$ vim -Es -c 'execute "normal! /foo\<CR>"' -c 'normal! n' -c 'normal! i|' -c 'wq' f.txt
$ cat f.txt
foo bar foo baz |foo
```

Cursor started on the first `foo`. `/foo<CR>` found the second occurrence; `n` repeated forward to the third. Two searches, two matches advanced — `n` is the workhorse once you know your pattern is right.

```
$ printf 'foo bar foo baz foo\n' > f.txt
$ vim -Es -c 'execute "normal! /foo\<CR>"' -c 'normal! N' -c 'normal! i|' -c 'wq' f.txt
$ cat f.txt
|foo bar foo baz foo
```

Same starting search, but `N` (opposite direction) went *backward* from the second match — wrapping around to the first `foo` again, since there's nothing earlier in the file. This confirms `N` genuinely reverses direction rather than just "undoing" the last `n`.

---

## `*` and `#`: search for the word under the cursor

`*` searches forward for the next whole-word occurrence of whatever word the cursor is on, without you typing anything. `#` does the same, searching backward.

```
$ printf 'foo bar\nbar foo\n' > f.txt
$ vim -Es -c 'execute "normal! gg*"' -c 'normal! i|' -c 'wq' f.txt
$ cat f.txt
foo bar
bar |foo
```

Cursor on `foo` (line 1), `*` jumped straight to the next `foo` (line 2) — no need to type the search pattern by hand. This is enormously faster than `/` for the extremely common case of "find the next use of this identifier" while reading code.

`*` matches **whole words only** by default — searching for `foo` will not match inside `foobar`. Lowercase `g*`/`g#` are the unanchored variants: they match the word as a substring anywhere, so `g*` on `foo` would also match inside `foobar`. Reach for `g*` specifically when you want partial matches (finding all uses of a prefix, for instance); default to `*` otherwise, since whole-word matching is almost always what you actually want when jumping between uses of an identifier.

---

## Incremental search and highlighting

Two options control what you see *while* searching and *after*:

```vim
set incsearch   " move the cursor to the match as you type the pattern, before pressing Enter
set hlsearch    " highlight every match in the file after a search completes
```

With `incsearch` on, the cursor previews the first match live as you type — you see whether your pattern is right before committing to it, which catches typos and overly broad patterns before they matter. With `hlsearch` on, every occurrence in the visible buffer stays highlighted until your next search (or until you clear it).

```vim
:nohlsearch    " or its common abbreviation, :noh — clear highlighting without starting a new search
```

Neither option is on by default in a stock `vim` (versus `vim -N` distro defaults, which often enable both) — see [Ch. 11](11-vimrc-and-options.md) for setting them in your `.vimrc`. Both are worth turning on immediately; there's essentially no downside.

> ⚠️ **Gotcha:** with `hlsearch` on, old matches stay highlighted indefinitely after you've moved on to unrelated editing — it's easy to forget a search is still "active" and be confused by highlighted text that has nothing to do with what you're currently doing. `:noh` is worth a muscle-memory mapping (many `.vimrc`s bind it to a single leader key) specifically because you'll want it often.

---

## Search offsets: landing precisely relative to a match

Appending `/{offset}` (for `/` searches) or `?{offset}` (for `?` searches) after the pattern moves the cursor to a position *relative to the match*, not onto the match itself.

| Offset | Effect |
|---|---|
| `/pattern/e` | land on the **e**nd of the match instead of its start |
| `/pattern/e+2` | two characters past the end of the match |
| `/pattern/s-1` or `/pattern/-1` | one character before the **s**tart of the match |
| `/pattern/+1` | start of the line *below* the matching line |
| `/pattern/-2` | start of the line two above the matching line |

```
$ printf 'foo bar baz\n' > f.txt
$ vim -Es -c 'execute "normal! /bar/e\<CR>"' -c 'normal! a|' -c 'wq' f.txt
$ cat f.txt
foo bar| baz
```

`/bar/e` landed the cursor on the last character of `bar` (the `r`), rather than the first character (`b`), which is where a bare `/bar` would have landed. This is what makes search directly composable with operators for "up to and including a marker": `d/bar/e<CR>` deletes through the end of the match, not stopping just before it.

```
$ printf 'find me\nnext line\nanother\n' > f.txt
$ vim -Es -c 'execute "normal! /find/+1\<CR>"' -c 'normal! I|' -c 'wq' f.txt
$ cat f.txt
find me
|next line
another
```

`/find/+1` matched `find` on line 1 but landed the cursor at the *start of line 2* — a line-offset, not a character-offset, since the number stands alone without `s`/`e`. This is the search equivalent of "find this marker, then act starting one line after it," useful for jumping past a header or a known landmark line.

---

## A preview of patterns

Everything above works with **literal text** as the pattern, but `/` and `?` accept full Vim regular expressions — `/^func` anchors to the start of a line, `/foo\|bar` matches either alternative, `/\d\+` matches one or more digits. Vim's regex syntax has its own escaping rules that differ from PCRE in ways that surprise people coming from other tools (plain `(` and `)` are literal by default; you write `\(` and `\)` for grouping, unless you opt into "very magic" mode). That's substantial enough to earn its own chapter — [Ch. 16](16-regular-expressions-in-vim.md) covers it properly. For now, know that literal-text search is only the simplest case, not the ceiling.

---

## Rules of thumb

- Compose search directly with an operator (`d/pattern<CR>`, `y?pattern<CR>`) instead of searching first and operating second — it's one command, not two.
- `*`/`#` for "jump to another use of this identifier," typed with zero keystrokes for the pattern itself. Reach for `/` only when the target isn't already under your cursor.
- Turn on `incsearch` and `hlsearch` in your `.vimrc` — there's no real downside, and `incsearch` alone will save you from committing to wrong patterns.
- Map `:noh` to something short — you'll want to clear stale highlighting more often than you'd expect.
- `/pattern/e` when you want to land on (or operate through) the *end* of a match, not just its start.
- Literal-text search covers a lot, but the moment you want anchors, character classes, or alternation, that's [Ch. 16](16-regular-expressions-in-vim.md), not guesswork.

---

*Previous: [05 — Visual mode](05-visual-mode.md) · Next: [07 — Registers, yank, and paste](07-registers-yank-and-paste.md)*
