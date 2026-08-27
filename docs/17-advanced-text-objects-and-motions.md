# 17 — Advanced text objects and motions

*After this chapter you reach for a text object instead of visually selecting, even for prose, matched pairs, and arbitrary search patterns.*

---

## The general principle

[Ch. 04](04-operators-and-text-objects.md) covered the core grammar — operator + motion, `iw`/`aw`/`i(`/`a{`. The habit worth building on top of that grammar: **any time you find yourself moving the cursor to the start of something, then visually selecting to its end, then operating** — stop. There is almost certainly a text object that does it in one step. This chapter is the rest of the object/motion vocabulary: sentences, paragraphs, matched pairs beyond brackets, and — the most underused of the set — the next search match itself as an object.

---

## Sentences: `(` `)`, `is`, `as`

`)` moves forward one sentence, `(` moves back one. A sentence ends at `.`, `!`, or `?` followed by end-of-line, or a space/tab (optionally after closing quotes/brackets). The text objects `is` (inner sentence) and `as` (a sentence) work the way you'd expect from the `iw`/`aw` pattern: `is` excludes trailing whitespace, `as` includes it.

```
$ printf 'First one. Second one. Third one.\n' > f.txt
$ vim -Es -N -u NONE -c 'normal! fSvisc[X]' -c 'wq' f.txt
$ cat f.txt
First one. [X]
```

Cursor on the `S` of "Second", `vis` selected exactly `Second one.` — no leading or trailing space. Delete a sentence in place with `das` (removes the trailing space too, so you don't leave a double space behind), or change one with `cis`.

> **Coming from a modeless editor:** This is the same shape as double-clicking a sentence in a word processor to select it, except composable — `das`, `cis`, `yas` all just work, and you never touch the mouse.

---

## Paragraphs: `{` `}`, `ip`, `ap`

`}` and `{` jump forward/back by paragraph — a paragraph boundary is a blank line (or certain formatted lines, depending on `'paragraphs'`). `ip` (inner paragraph) selects the paragraph's lines only; `ap` (a paragraph) also swallows one trailing blank line, mirroring the `i`/`a` include-the-delimiter pattern:

```
$ printf 'Para one line one.\nPara one line two.\n\nPara two.\n' > f.txt
$ vim -Es -N -u NONE -c 'normal! gg dap' -c 'wq' f.txt
$ cat -A f.txt
Para two.$
```

`dap` from the top deleted both lines of the first paragraph **and** the blank line separating it from the second. Compare `dip`:

```
$ printf 'Para one line one.\nPara one line two.\n\nPara two.\n' > f.txt
$ vim -Es -N -u NONE -c 'normal! gg dip' -c 'wq' f.txt
$ cat -A f.txt
$
Para two.$
```

`dip` deleted only the paragraph's own lines, leaving the blank separator behind. This `i`-leaves-delimiters / `a`-consumes-delimiters split is the same rule as `iw`/`aw` and `i"`/`a"` — once you've internalized it for one object, it transfers to all of them.

Reformatting a whole paragraph with `gqap` or `gwap` is one of the most common uses of this object — see [Ch. 20](20-formatting-and-spelling.md).

---

## `%` — jump to the matching pair

`%` jumps between a bracket and its match: `(`/`)`, `[`/`]`, `{`/`}`. Put the cursor on any one of the six and `%` takes you to its partner, correctly skipping over nested pairs:

```
$ printf 'if (a && (b || c)) { x = 1; }\n' > f.txt
$ vim -Es -N -u NONE -c 'normal! f(%x' -c 'wq' f.txt
$ cat f.txt
if (a && (b || c) { x = 1; }
```

Cursor lands on the first `(`, `%` jumps to its matching `)` (the *outer* one, correctly skipping the nested `(b || c)` pair), `x` deletes it.

`%` also works as a motion for operators — `d%` deletes from an opening bracket through its match, `y%` yanks it, `v%` visually selects it. If the cursor isn't sitting on a bracket, `%` searches forward on the current line for the first one and jumps from there.

`%` with a count means something completely different: `50%` jumps to the line that's 50% of the way through the file (by line count), not a bracket match. `n%` for any count 1–100 does percentage-of-file navigation.

### Extending `%` beyond brackets

Bare `%` only knows about the characters in `'matchpairs'` (by default `(:)`, `{:}`, `[:]`). It has no idea that `<div>` matches `</div>`, or that Ruby's `if`/`end` or Vimscript's `function`/`endfunction` are a pair. Vim ships a script for this — `matchit` — that extends `%` to understand language-specific pairs (HTML/XML tags, `if`/`elsif`/`else`/`end`, and more), and lets `%` cycle through *all* the keywords in a multi-part construct, not just jump to one match. It's bundled with Vim but **not loaded by default**; enabling it is a one-line addition to your vimrc. That's plugin-adjacent territory covered properly in [Ch. 23](23-the-plugin-ecosystem.md) — the thing to know here is that bare `%` is bracket-only, and the fix is a bundled script away, not a third-party dependency.

---

## `gn` / `gN` — the next search match as a text object

This is the most underused motion in the set. `gn` selects the next match of the current search pattern as a text object — meaning it composes with every operator, and, critically, with **the dot command**.

Search for something with `/`, then `cgn` changes the next match in one motion:

```
$ printf 'foo bar foo baz foo\n' > f.txt
$ vim -Es -N -u NONE -c '/foo' -c 'normal! cgnXX' -c 'wq' f.txt >/dev/null 2>&1
$ cat f.txt
XX bar foo baz foo
```

The payoff is repeatability. `cgn` is a change, so `.` repeats it — and because `cgn` searches for the *next* match from the cursor each time, pressing `.` again finds and changes the next occurrence without any further searching:

```
$ printf 'foo bar foo baz foo\n' > f.txt
$ vim -Es -N -u NONE -c '/foo' -c 'normal! cgnXX' -c 'normal! ..' -c 'wq' f.txt >/dev/null 2>&1
$ cat f.txt
XX bar XX baz XX
```

One `cgnXX<Esc>` plus two `.` presses changed all three matches. This is the single-purpose alternative to `:%s/foo/XX/g` for cases where the replacement isn't uniform — you want to eyeball each match (or make a different edit at each one) rather than blindly substitute. It also composes with visual selection: `gn` alone (without an operator) visually selects the next match, so `vgn` or just using it after `v` works the way any other object does.

`gN` is the same idea searching backward, matching the `n`/`N` search-direction convention from [Ch. 06](06-search.md).

> **Coming from a modeless editor:** This is close to "Find Next" + manual multi-cursor editing, except each `.` is exact repetition of the last change rather than a fresh cursor you have to re-edit — closer to VS Code's "next occurrence" plus repeat-last-action than to true multi-cursor.

---

## `ge` / `gE` — backward to end of word

`b`/`B` move backward to the *start* of a word; `ge`/`gE` move backward to the **end** of the previous word — the one motion in the `w`/`b`/`e` family that has no forward-direction mirror without the `g` prefix (`e` already covers "forward to end of word"). It fills a real gap: reaching the end of the previous word without landing on its first character.

```
$ printf 'one two three\n' > f.txt
$ vim -Es -N -u NONE -c 'normal! $geD' -c 'wq' f.txt
$ cat f.txt
one tw
```

Cursor starts at end of line (on the `e` of "three"), `ge` moves back to the end of the *previous* word (the `o` of "two"), and `D` deletes from there to end of line, inclusive. This composes with operators the same as any motion: `dge`, `cge`, `yge`.

---

## Counts multiply text objects, not just motions

A count in front of a text object expands its scope by that many enclosing levels or repetitions — not "select N words" the way you might first guess, but "select N *levels* of the object." For paired objects this means "go out N levels of nesting":

```
$ printf '(a (b (c) d) e)\n' > f.txt
$ vim -Es -N -u NONE -c 'normal! fc2di)' -c 'wq' f.txt
$ cat f.txt
(a () e)
```

Cursor lands on `c`, inside the innermost `()`. `1i)` (the default) would delete just `c`. `2i)` goes out one more level — to the parentheses containing `b (c) d` — and deletes *that* pair's contents, leaving the innermost `()` empty and the outer structure intact. This is the fast way to "delete the third-level-out argument list" or "select the function body two braces up" without manually navigating out level by level with repeated `%` or visual mode adjustments.

Counts work the same way on word and quote objects too: `2iw` selects a word plus the whitespace/punctuation run after it (effectively `iw` + the next `iw`), and `2i"` on adjacent quoted strings steps out to the next enclosing pair if nested.

---

## Rules of thumb

- Before reaching for `v` and manually selecting, ask "is there a text object for this" — sentences, paragraphs, brackets, and search matches all have one.
- `is`/`as` and `ip`/`ap` follow the same include/exclude-delimiter split as every other `i`/`a` pair: `i` stays inside, `a` eats the surrounding whitespace or blank line too.
- `%` only knows `()`/`{}`/`[]` out of the box — reach for `matchit` ([Ch. 23](23-the-plugin-ecosystem.md)) for tag and keyword pairs.
- `cgn` + `.` is the tool for "change each occurrence, but let me look at it first" — faster than `:%s` when the replacement isn't mechanical, and faster than hand-navigating to each match.
- `gn`/`gN` operate on the *current search pattern* — set it with `/` or `*` before using them.
- `ge`/`gE` is the backward-to-end-of-word motion that fills the gap `b` and `e` leave.
- A count on a paired text object (`2i)`, `3i}`) steps outward N enclosing levels, not "N of the object."

---

*Previous: [16 — Regular expressions in Vim](16-regular-expressions-in-vim.md) · Next: [18 — Multi-file operations](18-multi-file-operations.md)*
