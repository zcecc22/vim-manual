# 21 — Vimscript basics

*After this chapter, you can read a stranger's `.vimrc`, write a `:let`, `:if`, `:for`, or `:function` block without guessing at syntax, and know where a given snippet is meant to be typed.*

---

## Vimscript is not a toy

Vimscript (also spelled VimL, and referred to internally as `:help vim9script` for its newer dialect — not covered here since it changes syntax significantly and most plugins in the wild still target legacy Vimscript) is a full scripting language. It has variables, types, control flow, functions, closures, exceptions, and a standard library of built-in functions. Every `:` command you've typed so far — `:s`, `:g`, `:normal` — is also a Vimscript *statement*; you've been writing one-liners in this language since Ch. 09.

The difference between "typing an Ex command" and "writing Vimscript" is only one of scale. A `.vimrc` is a Vimscript program that Vim happens to execute top-to-bottom on startup ([Ch. 11](11-vimrc-and-options.md)). This chapter covers the language itself: variables, expressions, control flow, and functions. [Ch. 22](22-vimscript-in-practice.md) covers how real configs and small plugins are organized using it.

> **If you already know Python or JavaScript:** the mental model transfers almost entirely — dynamically typed variables, first-class functions, lists and dicts as the two workhorse collections, exceptions with `try`/`catch`. The friction is entirely syntactic: `:let` instead of bare assignment, `endif`/`endfor`/`endfunction` instead of braces or indentation, string concatenation with `.` instead of `+`, and a scope-prefix system ([Ch. 22](22-vimscript-in-practice.md)) with no real analog in either language.

---

## Variables and `:let`

Declare and assign with `:let`. There is no separate declaration step — first assignment creates the variable:

```vim
let count = 0
let name = "buffer"
let ratio = 0.5
```

Reassignment also uses `:let` — there's no bare `count = 1`:

```vim
let count = 0
let count += 1
let count -= 1
```

`+=`, `-=`, `*=`, `/=`, `.=` (string-append) all work, same as most C-family languages.

Unlet a variable with `:unlet`:

```vim
unlet count
```

> ⚠️ **Gotcha:** `:let x = 1` and `:let x = 1 ` (trailing space) are fine, but `:let x=1` with no spaces around `=` is a syntax error in legacy Vimscript — unlike most C-family languages, Vim requires whitespace around the assignment operator.

---

## Types

Vimscript is dynamically typed — a variable's type is a property of the value it currently holds, not of the variable. The core types:

| Type | Example | Notes |
|---|---|---|
| Number | `42`, `-3` | 64-bit integer on modern builds |
| Float | `3.14` | requires `+float` (present on virtually every modern build) |
| String | `"hello"` or `'hello'` | double-quotes support `\n`, `\t`, `\<CR>`-style escapes; single-quotes are literal |
| List | `[1, 2, 3]` | ordered, heterogeneous, mutable |
| Dictionary | `{'a': 1, 'b': 2}` | string keys only, unordered |
| Funcref | `function('SomeFunc')` | a callable value — see below |
| Boolean | — | there isn't one; `0` is false, anything else is true |

Check a value's type with `type()`, which returns a Number code (`v:t_number`, `v:t_string`, etc. are the named constants):

```vim
echo type(42)          " 0  (v:t_number)
echo type("x")         " 1  (v:t_string)
echo type([1,2])        " 3  (v:t_list)
echo type({'a':1})       " 4  (v:t_dict)
```

Verified: `type(42)` → `0`, `type(3.14)` → `5` (`v:t_float`), `type("x")` → `1`, `type([1,2,3])` → `3`, `type({'a':1})` → `4` on a real 9.1 build.

Single vs. double quotes matters more than in most languages you've used:

```vim
echo 'literal \n stays literal'
echo "this \n becomes a real newline"
```

Default to single quotes for plain text and reach for double quotes only when you need an escape sequence — it signals intent to the next reader.

---

## Strings: concatenation and no implicit coercion

Vimscript uses `.` for string concatenation, not `+` (`+` is arithmetic addition, and will coerce a string that starts with digits — `"5abc" + 1` is `6` — which is a common source of silent bugs, not a feature to lean on):

```vim
let greeting = "hello" . " " . "world"
echo greeting          " hello world
```

Verified: `"hello" . " world"` produces `hello world`. `join()` is the equivalent of `Array.join`/`str.join` for turning a List into a String:

```vim
echo join([1, 2, 3], ',')   " 1,2,3
```

Useful string functions you'll reach for constantly: `len()` (byte length — `len('héllo')` is `6`, not `5`, because `é` is two bytes in UTF-8; use `strchars()` when you want the character count), `substitute()` (a function form of `:s`), `split()`, `matchstr()`, `printf()` (familiar `%s`/`%d`-style formatting).

---

## Lists and Dictionaries

Lists are Python-list-shaped: ordered, zero-indexed, mixed-type, mutable in place.

```vim
let items = [1, 2, 3]
call add(items, 4)
echo items[0]           " 1
echo items[-1]           " 4 — negative indexing works
echo items[1:2]           " [2, 3] — slicing works, end-inclusive
```

Dictionaries are string-keyed hash maps, closer to a JS object than a Python dict in that unquoted-looking bareword-style access doesn't exist — you always use `[]` or, for identifier-shaped keys, dot access:

```vim
let config = {'width': 80, 'wrap': 1}
echo config['width']      " 80
echo config.width          " 80 — dot access works when the key is a valid identifier
let config.height = 24
```

Loop over either with `:for`:

```vim
for item in [10, 20, 30]
  echo item
endfor

for key in keys(config)
  echo key . ' = ' . config[key]
endfor
```

`items(dict)` gives `[key, value]` pairs in one pass, closer to Python's `dict.items()`:

```vim
for [key, val] in items(config)
  echo key . ' -> ' . val
endfor
```

---

## Control flow

`if`/`elseif`/`else`/`endif` — every block needs its explicit `end...` keyword, there's no braces-or-indentation option:

```vim
let n = 3
if n > 5
  echo 'big'
elseif n > 1
  echo 'medium'
else
  echo 'small'
endif
```

Verified: with `n = 3`, this echoes `medium`.

Comparison operators are what you expect (`==`, `!=`, `<`, `>`, `<=`, `>=`), plus string-specific case-sensitivity variants — `==?` (case-insensitive) and `==#` (case-sensitive, explicit) — because plain `==` on strings follows the `'ignorecase'` option by default, which is a genuine trap:

> ⚠️ **Gotcha:** `if mode_name == "Normal"` can silently evaluate true for `"normal"` too, depending on `'ignorecase'`. If you're comparing strings and correctness matters, use `==#` or `==?` explicitly rather than bare `==`.

`for` iterates a List (or the character-keys of a String, or a Dict's implicit list form via `keys()`/`values()`/`items()`). There's no C-style three-part `for`; use `range()` for a counting loop:

```vim
let total = 0
for i in range(1, 5)
  let total += i
endfor
echo total              " 15
```

Verified: this produces `15` (`range(1, 5)` is inclusive of both ends — unlike Python's `range`, which excludes the stop value).

`while` exists for the cases `for`/`range()` don't cover cleanly:

```vim
let w = 0
let acc = 0
while w < 3
  let acc += w
  let w += 1
endwhile
echo acc                 " 3
```

Verified: produces `3`. `break` and `continue` work inside both `for` and `while` as you'd expect.

---

## Functions

Define with `function!`/`endfunction`. The trailing `!` means "redefine if it already exists" — you'll see it on almost every function definition in real configs, because sourcing a `.vimrc` twice without it throws `E122: Function already exists`:

```vim
function! Double(n)
  return a:n * 2
endfunction
```

Verified: `Double(21)` returns `42`.

**Parameters are always accessed with the `a:` prefix inside the body** — this is not optional stylistic sugar, it's how Vimscript resolves the name to "function argument" rather than some other scope (see [Ch. 22](22-vimscript-in-practice.md) for the full scope-prefix table):

```vim
function! Greet(name)
  return 'hello, ' . a:name
endfunction
```

Varargs use `...` in the signature; inside the body, `a:000` is a List of the extra arguments and `a:0` is their count:

```vim
function! Sum(...)
  let total = 0
  for x in a:000
    let total += x
  endfor
  return total
endfunction

echo Sum(1, 2, 3, 4)       " 10
```

Verified: `Sum(1,2,3,4)` returns `10`, `Sum(10,20)` returns `30`.

A function with no `return` returns `0` implicitly, which is a common surprise coming from languages that return `undefined`/`None` by default and let you check for that distinctly — Vimscript's `0` can be a legitimate return value too, so "did this function actually return something" is a design question you have to answer yourself.

---

## Funcrefs

Functions are values — a *Funcref* — obtained with `function('Name')`, and callable through the variable holding it:

```vim
let Fn = function('Sum')
echo Fn(5, 5)              " 10
```

Verified: produces `10`. Note the convention: **variables holding a Funcref conventionally start with a capital letter** (`Fn`, not `fn`). This isn't cosmetic — a top-level (`g:`) function *definition* is required to start with a capital letter or a scope prefix like `s:` (`function! myFunc()` fails with `E128: Function name must start with a capital or "s:"`), so any Funcref pointing at a normal global function is capitalized by necessity. You'll see the same capitalization convention carried over to plain variables holding a Funcref, purely by habit.

---

## Three ways to run Vimscript

The same function or expression can be invoked from three different places, and which one you use depends on context:

1. **From an Ex command line**, with `:call` for anything with side effects (a function called for what it *does*, discarding any return value):
   ```vim
   :call Sum(1, 2, 3)
   ```
2. **From `:echo`** (or `:echom` to also save it in `:messages`), when you want to *see* a value:
   ```vim
   :echo Sum(1, 2, 3)
   ```
   `:call`-ing something that just returns a value and printing nothing is a common first mistake — `:call` discards the return value silently.
3. **From a mapping** ([Ch. 12](12-key-mapping.md)), where the RHS is itself Vimscript, usually a `:call` wrapped so it can be typed as a normal-mode key sequence:
   ```vim
   nnoremap <leader>d :call Sum(1, 2, 3)<CR>
   ```

`:execute` is a fourth, different tool: it takes a *String* and runs it as an Ex command, which is how you build a command dynamically (e.g. `:execute 'edit ' . filename`). It's not a way to invoke a function — it's for when the command itself, not just an argument, needs to be computed.

---

## Rules of thumb

- `:let` is required for every assignment, including reassignment — there's no bare `x = 1`.
- Use `.` to concatenate strings; `+` is arithmetic and will silently coerce a leading-digit string.
- Inside a function body, parameters are always `a:name`, varargs are `a:000`/`a:0`.
- Always define functions with `function!` (with the `!`) so re-sourcing your config doesn't error.
- Prefer `==#`/`==?` over bare `==` when comparing strings — bare `==` follows `'ignorecase'`.
- `:call` discards a function's return value; use `:echo`/`:echom` when you want to see it.
- Capitalize variables that hold a Funcref — it's the convention, and lowercase-first is reserved for built-ins in definition position.

*Previous: [20 — Formatting and spelling](20-formatting-and-spelling.md) · Next: [22 — Vimscript in practice](22-vimscript-in-practice.md)*
