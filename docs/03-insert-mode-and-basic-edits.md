# 03 — Insert mode and basic edits

*After this chapter you can enter Insert mode at exactly the point you mean, make small edits without leaving Normal mode at all, undo cleanly, and use the dot command to repeat a change instead of retyping it.*

---

## Six ways into Insert mode

Each of these enters Insert mode at a different, specific location — picking the right one saves a separate cursor motion beforehand.

| Command | Enters Insert mode |
|---|---|
| `i` | before the cursor |
| `a` | after the cursor |
| `I` | at the first non-blank of the line (like `^` then `i`) |
| `A` | at the end of the line (like `$` then `a`) |
| `o` | on a new line below, then insert |
| `O` | on a new line above, then insert |

```
$ printf 'hello world\n' > f.txt
$ vim -Es -c 'normal! wi[' -c 'normal! a]' -c 'wq' f.txt
$ cat f.txt
hello []world
```

`w` moved to `world`, `i[` inserted `[` immediately before the cursor (before `world`), and `a]` — back in Normal mode after the first insert — inserted `]` immediately after the cursor. Small deliberate choices between `i` and `a` add up.

```
$ printf 'line one\nline two\n' > f.txt
$ vim -Es -c 'normal! ggoNEW' -c 'wq' f.txt
$ cat f.txt
line one
NEW
line two
$ vim -Es -c 'normal! ggONEW' -c 'wq' f.txt
$ cat f.txt
NEW
line one
line two
```

`o` and `O` are the two you'll use to add a genuinely new line — they're not `A` followed by `Enter`; they create the line and put you in Insert mode on it directly, correctly indented if `autoindent`/`filetype indent` is on (see [Ch. 11](11-vimrc-and-options.md)).

> **Coming from a modeless editor:** there is no single "start typing here" — the six entry points exist because "where does my new text begin relative to what's already there" is a question worth answering explicitly instead of always clicking-then-typing. `A` for "add to the end of this line" and `o` for "new line below" cover a large fraction of real edits without a single extra motion keystroke.

Leave Insert mode with `Esc` or `Ctrl-[` ([Ch. 01](01-orientation.md)) — there's no separate command per entry point; all six return to Normal mode the same way.

---

## Edits that never enter Insert mode

A surprising amount of everyday editing doesn't need Insert mode at all:

| Command | Effect |
|---|---|
| `x` | delete the character under the cursor |
| `X` | delete the character before the cursor |
| `r{char}` | replace the character under the cursor with `{char}`, stay in Normal mode |
| `R` | enter Replace mode: typed characters overwrite existing ones instead of pushing them right, until `Esc` |
| `s` | substitute the character under the cursor: delete it, enter Insert mode |
| `S` | substitute the whole line: clear it, enter Insert mode (equivalent to `cc`, [Ch. 04](04-operators-and-text-objects.md)) |

```
$ printf 'hello\n' > f.txt
$ vim -Es -c 'normal! x' -c 'wq' f.txt; cat f.txt
ello
$ printf 'hello\n' > f.txt
$ vim -Es -c 'normal! rH' -c 'wq' f.txt; cat f.txt
Hello
$ printf 'hello world\n' > f.txt
$ vim -Es -c 'normal! Rbye' -c 'wq' f.txt; cat f.txt
byelo world
```

`r` is worth internalizing early: fixing a single wrong character with `rX` is one keystroke to aim, one to type the replacement, and zero to leave Insert mode — versus `x` then `i` then type then `Esc`. `R` (Replace mode) is less common but exactly right for fixed-width or column-aligned text, where you want to type *over* existing characters rather than push them along.

```
$ printf 'hello world\n' > f.txt
$ vim -Es -c 'normal! wsbig' -c 'wq' f.txt; cat f.txt
hello bigorld
```

`s` deleted the `w` under the cursor and dropped you into Insert mode to type its replacement — one motion (`w`), one command (`s`), then type. This is a small preview of the operator+motion grammar in [Ch. 04](04-operators-and-text-objects.md): `s` is literally shorthand for `cl` (change one character), and `S` is shorthand for `cc` (change the whole line).

---

## Undo and redo

| Command | Effect |
|---|---|
| `u` | undo |
| `Ctrl-r` | redo |
| `U` | undo all latest changes on one line (rarely used; easy to confuse with `u`) |

```
$ printf 'hello\n' > f.txt
$ vim -Es -c 'normal! ddu' -c 'wq' f.txt
$ cat f.txt
hello
```

`dd` deleted the line, `u` brought it straight back — confirming a single `u` fully reverses a single change, however large that change was.

**Vim's undo granularity is per change, not per keystroke.** Everything you type during one continuous Insert-mode session — from the moment you press `i`/`a`/`o`/etc. to the moment you press `Esc` — counts as *one* undo step, regardless of how many characters you typed. Delete a paragraph with a single operator command and `u` restores the whole paragraph in one press. This is different from editors that undo character-by-character or in fixed time slices, and it's generally what you want: undo tends to reverse *intentions*, not *keystrokes*.

> ⚠️ **Gotcha:** if you leave Insert mode and come back (even with `Ctrl-o`, a one-shot Normal-mode escape hatch not otherwise covered here, or by pressing `Esc` then `i` again), that starts a *new* undo step. A long Insert session interrupted and resumed several times becomes several undo steps, not one — so `u` might only unwind part of what feels like a single edit to you. If you need fine control over undo boundaries, that's a sign to make deliberate, separate edits rather than one long typing session.

Vim also keeps a genuine undo *tree*, not a single linear stack — `g-` and `g+` walk it by time rather than by branch, and `:undolist` shows the branches. That's advanced territory; for Tier 1 purposes, `u` and `Ctrl-r` cover the vast majority of real use.

---

## The dot command: repeatability as a design principle

`.` repeats the last change — not the last keystroke, the last **change**. If your last change was `ciwbar<Esc>` (change a word to "bar"), `.` performs *exactly* that again: change whatever word the cursor is now on to "bar".

```
$ printf 'foo foo foo\n' > f.txt
$ vim -Es -c 'normal! ciwbar' -c 'normal! w.' -c 'wq' f.txt
$ cat f.txt
bar bar foo
```

`ciw` (change-inner-word — full grammar in [Ch. 04](04-operators-and-text-objects.md)) changed the first `foo` to `bar`. `w` moved to the next word. `.` repeated the *entire* change — delete the word under the cursor, insert `bar` — against the new location, without retyping anything.

This is why Vim rewards making edits **atomic and deliberate** rather than as a scattered sequence of small tweaks: one clean change followed by `.` at each subsequent location is faster than performing the same edit manually every time, and faster than most macro workflows for a short repeat count. The dot command has no setup cost — it's always "repeat whatever I just did," for free, with zero recording step. Contrast this with macros ([Ch. 15](15-macros.md)), which need an explicit start/stop and are worth it only once a repeat is more than a couple of steps or spans multiple changes.

**Practical implication:** favor a single operator+motion (`daw`, `ciw`, `x`) over several separate keystrokes that achieve the same thing, even when both take the same number of total presses. `x` five times to delete five characters makes `.` repeat "delete one character" — probably not what you want next time. `5x` once makes `.` repeat "delete five characters" — a genuinely reusable unit. The composability isn't just about the first time you do something; it's about what `.` inherits afterward.

---

## `gi`: resume insertion where you left off

`gi` re-enters Insert mode at the exact position where you last left it — even if you've moved the cursor elsewhere in the meantime.

```
$ printf 'hello world\n' > f.txt
$ vim -Es -c 'normal! ea123' -c 'normal! 0' -c 'normal! gi456' -c 'wq' f.txt
$ cat f.txt
hello123456 world
```

`ea123` appended `123` after `hello`. `0` moved the cursor away, back to the start of the line. `gi` jumped straight back to right after the `123` and resumed inserting, producing `hello123456 world` rather than inserting `456` at column 1. Reach for it whenever you've stepped away from an edit-in-progress to glance at something else and want to continue exactly where you stopped, without re-aiming.

---

## Rules of thumb

- Pick the Insert-mode entry point (`i a I A o O`) that puts the cursor where you need it — don't default to `i` and then move.
- `r{char}` for one wrong character; `cw`/`s` for a whole word or more; `R` only for genuinely column-aligned overwrite editing.
- One `u` undoes one whole change, no matter its size — that includes an entire Insert-mode session from `i` to `Esc`.
- Design your edits to be one deliberate operator+motion where possible; `.` inherits exactly what you did, and a clean single change repeats better than a scattered sequence.
- After a change, move the cursor and press `.` to repeat it elsewhere — check this reflex before reaching for a macro.
- `gi` when you've looked away from an in-progress edit and want to pick it back up without re-navigating.

---

*Previous: [02 — Basic motions](02-basic-motions.md) · Next: [04 — Operators and text objects](04-operators-and-text-objects.md)*
