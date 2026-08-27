# 23 — The plugin ecosystem

*After this chapter you can manage plugins with nothing but Vim's own package system, understand what a plugin manager actually buys you over that, and recognize the handful of plugin categories that show up in almost every real setup.*

---

## The one exception in this manual

Every other chapter is bare Vim: nothing here needed a plugin, and nothing later needs one either. This chapter is the explicit exception the README calls out — it's *about* the plugin ecosystem, so it names real, popular, third-party plugins by name. Read it as a map of the territory, not as an endorsement that you need any of it. The closing section says this again because it matters: nothing in Tiers 1–4 requires anything covered here.

---

## Native package management: the zero-dependency baseline

Since Vim 8, Vim itself understands a package layout — no plugin manager, no download tool beyond `git`, nothing but directories in the right place. Packages live under `~/.vim/pack/*/`, where `*` is any name you choose to group related packages (a vendor name, a category, doesn't matter — Vim doesn't care, it's just a namespace for you):

```
~/.vim/pack/mystuff/start/some-plugin/
~/.vim/pack/mystuff/start/some-plugin/plugin/some-plugin.vim
~/.vim/pack/mystuff/start/some-plugin/doc/some-plugin.txt
```

Anything under a package's `start/` directory is loaded automatically, every time Vim starts — its `plugin/` scripts get sourced, its `doc/` gets added to the help system, its `autoload/` becomes reachable via the naming convention from [Ch. 22](22-vimscript-in-practice.md). You add a plugin by cloning it into place:

```
$ git clone https://github.com/example/some-plugin ~/.vim/pack/mystuff/start/some-plugin
```

That's the entire installation step. No registry, no manifest file, no `:PluginInstall` — the plugin exists on disk in the right spot, so Vim finds it on the next launch. Verified: a `plugin/hello.vim` placed under `pack/mypack/start/hello/plugin/` and loaded via a `packpath` pointing at that tree defines its command with no other configuration — `exists('g:hello_loaded')` is true immediately at startup.

`opt/` is the other half of the layout — same shape, but **not** loaded automatically:

```
~/.vim/pack/mystuff/opt/some-other-plugin/
```

A package under `opt/` sits inert until you explicitly ask for it:

```vim
:packadd some-other-plugin
```

Verified: with a plugin under `opt/`, `exists('g:world_loaded')` is `0` before `:packadd world` and `1` immediately after — `packadd` sources that package's `plugin/` scripts on demand, same as if it had been under `start/` all along. This is the native answer to "lazy-load a plugin" — put it in `opt/`, and `:packadd` it from an autocommand, a mapping, or a filetype check, instead of paying its startup cost on every launch.

> ⚠️ **Gotcha:** `packpath` has to be set *before* Vim's startup package-loading step runs, which happens right after your `.vimrc` is sourced. If you're experimenting from the command line with `--cmd`, use `--cmd 'set packpath+=...'` rather than `-c`, since `-c` commands run too late to affect automatic `start/` loading — they'll still work for an explicit `:packadd`, but not for the "just works at startup" behavior `start/` is supposed to give you.

---

## `:helptags` — making a package's docs work with `:help`

A package's `doc/*.txt` file only becomes searchable through `:help` after its tags are generated:

```vim
:helptags ~/.vim/pack/mystuff/start/some-plugin/doc
```

This writes a `tags` file into that `doc/` directory from the `*tagname*`-style markers inside the help text — the same tag mechanism [Ch. 25](25-tags-and-navigation.md) covers for source code, applied to documentation instead. Verified: running `:helptags` against a `doc/` directory containing one `.txt` file with a `*HelloTest*` marker produces a `tags` file whose entry reads `HelloTest	hello.txt	/*HelloTest*`, and `:help HelloTest` then resolves correctly. Most plugins ship a pre-generated `doc/tags`, but if you install by hand (rather than through a manager that runs this step for you) and `:help SomePluginCommand` comes back with "no tags file," this is the fix.

---

## Why people still reach for a plugin manager

If native packages are this simple, why does almost every public `.vimrc` you'll find still use vim-plug, minpac, or something similar? Because "clone a repo into the right directory" scales badly by hand past a handful of plugins:

- **Declarative list, one source of truth.** Your plugin set lives as a list of names/URLs in your `.vimrc`, not as a directory tree you maintain by running `git clone` commands from memory.
- **Bulk update.** One command re-pulls every plugin, instead of you `cd`-ing into each one and running `git pull` yourself.
- **Bulk install from a fresh machine.** Point the manager at your `.vimrc`, run its install command once, and every plugin listed gets cloned — this is the actual killer feature for "I just got a new laptop."
- **On-demand loading as a first-class feature**, not a directory convention you have to remember and wire up yourself (some managers add lazy-loading triggers — "load this plugin only for this filetype," "load this plugin only when this command is first typed" — beyond what plain `opt/` + manual `:packadd` gives you).
- **Removal.** Delete the entry from the list and re-run the manager's cleanup step, instead of finding and `rm -rf`-ing the right directory yourself.

None of this is new *capability* — everything a plugin manager does, it does by ultimately writing directories into roughly the shape native packages already understand (some predate the native package system and use their own `runtimepath` manipulation instead, but the effect is the same). What you're buying is bookkeeping, not power.

---

## vim-plug and minpac, briefly

**vim-plug** is presently the most common choice: a single Vimscript file you source, plugins declared between `call plug#begin()` and `call plug#end()`, installed/updated with `:PlugInstall`/`:PlugUpdate`. It manages its own `runtimepath` additions rather than using the native `pack/` layout, and supports lazy-loading a plugin `on:` a specific command or `for:` a specific filetype directly in the declaration.

**minpac** takes the opposite philosophy: it's a thin layer *on top of* the native package system rather than a replacement for it. `minpac#add()` calls still result in real `pack/minpac/{start,opt}/` directories on disk — so if you ever remove minpac itself, your plugins keep working exactly as native packages, because that's what they already are.

Between the two, minpac is the more "vanilla Vim" — leaning choice if the goal is to stay close to native mechanisms; vim-plug is the more common choice because of its lazy-loading syntax and larger install base. Either way: install and configuration steps are specific to the tool and change over time, so treat the tool's own README as authoritative rather than a paraphrase here.

---

## A short, honest tour of plugin categories

This is not a tutorial on any one plugin's commands — that's out of scope, and the specifics change faster than a reference like this should track. It's a map of *what problem each category solves*, so you recognize the shape when you see it in someone else's config.

**Fuzzy finders** — `fzf.vim`, `CtrlP` — solve "open a file (or buffer, or line, or recent-file) by typing a few characters of its name," fuzzy-matched, with live-narrowing results in a popup. Bare Vim has `:find` (with `'path'` configured) and `Ctrl-n`/`Ctrl-p` for wildmenu completion on `:e`, but nothing with fuzzy, ranked, live-filtered matching — this category exists because that gap is real and heavily felt coming from almost any other editor.

**Git integration** — `fugitive` — brings Git operations into Vim as buffers and commands: `:Git blame` as a scrollable buffer aligned line-for-line with your file, `:Git diff`/`:Gdiffsplit` reusing Vim's own diff mode from [Ch. 19](19-diff-mode.md), staging hunks without leaving the editor. Bare Vim's answer is `:!git ...` ([Ch. 26](26-terminal-and-external-commands.md)) — functional, but text output rather than an editor-native view.

**Statusline replacements** — `lightline`, `airline` — replace Vim's default `'statusline'` rendering with a themeable, segment-based bar (mode, git branch, filetype, position) that's tedious to hand-roll in raw `'statusline'` syntax even though `'statusline'` itself is entirely native (and covered by `:help statusline` if you want to build one from scratch).

**Linting and completion engines** — `ALE`, `YouCompleteMe` — run external linters/compilers asynchronously and surface results in the sign column and location list, or provide semantic (not just keyword-based) completion by talking to language-specific backends. This is the category [Ch. 24](24-completion.md)'s closing section points at: everything Ch. 24 covers is built-in and keyword/tag-based, and these plugins (and, more recently, plugins that speak the Language Server Protocol) are what people reach for when they want semantically-aware completion and diagnostics instead.

Each of these categories has multiple competing plugins beyond the ones named — these are simply the long-standing, commonly-referenced examples in each category, not a ranking.

---

## Rules of thumb

- Native `pack/*/start` + `git clone` is a complete, working plugin system with zero extra tooling — reach for a manager because of *scale*, not because native packages don't work.
- `opt/` + `:packadd` is the built-in lazy-loading mechanism; a plugin manager's lazy-loading features are convenience syntax over the same idea.
- Set `packpath` (via `--cmd` if you're testing from the command line) before startup, not after — automatic `start/` loading happens early, right after your `.vimrc` is read.
- Run `:helptags` on any package's `doc/` directory that didn't ship a pre-built `tags` file, or `:help` won't find its topics.
- Pick a plugin manager for its bookkeeping (declarative list, bulk install/update/remove), not because it does anything a directory and `git` couldn't.
- Know the four categories (fuzzy finder, git integration, statusline, linting/completion) by the problem they solve, not by memorizing one plugin's full command set — the specific tool you'll reach for changes; the shape of the gap it fills doesn't.
- **Everything in Tiers 1–4 of this manual works with zero plugins.** This chapter is about what's available beyond that, not about anything you need.

---

*Previous: [22 — Vimscript in practice](22-vimscript-in-practice.md) · Next: [24 — Completion](24-completion.md)*
