# 01 — Orientation

*After this chapter you can start Vim, understand which mode you're in and why it matters, make and save a trivial edit, quit cleanly, and pull yourself out of trouble using `:help`.*

---

## The mode is the whole idea

Every other editor you've used is **modeless**: the keys you press are always text, except for a fixed set of chords (`Ctrl+S`, `Cmd+C`) carved out as exceptions. Vim inverts this. In Vim's default mode, **keys are commands, not text.** Typing `dw` doesn't insert the characters `d` and `w` — it deletes a word. Typing `x` doesn't insert an `x` — it deletes the character under the cursor.

This is Normal mode, and it is the mode you spend most of your time in. To actually insert text, you explicitly enter Insert mode, type, and leave again. The editor is not "always accepting text with some commands bolted on" — it's "always accepting commands, with a mode you visit to insert text."

> **Coming from a modeless editor (VS Code, Sublime, etc.):** Your instinct will be to open a file and start typing immediately. In Vim this does nothing useful — or something actively wrong. If you open a file and type `dddd`, you have just deleted your first two lines, not typed the letters d-d-d-d. This is the single most common reason people bounce off Vim in the first hour: they treat it like a modeless editor with a funny startup screen. It isn't one. Read this whole chapter before you touch a real file.

Five modes exist. You'll live in the first three almost exclusively:

| Mode | Enter with | What keys do | Indicator |
|---|---|---|---|
| **Normal** | `Esc` (from anywhere) | Commands: motions, operators, single-key edits | none, or blank, in the status line |
| **Insert** | `i`, `a`, `o`, and friends ([Ch. 03](03-insert-mode-and-basic-edits.md)) | Literal text, typed as you'd expect | `-- INSERT --` |
| **Visual** | `v`, `V`, `Ctrl-v` | Extend a selection, then act on it | `-- VISUAL --` / `-- VISUAL LINE --` / `-- VISUAL BLOCK --` |
| **Command-line** | `:`, `/`, `?` | Ex commands and searches, on a line at the bottom | `:` or `/` prompt |
| **Replace** | `R` (from Normal) | Typed characters overwrite existing text instead of pushing it right | `-- REPLACE --` |

Normal mode is the hub. Every other mode is entered from Normal mode and, with the sole exception of Command-line mode's own sub-uses, returns to Normal mode when you're done — via `Esc`. Ex mode (`Q`) is a rare sixth mode you're unlikely to need; ignore it for now.

> **Coming from Emacs:** Emacs is also modeless in this sense — `C-x C-s` is a chord layered on top of "keys are text," not a different mode where keys mean something else. Vim's modes are a genuinely different mechanism: the same physical key (`d`, `w`, `p`) means something totally different depending on mode, with no modifier held down. That's what makes commands like `dw` short enough to type without thinking, and it's also what makes a stray `Esc` failure (see below) so disorienting the first few times.

---

## Starting Vim

```
$ vim file.txt        # open (or create) file.txt
$ vim                 # open with an empty, unnamed buffer
$ vim a.txt b.txt      # open two files — see Ch. 10 for buffers/windows/tabs
```

You land in **Normal mode**. If the file doesn't exist yet, Vim doesn't create it on disk until you write it — you get an empty buffer with `[New]` in the status area.

If this is genuinely your first time at the keyboard, run the interactive tutorial once, in a real terminal, before reading further:

```
$ vimtutor
```

It takes about 30 minutes and teaches motions and edits by having you perform them, which builds muscle memory this manual can't. Come back here afterward for the depth, the traps, and the "why."

---

## A complete, tiny editing session

Here is the entire loop, end to end, with nothing left implicit.

```
$ vim greeting.txt
```

You're in Normal mode looking at an empty buffer. Press `i` to enter Insert mode, then type:

```vim
Hello, Vim!
```

Press `Esc` to return to Normal mode — you are no longer inserting text, and further keypresses are commands again. Save and quit:

```vim
:wq
```

Verified:

```
$ vim -Es -c 'normal! iHello, Vim!' -c 'wq' greeting.txt
$ cat greeting.txt
Hello, Vim!
```

That's the whole rhythm: **Normal to navigate, Insert to add text, `Esc` to leave Insert, Command-line to save/quit/run Ex commands.** Every later chapter is about doing more inside that loop, faster.

---

## `Esc` is not optional, and it is not always in the corner

`Esc` returns you to Normal mode from anywhere. Because it's used so constantly, most people remap it or use an alternative rather than reaching to the corner of the keyboard every time:

- `Ctrl-[` is a hardware-level identical alternative to `Esc` on virtually every keyboard and terminal — it's not a Vim-specific mapping, it's what `Esc` *is* at the terminal protocol level. Use whichever is more comfortable.
- `Ctrl-c` also leaves Insert mode in most cases, but it's not a full substitute: it skips some Insert-mode cleanup (notably, `InsertLeave` autocommands and abbreviation expansion), so prefer `Esc`/`Ctrl-[` as the default reflex.

> ⚠️ **Gotcha:** if you're not sure what mode you're in, **press `Esc`**, possibly twice. `Esc` from Normal mode does nothing (harmless), `Esc` from Insert/Visual/Replace returns you to Normal. There is no state a bare `Esc` (or two) can make worse. When in doubt, escape first, orient second.

---

## Quitting

All of these are typed in Normal mode; `:`-prefixed ones are Command-line mode (press `:`, type the command, press Enter).

| Command | Effect |
|---|---|
| `:q` | Quit — refuses if there are unsaved changes |
| `:q!` | Quit, discarding unsaved changes |
| `:w` | Write (save), stay open |
| `:wq` or `:x` | Write, then quit |
| `ZZ` | Same as `:wq` — write and quit, as a single Normal-mode command (no Enter needed) |
| `ZQ` | Same as `:q!` — quit and discard, no confirmation |

`:wq` and `:x` are *almost* the same: `:x` only writes if the buffer has unsaved changes, `:wq` writes unconditionally (which matters if you've set a modeline or plugin that reacts to writes). In everyday use they're interchangeable.

```
$ vim -Es -c 'normal! Ahello' -c 'ZZ' zz1.txt
$ cat zz1.txt
drafthello
```

That confirms `ZZ` writes and exits in one motion, exactly like `:wq`.

> ⚠️ **Gotcha:** `:q` when there are unsaved changes in the current window doesn't quit — it errors with `E37: No write since last change`. New users sometimes mash `:q` repeatedly, assume it's broken, and force-kill the terminal. It isn't broken; it's protecting you. Either `:w` first, or use `:q!` if you meant to discard.

---

## The `:help` system

Vim ships with its entire manual installed locally, cross-referenced and searchable, and it's genuinely better than searching the web for anything version-specific.

```vim
:help              " open the help table of contents
:help dw           " help for a specific command — note: no colon, this is Normal-mode dw
:help :s           " help for an Ex command — the leading colon disambiguates it
:help i_Ctrl-r      " help for a key inside Insert mode — the i_ prefix means "in Insert mode"
```

The prefix convention is the key that unlocks searching help productively: `i_` for Insert-mode keys, `v_` for Visual-mode keys, `c_` for Command-line keys, and no prefix for Normal-mode commands and motions. `:help i_Ctrl-r` and `:help c_Ctrl-r` are different pages describing different behavior for the same physical chord in different modes — which is itself a good illustration of why modes matter.

Help opens in a **split window** ([Ch. 10](10-files-buffers-windows-tabs.md)), not a separate pager. It's a real buffer, full of real `:help`-file text with clickable-style tag links. Navigate it like this:

- `Ctrl-]` — jump to the tag (link) under the cursor, diving into whatever it references.
- `Ctrl-o` — jump back to where you were before that (this is the general jumplist command, covered fully in [Ch. 08](08-marks-and-jumps.md), not something help-specific).
- `Ctrl-i` — jump forward again, undoing a `Ctrl-o`.
- `:q` — close the help window when you're done, same as any other window.

Search across every help file at once with `:helpgrep`:

```vim
:helpgrep foldmethod
:cnext              " step through matches — helpgrep fills the quickfix list
```

`:helpgrep` populates the [quickfix list](18-multi-file-operations.md), the same mechanism `:make` and `:grep` use — one more reason to learn quickfix navigation early.

> **Coming from a modeless editor:** there's no equivalent shipped, offline, exhaustive manual in most editors — you'd tab to a browser. Get in the habit of typing `:help <thing>` before searching online; it's faster, it matches the exact version you have installed, and it's authoritative in a way random blog posts from 2011 are not.

---

## Why modal editing is worth the friction

The pitch isn't "fewer keystrokes" in isolation — it's that **editing commands compose like a small language** once keys stop being reserved for literal text. `d` (delete) followed by any motion deletes exactly the text that motion covers: `dw` deletes a word, `d$` deletes to end of line, `d/foo<CR>` deletes up to the next occurrence of "foo". None of `w`, `$`, or `/foo` are separate delete-flavored keybindings you memorize one at a time — they're motions that already exist for moving the cursor, and the operator grammar reuses every one of them for free. That grammar is the subject of [Ch. 04](04-operators-and-text-objects.md), and it's the actual payoff for tolerating a second mode just to type words.

The cost is real and this manual won't pretend otherwise: there is a mode to track, `Esc` friction, and a week of feeling slower than you were in your old editor. The tiers in this manual are ordered so that friction resolves quickly — by the end of Tier 1 you have the whole core language, and the rest is depth and workflow.

---

## Rules of thumb

- If you don't know what mode you're in, press `Esc` and re-orient. It's always safe.
- Don't type into a fresh Vim session before you've confirmed you're in Insert mode (`-- INSERT --` in the status line).
- `:q!` discards changes; `:w` saves them. Learn to reach for the right one reflexively, not by trial and error.
- `ZZ` (save-and-quit) and `ZQ` (quit-and-discard) are single keystrokes worth building into your fingers early — no Enter needed.
- When you don't know how something works, `:help <thing>` before a web search — it's faster and matches your actual installed version.
- Run `vimtutor` once, for the muscle memory. This manual gives you the depth and the traps; the tutorial gives you the reps.

---

*Next: [02 — Basic motions](02-basic-motions.md)*
