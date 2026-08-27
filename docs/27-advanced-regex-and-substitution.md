# 27 — Advanced regex and substitution

*After this chapter you can write substitutions that touch exactly the text you mean, and drive the replacement side with real code instead of just text.*

---

## Constraining the match: `\zs` and `\ze`

[Ch. 16](16-regular-expressions-in-vim.md) covered Vim's regex syntax and the `magic` levels. This chapter assumes you're comfortable writing a pattern — the question here is narrower: once a pattern matches, which *part* of it actually gets replaced (or highlighted, or operated on)?

By default, the whole match is the whole match. `\zs` ("zero-width start") and `\ze` ("zero-width end") let you require context on either side of the text you care about without that context becoming part of the match itself. Everything before `\zs` and after `\ze` still has to be present for the pattern to match — it's just not included in what gets substituted.

```vim
:s/count=\zs\d\+/10/
```

Given `count=5 other=5`, this only touches the number that follows `count=`:

```
count=10 other=5
```

Without `\zs`, you'd need `count=\d\+` matched and then reconstruct the `count=` prefix by hand in the replacement (`count=10` written out, or `\1` capturing it). `\zs` sidesteps that entirely — the match *is* just the digits, so the replacement can be just the digits.

`\ze` does the same job at the other end. Combine them to isolate a middle section while requiring delimiters on both sides:

```vim
:s/"\zs[^"]*\ze"/\U&/
```

Given `say "hello world" now`:

```
say "HELLO WORLD" now
```

The quotes are required for the match (so it doesn't fire on unquoted text) but aren't touched — `\U&` uppercases only the captured span between them.

> **Coming from a modeless editor:** if you're used to lookaround from JavaScript or Python `re`, `\zs`/`\ze` will feel *almost* like lookaround, but it isn't — it's zero-width in the sense of "not part of the replacement," not zero-width in the sense of "not consumed during matching." For genuine lookaround (assertions that don't require the surrounding text to be contiguous with the match, or that need to *not* match), you want `\@=` and friends, next.

## Lookaround without consuming: `\@=` `\@!` `\@<=` `\@<!`

Vim has real lookaround, spelled as a suffix on a grouped subexpression:

| Syntax | Meaning |
|---|---|
| `\(atom\)\@=` | positive lookahead — atom must follow, not consumed |
| `\(atom\)\@!` | negative lookahead — atom must *not* follow |
| `\(atom\)\@<=` | positive lookbehind — atom must precede, not consumed |
| `\(atom\)\@<!` | negative lookbehind — atom must *not* precede |

Positive lookahead — match `foo` only when `bar` follows, without eating `bar`:

```vim
:s/foo\(bar\)\@=/XXX/g
```

`foobar foobaz` becomes:

```
XXXbar foobaz
```

Negative lookahead — the opposite selection:

```vim
:s/foo\(bar\)\@!/XXX/g
```

Same input, `foobar foobaz` becomes:

```
foobar XXXbaz
```

Positive lookbehind — match digits only when preceded by `$`:

```vim
:s/\(\$\)\@<=\d\+/X/g
```

`$5 and 5 and $10` becomes:

```
$X and 5 and $X
```

For most day-to-day substitutions, `\zs`/`\ze` and lookaround overlap — the `$5` example above could equally be written `:s/\$\zs\d\+/X/g`. Reach for `\zs`/`\ze` first; they're shorter and read more like the pattern's intent. Reach for lookaround when the constraint isn't adjacent to the part you're replacing, or when you need a *negative* condition — there's no `\zs`-shaped way to say "not preceded by."

## The negative-lookbehind gotcha

> ⚠️ **Gotcha:** negative lookbehind only checks the character(s) immediately behind the *start* of the match. If the first attempt fails, the engine doesn't give up — it retries starting one character later, which can match a fragment of what you meant to protect.

```vim
:s/\(\$\)\@<!\d\+/X/g
```

Given `$5 and 5 and $10`, the intent is "replace numbers not preceded by `$`." The actual result:

```
$5 and X and $1X
```

`$5` is correctly skipped. But `$10`: the match attempt starting at `1` fails the lookbehind (preceded by `$`), so the engine retries starting at `0` — preceded by `1`, not `$`, so it passes — and replaces just the `0`, leaving `$1X`. The fix is to anchor the whole number, not just its start, typically with a word boundary or by checking the lookbehind differently:

```vim
:s/\(\$\)\@<!\<\d\+\>/X/g
```

Adding `\<` (start-of-word) forces the match to begin only at a genuine number boundary, so `10` inside `$10` never gets a partial retry. This is a general lesson, not specific to this one pattern: whenever a negative assertion produces a surprising partial match, suspect retry-from-next-position, and pin the match down with a boundary.

## Running code in the replacement: `\=`

The replacement side of `:s` is normally a literal string (with a handful of special sequences like `&`, `\1`, `\U`). Prefix it with `\=` and it becomes a **Vimscript expression**, evaluated once per match and its result substituted in.

```vim
:s/\d\+/\=submatch(0)+1/g
```

`submatch(0)` is the whole match (equivalent to `&`); `submatch(1)`, `submatch(2)`, ... are the capture groups. Given `item1 item2 item3`:

```
item2 item3 item4
```

Every number in the buffer, incremented by one, computed live rather than typed out. This is the same mechanism [Ch. 31](31-expression-register-and-advanced-registers.md) uses for the expression register — `\=` in a substitution and `Ctrl-r =` in Insert mode are the same "evaluate a Vimscript expression right here" idea in two different contexts.

A practical version-bump example — combine `\zs` with `\=` to touch only the patch number:

```vim
:s/\.\zs\d\+$/\=submatch(0)+1/
```

`v1.2.9` becomes:

```
v1.2.10
```

`\zs` narrows the match to just the trailing digits; `submatch(0)` inside the expression sees only that narrowed match, so the expression doesn't need to know anything about the `v1.2.` prefix at all.

Because the replacement is a real expression, it can call any function, including your own — `\=MyFunc(submatch(1))` — which makes `\=` the escape hatch whenever the transformation you want isn't expressible as pattern-replacement text (case changes, arithmetic, lookups into a dictionary, anything with a Vimscript function already for it).

## `&` and `~`: referring to the match and the last replacement

Two shorthand items are worth knowing on the replacement side, independent of `\=`:

- **`&`** in the replacement means "the whole match" (same value as `submatch(0)`, but usable without `\=`):

  ```vim
  :s/foo/[&]/
  ```

  `foo bar` → `[foo] bar`.

- **`~`** in the replacement means "the string used in the *previous* substitution's replacement":

  ```vim
  :s/foo/bar/
  :s/baz/~/
  ```

  After the first command the replacement text `bar` is remembered. `foo baz` becomes, after both commands, `bar bar` — the second substitution reused `bar` without retyping it.

`~` is niche but shows up naturally when you're iterating on a substitution at the command line: get the replacement text right once, then reuse it against a different pattern with `~` instead of retyping.

## Non-greedy quantifiers: `\{-}`

Vim's `*` and `\+` are greedy by default — they'll consume as much as possible and only back off if the rest of the pattern demands it. `\{-}` (and `\{-n,m}` for a bounded version) is the non-greedy equivalent: match as *little* as possible.

```vim
:s/".\{-}"/X/g
```

Given `"a" "b"`, greedy `.*` between the quotes would span the entire line (`"a" "b"` matched as one string, since it's still bounded by two quote characters — the first and the last). Non-greedy stops at the first available closing quote:

```
X X
```

Two independent replacements, one per quoted span, instead of one replacement swallowing everything from the first `"` to the last. Whenever you're matching "smallest thing between two delimiters" — quotes, brackets, HTML tags — `\{-}` is almost always what you actually want, and `.*` is almost always a bug waiting to bite you on a line with more than one delimited span.

## Two worked substitutions

**Number every line**, using `\=` with `line('.')` to compute the current line number as the substitution runs:

```vim
:%s/^/\=line(".") . ". "/
```

```
apple
banana
cherry
```

becomes:

```
1. apple
2. banana
3. cherry
```

The pattern `^` matches the (zero-width) start of every line; the replacement expression runs once per line and has full access to `line('.')`, so it doesn't need any external counter.

**Collapse consecutive duplicate words** — a genuinely common real-world cleanup (pasted text, merge artifacts) — using a backreference to require the second occurrence to match the first exactly:

```vim
:s/\<\(\w\+\)\>\(\s\+\1\>\)\+/\1/g
```

```
the the quick fox fox jumps
```

becomes:

```
the quick fox jumps
```

`\(\w\+\)` captures a word; `\1` inside the pattern (not the replacement) demands the *same* word again, possibly several times (`\(\s\+\1\>\)\+`); the replacement keeps only the single captured copy. This is the pattern-language equivalent of `\zs`/`\@=` in spirit — using earlier structure to constrain what's allowed later — but via backreference rather than lookaround, which is worth recognizing as the same family of trick.

---

## Rules of thumb

- Reach for `\zs`/`\ze` first when you need to keep surrounding context out of the replacement — it's the common case and reads cleanly.
- Reach for lookaround (`\@=` `\@!` `\@<=` `\@<!`) when the constraint is negative, or isn't adjacent to what you're replacing.
- Negative lookbehind retries from the next position on failure — anchor with `\<`/`\>` if a partial match is possible.
- `\=` turns the replacement into Vimscript — use `submatch(0)`/`submatch(n)` to read the match, and call real functions instead of hand-encoding logic in regex.
- `&` is "the match" without needing `\=`; `~` is "the last replacement text," useful when iterating at the command line.
- `\{-}` is non-greedy — default to it over `.*` any time there's more than one delimited span per line.
- Test a substitution's *shape* on one line before running it with `%` across the whole buffer.

---

*Previous: [26 — Terminal and external commands](26-terminal-and-external-commands.md) · Next: [28 — Sessions and viminfo](28-sessions-and-viminfo.md)*
