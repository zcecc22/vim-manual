# The Vim Manual

A working reference for Vim, written for people who already program well and already use an editor daily.

**Targets Vim 9.x** (behavior common since 8.2 is noted as such). Anything that needs a specific version or a compiled feature (`+clipboard`, `+terminal`, `+python3`, etc.) is marked inline, e.g. `&lt;!-- requires +clipboard --&gt;`, and checked against `:version` / `:echo has('...')` on a real install rather than recalled.

**Vanilla Vim only.** No Neovim-specific material (no Lua config, no native LSP, no Treesitter) and no third-party plugins required for anything through Tier 4 — except where Ch. 23 is explicitly *about* the plugin ecosystem. Knowing bare Vim is what makes plugins, and the tradeoffs of reaching for one, legible later.

---

## Who this is for

You already use a modern editor daily — VS Code, IntelliJ, Sublime, whatever — and you already program well. You don't need to be told what a regular expression is or what refactoring means. What you need is:

- the modal model itself, and why it is not just "the same editing you already do, with more steps,"
- what fluent Vim actually looks like — composed operators and motions — as opposed to arrow-keys-in-insert-mode Vim,
- the specific defaults and traps that make people bounce off Vim in their first week.

So the chapters skip the fundamentals of editing text and spend their budget on those three things.

---

## Reading order

Chapters are grouped in **tiers by priority**, not by difficulty. Read Tier 1 in order — it builds, and nothing later makes sense without it. After that, tiers are largely independent; take them when you need them.

The tier list below is the authority on reading order. File numbers are just stable identifiers.

### Tier 1 — Core editing

This is what makes Vim usable at all. Read all ten, in order.

| # | Chapter | Covers |
|---|---|---|
| 01 | [Orientation](docs/01-orientation.md) | Modes, starting/quitting, `:help`, why modal editing |
| 02 | [Basic motions](docs/02-basic-motions.md) | `hjkl`, word motions, line motions, file motions, counts |
| 03 | [Insert mode and basic edits](docs/03-insert-mode-and-basic-edits.md) | `i a I A o O`, `x r s S`, undo/redo, the dot command |
| 04 | [Operators and text objects](docs/04-operators-and-text-objects.md) | The verb+noun grammar: `d c y gu gU` + motion, `iw`/`aw`/`i(`/`a{` |
| 05 | [Visual mode](docs/05-visual-mode.md) | `v V Ctrl-v`, operating on selections, `gv` |
| 06 | [Search](docs/06-search.md) | `/ ? n N * #`, search offsets |
| 07 | [Registers, yank, and paste](docs/07-registers-yank-and-paste.md) | Named/numbered/special registers, `p P gp` |
| 08 | [Marks and jumps](docs/08-marks-and-jumps.md) | `m` and `` ` ``/`'`, the jumplist, the changelist |
| 09 | [Substitution and command-line mode](docs/09-substitution-and-command-line-mode.md) | `:s`, ranges, flags, `:normal`, cmdline editing |
| 10 | [Files, buffers, windows, tabs](docs/10-files-buffers-windows-tabs.md) | `:e :w`, `:bn :bp`, splits, `Ctrl-w`, tabs |

### Tier 2 — Configuration and workflow

Read 11–12 in order; 13–15 are independent once you have those.

| # | Chapter | Covers |
|---|---|---|
| 11 | [.vimrc and options](docs/11-vimrc-and-options.md) | `set`, `mapleader`, common options, `:options` |
| 12 | [Key mapping](docs/12-key-mapping.md) | `map`/`noremap` variants, leader mappings, expression mappings |
| 13 | [Autocommands](docs/13-autocommands.md) | `au`, `augroup`, common events |
| 14 | [Folding](docs/14-folding.md) | `zf za`, `foldmethod`, `foldlevel` |
| 15 | [Macros](docs/15-macros.md) | Recording/playing, editing macros as registers, counted macros |

### Tier 3 — Text manipulation mastery

| # | Chapter | Covers |
|---|---|---|
| 16 | [Regular expressions in Vim](docs/16-regular-expressions-in-vim.md) | Vim regex syntax, `magic`/`nomagic`/very magic, groups, backreferences |
| 17 | [Advanced text objects and motions](docs/17-advanced-text-objects-and-motions.md) | Sentence/paragraph objects, `%` and matchit, tag/bracket motions |
| 18 | [Multi-file operations](docs/18-multi-file-operations.md) | Arglist, `argdo`/`bufdo`, quickfix and location list, `:grep`/`:vimgrep` |
| 19 | [Diff mode](docs/19-diff-mode.md) | `vimdiff`, `do dp`, `diffget`/`diffput`, three-way merge |
| 20 | [Formatting and spelling](docs/20-formatting-and-spelling.md) | `gq`, `textwidth`/`formatoptions`, `z= ]s` |

### Tier 4 — Extending Vim for real work

Take these as your projects demand them.

| # | Chapter | Covers |
|---|---|---|
| 21 | [Vimscript basics](docs/21-vimscript-basics.md) | Variables, types, functions, control flow |
| 22 | [Vimscript in practice](docs/22-vimscript-in-practice.md) | Scope prefixes (`s: g: l: a:`), autoload, writing a small plugin |
| 23 | [The plugin ecosystem](docs/23-the-plugin-ecosystem.md) | Plugin managers, package layout, popular plugin categories |
| 24 | [Completion](docs/24-completion.md) | `Ctrl-n`/`Ctrl-p`, omni-completion, tag-based completion |
| 25 | [Tags and navigation](docs/25-tags-and-navigation.md) | `ctags`, `Ctrl-]`, the tag stack, cscope briefly |
| 26 | [Terminal and external commands](docs/26-terminal-and-external-commands.md) | `:!`, filter operators, `:terminal`, `makeprg`/`:make` |

### Tier 5 — Advanced and occasional

| # | Chapter | Covers |
|---|---|---|
| 27 | [Advanced regex and substitution](docs/27-advanced-regex-and-substitution.md) | `\zs \ze`, lookarounds, `:s` with a `\=` expression |
| 28 | [Sessions and viminfo](docs/28-sessions-and-viminfo.md) | `:mksession`, viminfo, restoring editor state |
| 29 | [Digraphs and encoding](docs/29-digraphs-and-encoding.md) | `Ctrl-k` digraphs, `encoding`/`fileencoding`, line endings |
| 30 | [Performance and large files](docs/30-performance-and-large-files.md) | `--startuptime`, profiling, large-file settings |
| 31 | [The expression register and advanced registers](docs/31-expression-register-and-advanced-registers.md) | `"=`, complex register manipulation |
| 32 | [Debugging your vimrc](docs/32-debugging-your-vimrc.md) | `:verbose`, `:scriptnames`, common misconfiguration pitfalls |
| 33 | [Becoming fluent](docs/33-becoming-fluent.md) | Composability, muscle memory, editing-at-speed patterns, further resources |

### Reference

- **[CHEATSHEET.md](CHEATSHEET.md)** — one page, commands and idioms, for when you know what you want and forget how to spell it.

---

## Conventions used throughout

Callouts are consistent, so you can skim for them.

> **Coming from a modeless editor (VS Code, Sublime, etc.):** Where Vim's behavior will surprise you specifically because you're used to always being able to type.

> **Coming from Emacs:** Where the chords-vs-modes difference matters, or where a concept has a direct but differently-named analog.

> ⚠️ **Gotcha:** A trap that bites real people in real `.vimrc` files and real editing sessions. These are the highest-value paragraphs in the manual.

Every chapter opens with one line on what you'll be able to do afterwards, and closes with **Rules of thumb** — short statements you can actually apply while editing.

Vimscript that intentionally doesn't do what you'd guess is labelled **`" Does not work as expected`**. Everything else — key sequences, `:s` patterns, Vimscript snippets — has been run against a real Vim, and the before/after or output shown is observed, not predicted.

---

## The five-minute version

If you read nothing else, these are the differences that cause the most early pain:

1. **Normal mode is home, not Insert mode.** You spend most of your time not inserting text but moving, selecting, and operating on it. Treating Vim like a typewriter with an escape key is the single biggest reason people bounce off it. → [Ch. 01](docs/01-orientation.md)
2. **Editing is a small language: operator + motion.** `d` (delete), `c` (change), `y` (yank) combine with any motion or text object — `dw`, `ci"`, `y$`, `d/foo` — instead of being separate keybinds you memorize one at a time. → [Ch. 04](docs/04-operators-and-text-objects.md)
3. **The dot command repeats your last change, exactly.** Make an edit repeatable — one deliberate change, not a scattered sequence — and `.` turns it into a macro for free. → [Ch. 03](docs/03-insert-mode-and-basic-edits.md)
4. **Buffers, windows, and tabs are three different things.** A buffer is an open file. A window is a viewport onto a buffer. A tab is a layout of windows. "Tabs" are not "open files" the way they are in every other editor. → [Ch. 10](docs/10-files-buffers-windows-tabs.md)
5. **There isn't one clipboard — there are ten kinds of register**, and the unnamed register silently overlaps with several of them. Not knowing which register your last delete landed in is the most common paste bug in Vim. → [Ch. 07](docs/07-registers-yank-and-paste.md)
