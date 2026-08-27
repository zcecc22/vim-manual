# 33 — Becoming fluent

*After this chapter you know what to do next — which is mostly to stop reading and start editing.*

---

## The composability principle

Thirty-two chapters have covered a lot of individually memorizable facts — a flag here, an option there, a command with three modifiers. None of that is the point. The point, stated back in [Ch. 04](04-operators-and-text-objects.md) and quietly reinforced in every chapter since, is that Vim isn't a large collection of commands to memorize. It's a **small language**, built from a few orthogonal pieces that combine:

- **Operators** — `d`, `c`, `y`, `gu`, `gU`, and a handful more — that say *what kind of change*.
- **Motions and text objects** — `w`, `$`, `/pattern`, `iw`, `a{` — that say *what range of text*.
- **Registers** — named, numbered, the black hole, the expression register — that say *where the text goes*, or comes from.
- **The dot command** — that says *do that again*.
- **Counts** — that say *how many times*, stacking on top of any of the above.

Every advanced thing in this final tier is the same grammar applied to a harder problem, not a new grammar. `\zs`/`\ze` ([Ch. 27](27-advanced-regex-and-substitution.md)) is still just narrowing what a pattern-based motion matches. `"_dd` ([Ch. 31](31-expression-register-and-advanced-registers.md)) is still an operator plus a register modifier. A session file ([Ch. 28](28-sessions-and-viminfo.md)) is Vim replaying the same `edit`, `split`, and `normal!` commands you'd type yourself. There's no separate "advanced Vim" underneath — there's the same small set of composable pieces, and your fluency is just how deep your library of *motions and text objects to plug into that grammar* has gotten.

This is why Vim rewards depth over breadth in a way most editors don't. Learning one more text object (say, the sentence and paragraph objects from [Ch. 17](17-advanced-text-objects-and-motions.md)) doesn't just add one capability — it multiplies against every operator you already know. `d)`, `c)`, `y)`, `v)`, `g~)` — five new things for the price of learning one.

## Why muscle memory beats configuration

It's tempting, especially for a reader coming from a heavily-configured modern editor, to treat Vim the same way: spend the first week building a five-hundred-line vimrc, installing a dozen plugins, remapping half the keyboard, before ever really *using* the base editor. Resist this.

The core grammar — Tier 1 of this manual, ten chapters, no configuration required — is what every plugin, every remap, and every workflow you'll ever build sits on top of. A remap that saves two keystrokes on a motion you already do wrong, slowly, because you haven't internalized `iw` yet, is solving the wrong problem. Get `dw`, `ci"`, `daw`, `.`, and `/pattern<CR>n` into your fingers first, cold, no thinking — *then* configuration starts paying off, because now you're optimizing a workflow you actually have, instead of hypothesizing about one you don't.

This isn't an argument against configuration — Tiers 2 and 4 of this manual exist because a bare vimrc genuinely does slow you down once the fundamentals are automatic. It's an argument about **order**. Muscle memory in the core grammar is the investment with the highest and earliest return; everything in Tier 5 is worth knowing, but none of it is worth learning *before* Tier 1 is reflexive.

## Editing at speed: recognizing repeatable patterns

The single highest-leverage habit in Vim isn't a command — it's a way of looking at an edit before you make it: **is this the only time I'm doing this, or is there a pattern here?**

- If you're about to make the *same* small change in one spot, and you can already see it needs making in three or four more spots nearby, that's not four separate edits — that's one edit plus `.` three times ([Ch. 03](03-insert-mode-and-basic-edits.md)), which only works if the first edit was made as one deliberate, complete change rather than a scattered sequence of keystrokes.
- If the pattern repeats across a range you can't easily eyeball (a whole file, or every line matching some condition), that's not `.` repeated by hand — that's a macro ([Ch. 15](15-macros.md)) recorded once and replayed with a count, or `:g/pattern/normal @a` to apply it exactly where the pattern actually occurs rather than blindly N times.
- If the pattern is expressible as "replace X with Y" rather than "do this sequence of keystrokes," that's a job for `:s` ([Ch. 09](09-substitution-and-command-line-mode.md)), possibly reaching for the tools in [Ch. 27](27-advanced-regex-and-substitution.md) once the plain version isn't precise enough.

The mistake to watch for in yourself is manually repeating an edit four or five times before it occurs to you that it was repeatable at all. That instinct — *pause before the second repetition and ask what the pattern is* — is worth more than any individual command in this manual, because it's the thing that decides whether you reach for `.`, a macro, or `:g` in the first place.

## `vimtutor` and `:help` as living references

This manual is a reference for the parts of Vim that are easy to miss or misunderstand coming from another editor. It is deliberately not exhaustive, and it will drift slightly out of date while Vim itself doesn't. Two things won't:

```
$ vimtutor
```

A thirty-minute interactive tutorial, built into every Vim install, that teaches the core motions by having you actually perform them against a scratch buffer with instructions inline. If you skipped straight to this manual without ever running it, it's worth the half hour even now — it drills exactly the muscle-memory fundamentals the previous section argued for, faster than reading about them does.

```vim
:help
:help {topic}
```

The single most complete, most accurate, most up-to-date reference for Vim that exists, installed locally, indexed, cross-linked, and versioned to match the exact binary you're running — which this manual, written once and read later, structurally cannot be. [Ch. 01](01-orientation.md) covered navigating it (`Ctrl-]` on a tag, `Ctrl-o`/`Ctrl-i` to move through jump history, `:helpgrep` to search across all help files at once). The habit worth building: when something in this manual undersells a detail, or a build-specific flag doesn't match what you're seeing, `:help` is the tiebreaker, not a web search.

## What's deliberately not in this manual

Stated in the README, worth restating here at the end: this is a **vanilla Vim** manual. Three things were left out on purpose, not by oversight:

- **Neovim-specific material** — Lua configuration, the native LSP client, Treesitter. Neovim is a fork with real, substantial divergence; a chapter that tried to cover both would serve neither well, and everything here transfers directly to Neovim anyway, since it started from the same core.
- **GUI-specific features** — gVim menus, toolbar customization, GUI-only font and color handling. Vim in a terminal is the common denominator across every environment you'll actually work in, and it's what this manual targets throughout.
- **Most plugins** — [Ch. 23](23-the-plugin-ecosystem.md) covers the ecosystem itself (managers, package layout, what categories of plugin exist) precisely because plugin APIs and popularity shift under you in a way the core editor doesn't. Knowing bare Vim cold is what makes evaluating *any* plugin — including ones written after this manual was — legible, instead of cargo-culting a config you copied from someone else's dotfiles.

## Where to go next

There isn't a "Tier 6." What's left is repetition: use Vim as your actual editor for real work, long enough that Tier 1 stops being something you think about, and come back to individual chapters here — this one included — as reference when a specific task calls for something you half-remember reading about. That's what tiers were for in the first place: not a syllabus to finish, but a shape for "read this when you need it."

---

## Rules of thumb

- Vim is a small composable grammar, not a large list of commands — depth in the fundamentals multiplies against everything else.
- Learn Tier 1 cold before investing heavily in configuration; muscle memory has the earliest and highest return.
- Before repeating an edit by hand a third time, ask whether it's a `.`-repeat, a macro, or a `:g` — that pause is the habit that matters most.
- `vimtutor` if you've never run it; `:help` as the reference that stays accurate when any written manual, including this one, eventually doesn't.
- Evaluate plugins from a baseline of knowing bare Vim — it's the only way to tell what a plugin is actually adding.
- Come back to individual chapters as reference material. Nothing here was meant to be memorized in one pass.

---

*Previous: [32 — Debugging your vimrc](32-debugging-your-vimrc.md)*

*Tier 5 complete. That's the manual.*
