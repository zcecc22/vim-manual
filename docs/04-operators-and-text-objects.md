# 04 — Operators and text objects

*After this chapter you know the actual grammar underneath fluent Vim — operator + motion/text-object = action — and can compose `d c y gu gU g~ =` with any motion or text object instead of memorizing commands one at a time.*

---

## The grammar: operator + motion = action

This is the payoff promised in [Ch. 01](01-orientation.md). An **operator** is a command that needs something to act on. A **motion** ([Ch. 02](02-basic-motions.md)) is that something. Combine them and you get an action covering exactly the range the motion would have moved over — no more, no less.

```
{operator}{motion}
```

```
$ printf 'the quick brown fox\n' > f.txt
$ vim -Es -c 'normal! dw' -c 'wq' f.txt
$ cat f.txt
quick brown fox
```

`d` is the delete operator. `w` is "next word." `dw` deletes exactly what `w` would have moved over. This is the entire idea, and it generalizes completely: any operator below works with any motion from Ch. 02, and later, with any text object in this chapter.

| Operator | Effect |
|---|---|
| `d` | delete |
| `c` | change (delete, then enter Insert mode) |
| `y` | yank (copy) — see [Ch. 07](07-registers-yank-and-paste.md) |
| `gu` | lowercase |
| `gU` | uppercase |
| `g~` | toggle case |
| `=` | reindent (via `equalprg`/built-in indent rules) |

```
$ printf 'the quick brown fox\n' > f.txt
$ vim -Es -c 'normal! wwd$' -c 'wq' f.txt
$ cat f.txt
the quick 
$ printf 'the quick brown fox\n' > f.txt
$ vim -Es -c 'normal! cwslow' -c 'wq' f.txt
$ cat f.txt
slow quick brown fox
```

`d$` deletes from the cursor to end of line — the same range `$` alone would have moved to. `cw` deletes the word under the cursor and drops you into Insert mode to type its replacement, in one command.

Case operators follow the identical pattern:

```
$ printf 'hello world\n' > f.txt
$ vim -Es -c 'normal! gUiw' -c 'wq' f.txt
$ cat f.txt
HELLO world
$ printf 'Hello world\n' > f.txt
$ vim -Es -c 'normal! g~iw' -c 'wq' f.txt
$ cat f.txt
hELLO world
```

(`iw` is a text object, covered next — the point here is that `gU`, `gu`, and `g~` take a target exactly like `d` and `c` do.)

> **Coming from a modeless editor:** this is the actual structural difference, not a style preference. Your old editor has a fixed set of commands — delete-word, delete-line, uppercase-selection — each independently implemented and independently bound. Vim has a small set of operators and a large, open set of motions/text-objects, and *every* operator works with *every* one of them automatically. Learning one new motion instantly adds N new commands, where N is the number of operators you already know. This is why Vim users' command vocabulary grows faster than the number of things they've memorized.

---

## Doubling an operator acts linewise

Every operator, doubled, acts on the *whole current line* (or `{count}` lines):

```
$ printf 'a\nb\nc\n' > f.txt
$ vim -Es -c 'normal! ggdd' -c 'wq' f.txt
$ cat f.txt
b
c
$ printf 'a\nb\nc\n' > f.txt
$ vim -Es -c 'normal! ggccX' -c 'wq' f.txt
$ cat f.txt
X
b
c
```

`dd` deletes the current line. `cc` clears the current line and enters Insert mode (this is what `S` from [Ch. 03](03-insert-mode-and-basic-edits.md) is shorthand for). `yy` yanks the current line. The pattern `{op}{op}` for "whole line" is consistent across every operator, including `gUU`/`guu` for whole-line case changes.

---

## Text objects: `iw aw i" a"` and friends

A motion moves *to* a place. A **text object** describes a *region* — "this word," "this quoted string," "these parentheses" — regardless of where inside it the cursor currently sits. Text objects only make sense as operator targets (and Visual-mode selections, [Ch. 05](05-visual-mode.md)); there's no bare "move to this text object" equivalent.

Every text object comes in two flavors:

- **`i` (inner)** — the contents only, excluding delimiters/whitespace.
- **`a` (a/around)** — the contents *plus* delimiters and/or one side of surrounding whitespace.

```
$ printf 'foo bar baz\n' > f.txt
$ vim -Es -c 'normal! wdiw' -c 'wq' f.txt
$ cat f.txt
foo  baz
$ printf 'foo bar baz\n' > f.txt
$ vim -Es -c 'normal! wdaw' -c 'wq' f.txt
$ cat f.txt
foo baz
```

`diw` deleted just `bar`, leaving both surrounding spaces (`foo` `␣␣` `baz` — a visible double space). `daw` deleted `bar` *and* one adjacent space, leaving a single clean gap. This is the general rule for every `i`/`a` pair: `i` never touches whitespace or delimiters, `a` cleans up after itself so you don't have to manually fix spacing afterward.

| Text object | Selects |
|---|---|
| `iw` / `aw` | inner word / a word (+ trailing whitespace) |
| `i"` / `a"` | inside quotes / quotes included |
| `i(` / `a(` (aliases: `ib`/`ab`) | inside parens / parens included |
| `i{` / `a{` (aliases: `iB`/`aB`) | inside braces / braces included |
| `i[` / `a[` | inside brackets / brackets included |
| `it` / `at` | inside an XML/HTML tag / tag included |
| `ip` / `ap` | inner paragraph / a paragraph (+ trailing blank line) |

```
$ printf 'say "hello world" now\n' > f.txt
$ vim -Es -c 'normal! fhdi"' -c 'wq' f.txt
$ cat f.txt
say "" now
$ printf 'say "hello world" now\n' > f.txt
$ vim -Es -c 'normal! fhda"' -c 'wq' f.txt
$ cat f.txt
say now
```

Note that the cursor only needs to be **anywhere inside** the object — `fh` just lands somewhere in the middle of `hello world`, not at either edge, and `di"`/`da"` still find the enclosing quotes correctly. This is the real strength of text objects over hand-aimed motions: you don't need to know exactly where the boundaries are, only that you're inside the thing you want.

```
$ printf 'call(foo, bar)\n' > f.txt
$ vim -Es -c 'normal! f,di(' -c 'wq' f.txt
$ cat f.txt
call()
$ printf 'call(foo, bar)\n' > f.txt
$ vim -Es -c 'normal! f,da(' -c 'wq' f.txt
$ cat f.txt
call
```

`ci(` (change inside parens) on a function call is one of the single most common real edits in programming — clear the arguments and retype them without touching the call itself.

Brace/tag objects nest across lines correctly:

```
$ printf 'if (x) {\n  y();\n}\n' > f.txt
$ vim -Es -c 'normal! Gdi{' -c 'wq' f.txt
$ cat f.txt
if (x) {
}
```

Starting from the closing `}` on the last line, `di{` still found and cleared the entire block body.

```
$ printf '<div>hello</div>\n' > f.txt
$ vim -Es -c 'normal! fhdit' -c 'wq' f.txt
$ cat f.txt
<div></div>
$ printf '<div>hello</div>\n' > f.txt
$ vim -Es -c 'normal! fhdat' -c 'wq' f.txt
$ cat f.txt

```

`dit` cleared the tag's contents; `dat` removed the whole element, tags included, leaving an empty line.

`ip`/`ap` work over whole paragraphs (contiguous non-blank lines) the same way `iw`/`aw` work over words:

```
$ printf 'para one line one\npara one line two\n\npara two\n' > f.txt
$ vim -Es -c 'normal! ggdip' -c 'wq' f.txt
$ cat f.txt

para two
```

`dip` from anywhere in the first paragraph deleted both its lines, leaving the blank separator and the second paragraph untouched.

> ⚠️ **Gotcha:** `i(`/`a(` and friends require the cursor to be **inside** the bracket pair (or before its opening bracket, on the same nesting level) — if the cursor is past the closing bracket, or in a sibling pair, Vim looks for the nearest enclosing pair, which may not be the one you meant in deeply nested code. When in doubt, land the cursor unambiguously inside the target region first.

More text objects — sentences, `%`-based matching, tag/bracket motions beyond the basics — are covered in [Ch. 17](17-advanced-text-objects-and-motions.md). The ones above cover the large majority of real editing.

---

## Counts combine with both operator and motion

A count before the operator, before the motion, or on both, all multiply together:

```
$ printf 'one two three four\n' > f.txt
$ vim -Es -c 'normal! d2w' -c 'wq' f.txt
$ cat f.txt
three four
$ printf 'one two three four\n' > f.txt
$ vim -Es -c 'normal! 2dw' -c 'wq' f.txt
$ cat f.txt
three four
```

`d2w` and `2dw` are equivalent here — both delete two words. This holds generally: `{n1}{op}{n2}{motion}` deletes `n1 × n2` repetitions of the motion. It's rarely useful to split a count across both positions deliberately, but knowing they multiply explains behavior you'll otherwise find surprising.

```
$ printf 'a\nb\nc\nd\ne\n' > f.txt
$ vim -Es -c 'normal! gg3dd' -c 'wq' f.txt
$ cat f.txt
d
e
```

`3dd` (doubled operator, with a count) deletes three whole lines starting at the cursor — the linewise doubling rule and the count rule compose exactly as you'd predict.

---

## Rules of thumb

- Learn operators and motions/text-objects as two separate, independently-growing vocabularies — every new one you learn multiplies against everything you already know.
- Prefer a text object over a hand-aimed motion whenever you're editing "the thing the cursor happens to be inside" — `ci"`, `daw`, `di(` — rather than counting characters or words to a delimiter.
- `i` never touches delimiters/whitespace; `a` does and cleans up after itself. Default to `a` when you want the whitespace gap to look right afterward.
- Doubling an operator (`dd cc yy guu`) means "the whole current line(s)" — a count before the doubled operator (`3dd`) extends that to multiple lines.
- `ci(` / `ci"` / `ci{` for "clear this argument list / string / block and retype it" is one of the highest-value single idioms in this manual — build it into reflex.
- When a bracket text object grabs the wrong pair, it's almost always because the cursor was outside the intended nesting level — reposition, don't fight it.

---

*Previous: [03 — Insert mode and basic edits](03-insert-mode-and-basic-edits.md) · Next: [05 — Visual mode](05-visual-mode.md)*
