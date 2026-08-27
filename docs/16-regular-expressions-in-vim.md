# 16 — Regular expressions in Vim

*After this chapter you can read and write Vim regex patterns without guessing which characters need a backslash, and you know why patterns copied from grep or your language's regex library silently misbehave.*

---

## Vim regex is not PCRE

This is the single biggest regex gotcha in Vim, and it bites everyone coming from grep, Perl, Python, JavaScript, or any PCRE-flavored engine. In Vim's **default magic mode**, the metacharacters you'd expect to be special — `(`, `)`, `|`, `+`, `?`, `{` — are **literal characters**. To use them as metacharacters, you escape them with a backslash. This is backwards from almost every other regex engine you've used.

> ⚠️ **Gotcha:** `(foo|bar)` in default magic mode matches the **literal text** `(foo|bar)` — parentheses, pipe, and all. It does not group or alternate anything.

```
$ printf 'foo(bar) baz\n' > f.txt
$ vim -Es -u NONE -c 's/(bar)/X/' -c 'wq' f.txt
$ cat f.txt
fooX baz
```

The pattern `(bar)` matched the literal substring `(bar)` — parens included — and replaced it. Nothing was grouped. Compare the version with grouping and alternation done Vim's way:

```
$ printf 'foobar foo bar baz\n' > f.txt
$ vim -Es -u NONE -c 's/\(foo\|bar\)/X/g' -c 'wq' f.txt
$ cat f.txt
XX X X baz
```

`\(...\)` groups, `\|` alternates. This single fact — that Vim's *default* magic setting requires backslashes on the metacharacters PCRE treats as bare — explains most "my regex doesn't work in Vim" confusion. The fix isn't to memorize more escapes; it's to switch magic levels, covered next.

---

## The four magic levels

Vim's regex engine has a knob, `'magic'`, plus two escape prefixes that override it per-pattern. Together they give four effective levels, from "everything is literal" to "everything is a metacharacter unless escaped" — the PCRE-like end of the spectrum:

| Level | Prefix | What's special without a backslash |
|---|---|---|
| very nomagic | `\V` | Only `\` itself. Every other character, including `.` `*` `[`, is literal. |
| nomagic | `\M` (or `set nomagic`) | `^` `$` only. |
| magic (default) | `\m` (or `set magic`, the default) | `.` `*` `[` `]` `^` `$` — but **not** `(` `)` `|` `+` `?` `{` `}` |
| very magic | `\v` | Everything: `(` `)` `|` `+` `?` `{` `}` `=` `<` `>` and more, all bare |

`\v`, `\V`, `\m`, `\M` are **prefixes you put at the start of a pattern**, not persistent settings — they apply to that one pattern only, overriding whatever `'magic'` currently is. This is different from `\c`/`\C` (case, below), which behave the same way but for a different axis.

For anyone coming from another language, **`\v` is the one to reach for**. It gets you closest to familiar PCRE-style syntax:

```
$ printf 'foobar foo bar baz\n' > f.txt
$ vim -Es -u NONE -c 's/\v(foo|bar)/X/g' -c 'wq' f.txt
$ cat f.txt
XX X X baz
```

Same result as the `\(...\)\|` version above, but readable if you already know PCRE. Many experienced Vim users start every nontrivial pattern with `\v` for exactly this reason and never touch default-magic grouping syntax again.

> **Coming from a modeless editor (VS Code, Sublime, etc.):** Those editors' "regex search" is JS or PCRE-flavored by default. If you're pasting a pattern from a VS Code search box into Vim's `:s`, prefix it with `\v` first — it will very likely need at least that to behave the same way.

---

## `\v` is not a free pass to PCRE — angle brackets are the trap

Very magic mode makes `(`, `)`, `|`, `+`, `?`, `{`, `}` bare metacharacters. It also makes `<` and `>` bare — but not as literal angle brackets. They become **word-boundary anchors**, the very-magic spelling of `\<` and `\>` (see Anchors, below):

```
$ printf 'cat category concatenate\n' > f.txt
$ vim -Es -u NONE -c 's/\v<cat>/X/g' -c 'wq' f.txt
$ cat f.txt
X category concatenate
```

`\v<cat>` matched only the standalone word `cat`, not `category` or `concatenate` — exactly like `\<cat\>` in default magic. If you actually want literal angle brackets — matching HTML tags, say — you must escape them, even inside `\v`:

```
$ printf '<a><b>\n' > f.txt
$ vim -Es -u NONE -c 's/\v\<.{-}\>/X/' -c 'wq' f.txt
$ cat f.txt
X<b>
```

> ⚠️ **Gotcha:** In very magic mode, `<` and `>` are anchors, not brackets. A pattern like `\v<div class="(\w+)">` written expecting PCRE semantics will not match a literal `<div...>` tag — it'll be interpreted (partly) as word boundaries. Escape them: `\v\<div class="(\w+)"\>`.

---

## Character classes

Vim's shorthand classes work in both default magic and very magic (they're one of the few things that don't change between levels, since they already start with `\`):

| Class | Meaning | Negation |
|---|---|---|
| `\d` | digit `[0-9]` | `\D` — non-digit |
| `\w` | word character `[0-9A-Za-z_]` | `\W` — non-word |
| `\s` | whitespace (space, tab) | `\S` — non-whitespace |
| `\a` | alphabetic | `\A` — non-alphabetic |
| `\l` | lowercase letter | `\L` — non-lowercase |
| `\u` | uppercase letter | `\U` — non-uppercase |
| `\x` | hex digit | `\X` — non-hex-digit |

```
$ printf 'abc123 def456\n' > f.txt
$ vim -Es -u NONE -c 's/\d\+/N/g' -c 'wq' f.txt
$ cat f.txt
abcN defN
```

```
$ printf 'abc123\n' > f.txt
$ vim -Es -u NONE -c 's/\D\+/X/' -c 'wq' f.txt
$ cat f.txt
X123
```

Bracket expressions `[...]` also work as you'd expect from POSIX/PCRE, unchanged across magic levels: `[abc]`, `[^abc]`, `[a-z]`, `[0-9]`.

---

## Anchors

| Anchor | Meaning |
|---|---|
| `^` | start of line (only special at pattern start; literal elsewhere in magic mode) |
| `$` | end of line (only special at pattern end) |
| `\<` | start of word |
| `\>` | end of word |
| `\%^` | start of buffer |
| `\%$` | end of buffer |

`\<` and `\>` are the workhorse for "whole word, not substring":

```
$ printf 'cat category concatenate\n' > f.txt
$ vim -Es -u NONE -c 's/\<cat\>/X/g' -c 'wq' f.txt
$ cat f.txt
X category concatenate
```

Without the boundaries, `s/cat/X/g` would also mangle `category` and `concatenate`.

---

## Quantifiers

Same story as grouping: in default magic, most quantifiers need a backslash.

| Meaning | Default magic | Very magic |
|---|---|---|
| 0 or more | `*` (bare) | `*` |
| 1 or more | `\+` | `+` |
| 0 or 1 | `\?` or `\=` | `?` or `=` |
| exactly n | `\{n}` | `{n}` |
| n to m | `\{n,m}` | `{n,m}` |
| n or more | `\{n,}` | `{n,}` |
| non-greedy variant | append `-`, e.g. `\{-}` | `{-}` |

`*` is the one quantifier that's bare even in default magic — a historical carryover from `vi`. Everything else in the `{}`/`+`/`?` family needs the backslash unless you're in `\v`.

```
$ printf 'aaaa\n' > f.txt
$ vim -Es -u NONE -c 's/a\{2,3}/X/' -c 'wq' f.txt
$ cat f.txt
Xa
```

### Greedy by default — `\{-}` for non-greedy

Like most regex engines, Vim's quantifiers are greedy: `.*` grabs as much as it can.

```
$ printf '<a><b>\n' > f.txt
$ vim -Es -u NONE -c 's/<.*>/X/' -c 'wq' f.txt
$ cat f.txt
X
```

`<.*>` swallowed both tags — `<a><b>` — into one match. Use `\{-}` (or `{-}` in `\v`) for a non-greedy match, Vim's equivalent of PCRE's `.*?`:

```
$ printf '<a><b>\n' > f.txt
$ vim -Es -u NONE -c 's/<.\{-}>/X/' -c 'wq' f.txt
$ cat f.txt
X<b>
```

There's no bare `?` suffix for non-greedy the way PCRE has `*?`/`+?` — `\{-}` (zero or more, non-greedy) and `\{-1,}` (one or more, non-greedy) are the idioms.

---

## Grouping and backreferences

`\(...\)` (or `(...)` in `\v`) captures a group; `\1` through `\9` refer back to it, both inside the pattern and in the replacement.

```
$ printf 'hello hello world world foo bar\n' > f.txt
$ vim -Es -u NONE -c 's/\(\w\+\) \1/DUP/g' -c 'wq' f.txt
$ cat f.txt
DUP DUP foo bar
```

`\(\w\+\) \1` matches any word immediately followed by a space and the same word again — classic duplicate-word detection. In the replacement side of `:s`, the same `\1` syntax refers to the same captures (see [Ch. 09](09-substitution-and-command-line-mode.md) for `:s` basics):

```vim
:s/\(\w\+\)@\(\w\+\)\.com/\2 at \1/
```

If you don't need the capture, `\%(...\)` groups without capturing — useful when you want alternation or repetition scoped without burning a numbered group:

```vim
:s/\v\%(foo|bar)baz/X/g
```

---

## Case sensitivity: `\c` and `\C`

Independent of `'ignorecase'`, you can force a single pattern's case sensitivity inline:

- `\c` — match case-insensitively, regardless of `'ignorecase'`.
- `\C` — match case-sensitively, regardless of `'ignorecase'`.

```
$ printf 'Hello HELLO hello\n' > f.txt
$ vim -Es -u NONE -c 'set noignorecase' -c 's/hello\c/X/g' -c 'wq' f.txt
$ cat f.txt
X X X
```

```
$ printf 'Hello HELLO hello\n' > f.txt
$ vim -Es -u NONE -c 'set ignorecase' -c 's/hello\C/X/g' -c 'wq' f.txt
$ cat f.txt
Hello HELLO X
```

`\c`/`\C` can appear anywhere in the pattern but are conventionally placed at the end. This is the fastest way to do a one-off case-sensitive or case-insensitive search without touching your `'ignorecase'` setting.

---

## PCRE → Vim cheat sheet

The constructs you'll translate most often, all three ways:

| Meaning | PCRE | Vim default magic | Vim very magic (`\v`) |
|---|---|---|---|
| any character | `.` | `.` | `.` |
| 0 or more | `*` | `*` | `*` |
| 1 or more | `+` | `\+` | `+` |
| 0 or 1 | `?` | `\?` | `?` |
| group | `(...)` | `\(...\)` | `(...)` |
| alternation | `a\|b` | `a\\|b` | `a\|b` |
| n to m reps | `{n,m}` | `\{n,m}` | `{n,m}` |
| non-greedy | `*?` | `\{-}` | `{-}` |
| word boundary | `\b` | `\<` / `\>` | `<` / `>` |
| digit / word / space | `\d \w \s` | `\d \w \s` | `\d \w \s` |
| backreference | `\1` | `\1` | `\1` |
| non-capturing group | `(?:...)` | `\%(...\)` | `%(...)` |

The row that surprises people most after they've learned to reach for `\v`: word boundaries flip from a backslash-prefixed escape (`\<`/`\>` in default magic, same as PCRE's `\b` conceptually) to *bare* characters in `\v` — which is exactly why literal `<`/`>` need escaping there.

---

## Picking a level in practice

- **Default magic, no prefix**, for quick one-off searches with `/` and `?` where you're matching mostly literal text (see [Ch. 06](06-search.md)) — no need to think about escaping if there's nothing to escape.
- **`\v`** for anything with grouping, alternation, or more than one or two quantifiers — it's the difference between `\v(foo|bar)\d+` and `\(foo\|bar\)\d\+`, and the former is what you'll actually get right on the first try.
- **`\V`** for literal text with regex-special characters in it — searching for a literal `3.14` or a chunk of code containing parens and brackets — so you don't have to escape each one by hand. In `\V`, only `\` is special.

This chapter covers the syntax; the deeper substitution-only tools — `\zs`/`\ze` to match without including part of the pattern in the replacement, and using `\=` to run an expression as the replacement — are in [Ch. 27](27-advanced-regex-and-substitution.md).

---

## Rules of thumb

- Default magic mode treats `( ) | + ? {` as **literal** — escape them to use as metacharacters. This is the opposite of PCRE and the source of most "my regex doesn't work" confusion.
- Prefix nontrivial patterns with `\v` (very magic) to get PCRE-like bare metacharacters for grouping, alternation, and quantifiers.
- In `\v`, `<` and `>` become word-boundary anchors, not literal characters — escape them as `\<`/`\>` if you mean literal angle brackets.
- `\d \w \s` and their uppercase negations work identically at every magic level.
- `*` is the one quantifier that's bare even in default magic; `\+ \? \{n,m}` need a backslash there.
- Use `\{-}` for non-greedy matching — Vim has no bare `*?`/`+?` syntax.
- `\(...\)` captures, `\1`–`\9` back-reference it; `\%(...\)` groups without capturing.
- `\c`/`\C` inline override case sensitivity for one pattern, independent of `'ignorecase'`.
- When a pasted-in regex "doesn't work," first ask whether it assumed PCRE-bare metacharacters — try wrapping it with `\v`.

---

*Previous: [15 — Macros](15-macros.md) · Next: [17 — Advanced text objects and motions](17-advanced-text-objects-and-motions.md)*
