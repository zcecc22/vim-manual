# 15 — Macros

*After this chapter you can record, play, edit, and apply a macro across a range — and write one robust enough to survive lines of different lengths.*

---

## Recording: `q{register}` … `q`

`q` followed by a register letter starts recording; `q` alone (while recording) stops it. Everything typed in between — motions, edits, everything — is captured verbatim into that register.

```vim
qa              " start recording into register a
I- <Esc>j       " the actual edit: prepend "- ", move down a line
q               " stop recording
```

Verified: recording `I- <Esc>j` into register `a` on a 4-line buffer, starting at line 1, both *records* the macro and *executes it once live* — line 1 becomes `- one` immediately, cursor now on line 2. Recording is not a dry run; whatever you type while `qa` is active actually happens to the buffer as you type it.

The register can be any letter, `a`–`z`. Uppercase (`qA`) **appends** to whatever's already in register `a` instead of overwriting it — useful for building up a macro across several recording sessions rather than getting it right in one take.

---

## Playing: `@{register}`, `@@`

```vim
@a      " run the macro in register a, once
@@      " run the last-played macro again
```

Verified: after recording `I- <Esc>j` into `a`, three subsequent `@a` calls each apply the same edit to the current line and advance — the `j` at the end of the recorded sequence is itself part of the macro, so repeated `@a` calls walk down the buffer one line at a time, transforming as they go.

`@@` saves you from remembering which register you used — after any `@a`, `@@` repeats *that* macro without naming it again. This matters once you're several macros deep into a session and don't want to track which letter was last.

---

## Macros are just registers

This is the fact that makes macros far more powerful than "record and replay":

A macro is not a special object — it's text sitting in a normal register, the same kind covered in [Ch. 07](07-registers-yank-and-paste.md). Every register operation applies to it.

**Dump it into the buffer as text:**

```vim
"ap        " paste register a's content after the cursor, as ordinary text
```

or from the command line:

```vim
:put a
```

Verified: a macro recorded as `I- <Esc>j` dumps into the buffer as the literal characters `I- ^[j` — that `^[` is the actual Escape byte, shown in its caret notation. This is real, editable text: you can fix a typo in a macro by pasting it into the buffer, editing it with ordinary Vim commands, then yanking it back into the register.

**Define one directly, no recording required:**

```vim
let @a = "I- \<Esc>j"
```

Verified equivalent to recording it by hand — `\<Esc>` inside a double-quoted Vimscript string is interpreted as the actual Escape key, so this produces byte-for-byte the same register content as pressing `qaI- <Esc>jq`. This is the natural way to *write* a macro directly in `.vimrc` rather than recording it interactively every session, and it's also how you'd read a macro back out of a file you `:put` it into and hand-edited.

```vim
:let @a='I- \<Esc>j'
```

> **Coming from Emacs:** a Vim macro has no separate "keyboard macro" object or namespace — it's indistinguishable from a register holding text, right down to inspecting it with `:echo @a` or `:put a`. There's no macro-specific editor; the buffer *is* the macro editor.

---

## Counted playback: `10@a`

A count before `@{register}` repeats the macro that many times in a row:

```vim
10@a
```

Verified: recording once (transforming line 1, landing on line 2), then `3@a` on the following three lines applies it to lines 2, 3, and 4 — a total of four transformed lines out of five, the fifth left untouched. This is the standard "apply to the next N lines" idiom — count the lines you want covered including the one already done by the recording itself, or record on a throwaway first line you undo afterward if you want a clean count.

If a macro tries to run past the end of the buffer (a trailing `j` with no line below), it stops there without erroring on the lines it already completed — you don't lose the earlier iterations because the last one had nowhere to go.

---

## Making a macro robust across variable-length lines

The naive way to write a macro leans on fixed motion counts — `3l`, `2w` — copied from what worked on the *first* line you tested it against. This breaks the moment later lines are a different shape, and it's the single biggest reason people write off macros as "too fragile to trust."

**Fragile — fixed counts:**

```vim
" intent: wrap the value after "=" in quotes
0f=la"<Esc>lla"<Esc>j
```

Verified failure mode against `foo=1` / `alpha=22` / `xy=333`: it works for the first line, but the fixed `l`/`ll` jumps land in the wrong place — or run off the end of the line entirely — the moment the value isn't exactly as long as the line the macro was written against. Movement that runs past the end of a line can abort the rest of that macro invocation outright, which is worse than a wrong edit: the macro just stops, silently, partway through — the same fail-stop behavior [Ch. 09](09-substitution-and-command-line-mode.md) documents for `:normal`, because `@a` and `:normal {keys}` are driven through the identical mechanism.

**Robust — search-based motions instead of counts:**

```vim
0f=a"<Esc>$a"<Esc>j
```

Verified against the same three lines, all three transform correctly regardless of value length: `foo="1"`, `alpha="22"`, `xy="333"`.

Two changes did the work:

- **`f=` instead of a fixed count to reach the target column.** `f{char}` searches forward for a character, landing on it wherever it actually is — a search-based motion, immune to the value's length.
- **`$` instead of a fixed count to reach end-of-line.** `$` always means "end of line," which is exactly what "past the value, however long it is" means.

The leading **`0`** matters independently of the search-vs-count issue: it resets the cursor to column 1 at the start of every macro iteration. Without it, each iteration inherits its starting column from wherever the *previous* iteration's `$`/motion left the cursor — and `f=` only searches forward, so if the previous line's ending column happened to land past this line's `=`, the search silently fails to find it (no wraparound). **Reset to a known starting position at the top of a macro whenever the macro's own final position varies** — `0`, `^`, or `gg` depending on what "known position" means for your case — rather than trusting the cursor to have landed somewhere sane.

The general principle: build macros out of motions that describe *what you're looking for* (`f`, `t`, `/pattern`, text objects) rather than *how far away it happened to be on the line you tested* (`3l`, `5w`). The former generalizes to every line matching the pattern; the latter generalizes to nothing.

---

## Applying a macro to a visual range: `:'<,'>normal @a`

Once a range of lines is visually selected, `:normal` (or `:norm`) runs a command **on every line in the range**, once per line:

```vim
:'<,'>normal @a
```

Verified mechanism: selecting lines 1–3 with `V` then `:'<,'>normal @a` applies the macro to each of the three lines independently — the `'<,'>` range comes from the marks Visual mode leaves behind ([Ch. 08](08-marks-and-jumps.md)), and `:normal @a` is executed once per line in that range, starting each time from column 1 of that line.

This differs from plain repeated `@a` in an important way: `:normal` on a range resets to each line explicitly, rather than the macro's own internal `j` (or lack thereof) carrying it forward — so a macro written to operate on "the current line" without any trailing line-motion is often *more* composable with `:'<,'>normal`, since the range mechanism handles moving to the next line for you.

---

## Applying a macro to a range with `:g`

`:g/{pattern}/normal @a` runs the macro only on lines matching a pattern — the global command from [Ch. 09](09-substitution-and-command-line-mode.md) combined with `:normal`:

```vim
:g/TODO/normal @a
```

Verified mechanism: with a macro recorded to prepend `- `, `:g/o/normal @a` applies it only to lines containing the letter `o`, leaving non-matching lines completely untouched — a genuinely different selection mechanism from the visual-range form above, since it doesn't require the matching lines to be contiguous.

**Visual range vs. `:g` — when to use which:**

| | Selects | Best for |
|---|---|---|
| `:'<,'>normal @a` | A contiguous block you can see and select | "these next 12 lines" |
| `:g/pattern/normal @a` | Every line matching a pattern, anywhere in the buffer | "every line that looks like X," regardless of position |

Both forms share the same underlying mechanism (`:normal` run once per line in a computed set) — the only difference is how that set of lines gets computed.

---

## Rules of thumb

- Recording executes live — the first application happens while you're still recording, not after.
- A macro is text in a register: `:put` it to inspect or hand-edit it, `:let @a='...'` to write one directly.
- Uppercase register (`qA`) appends to an existing macro instead of overwriting it.
- Prefer search-based motions (`f`, `/`, text objects, `$`) over fixed counts (`3l`, `2w`) — counts break the instant a line's shape differs from the one you tested against.
- Start a macro from a known cursor position (`0`, `^`, `gg`) whenever its own ending position can vary between lines.
- `N@a` repeats a macro N times; `@@` repeats whichever macro ran last.
- `:'<,'>normal @a` for a contiguous visual selection; `:g/pattern/normal @a` for scattered lines matching a pattern.

---

*Previous: [14 — Folding](14-folding.md) · Next: [16 — Regular expressions in Vim](16-regular-expressions-in-vim.md)*

*Tier 2 complete.*
