# 26 — Terminal and external commands

*After this chapter you can run shell commands, pipe buffer text through them, and populate the quickfix list from a build/lint tool, all without leaving Vim.*

---

## Running a shell command: `:!cmd`

`:!` runs a command in a subshell and shows you its output, without touching the buffer at all:

```vim
:!echo running_shell_cmd
```

Verified: this prints the command's output (`running_shell_cmd`), then Vim's usual "press ENTER to continue" prompt, and the buffer is completely unchanged afterward. This is the quickest way to run something adjacent to your editing — compile a single file, check `git status`, list a directory — without suspending Vim or switching to another terminal.

`:!!` repeats the last `:!` command, the same way `!!` at a shell repeats your last command — useful when you're re-running a build after each small edit.

---

## Reading command output into the buffer: `:r !cmd`

`:r !cmd` runs a command and inserts its output as new lines, immediately **after** the current line — the same insertion point as `:r {file}`, just sourced from a command's stdout instead of a file's contents.

```
first line
second line
```

Cursor on `first line`, `:r !echo hello_from_shell`:

```
first line
hello_from_shell
second line
```

Verified. This is the general escape hatch for "pull the output of some command into my buffer" — a `date` stamp, a generated boilerplate block, the result of a one-off script — without a round trip through a separate file.

> ⚠️ **Gotcha:** the insertion point is *the current line*, not "the top of the file" or "the end of the buffer." If you run `:r !cmd` right after opening a file, before moving the cursor anywhere, double-check where it actually landed — it's easy to assume it went to the top and to instead find it inserted somewhere you didn't expect.

---

## Filtering text through an external command

Where `:r !cmd` only ever *adds* lines, the filter form of `!` **replaces** a range of lines with the output of running them through an external command — the range becomes the command's stdin, and the command's stdout replaces those exact lines.

```vim
:%!sort
```

Given:

```
banana
apple
cherry
```

`:%!sort` (the whole buffer, `%`, piped through the external `sort`) produces:

```
apple
banana
cherry
```

Verified. Any range works the same way — `:5,10!sort`, `:'<,'>!sort` over a Visual selection, or a `:g/pattern/` range if you need something more selective than contiguous lines. The command can be anything that reads stdin and writes stdout: `sort`, `column -t`, a one-off `awk` script, a formatter — Vim doesn't care what it is, only that it's willing to act as a text filter.

### The Normal-mode equivalents: `!!` and `!{motion}`

The same filtering mechanism has Normal-mode spellings that don't require typing a line-number range by hand. `!!` filters just the current line:

```vim
!!sort
```

`!` is an operator like `d` or `c` ([Ch. 04](04-operators-and-text-objects.md)) — `!!` is its "current line" shorthand, the same pattern as `dd`/`yy`. `!{motion}` filters from the current line through wherever the motion lands, exactly like any other operator+motion pairing:

```vim
!2jsort
```

filters the current line plus two lines down (three lines total) through `sort` — equivalent to `:.,.+2!sort` typed by hand. Both forms open the command line pre-filled with the resolved range (`:.,.+2!`, in the example above) and wait for you to type the command and press Enter; verified interactively (this specific mechanism doesn't drive correctly through a non-interactive/headless Vim invocation, since it depends on the command-line UI actually being live — worth knowing if you ever try to script it, but irrelevant to normal, interactive use).

> **Coming from a modeless editor:** there usually isn't a direct analog to "select some lines, run them through an arbitrary shell command, replace them with the result" as a single built-in keystroke — you'd normally copy out, run a command in a terminal, and paste back. `!{motion}`/`!!`/`:{range}!cmd` collapse that whole round trip into one operation.

---

## `:terminal`

`:terminal` opens a real, interactive shell inside a Vim window — not a filter, not a one-shot command, an actual running terminal you can type into, run a REPL in, or watch a long build in, while the rest of your buffers stay open in other windows.

```vim
:terminal
```

This requires Vim to have been compiled with the `+terminal` feature — check with:

```
$ vim --version | grep -o '+terminal\|-terminal'
```

**On this build, `+terminal` is present** (Vim 9.1, Huge, no GUI). Where it isn't (some minimal/tiny builds strip it), `:terminal` simply doesn't exist as a command. Once open, the terminal window behaves like any other window for splitting/navigation purposes (`Ctrl-w` commands from [Ch. 10](10-files-buffers-windows-tabs.md) all apply), but it's in its own mode while the shell inside it has focus — `Ctrl-\ Ctrl-n` drops you from terminal-job mode back to Normal mode over that window, the way `Esc` would in an ordinary buffer.

Reach for `:terminal` when you want a shell *alongside* your editing session for something genuinely interactive (a debugger, a REPL, `git rebase -i`) — for anything that's really just "run this command and show me the output" or "run this command and use its output," `:!`, `:r !`, and the filter operators above are more direct and don't require managing a persistent job.

---

## `'makeprg'` and `:make`

`:make` runs whatever `'makeprg'` is set to (default: `make`, i.e. plain `make` with no arguments) and parses its output into the quickfix list using `'errorformat'` — the same quickfix list [Ch. 18](18-multi-file-operations.md) covers for `:grep`/`:vimgrep` results. This is what turns "run my build or linter" into "jump directly to each error," instead of reading raw tool output and finding the file/line yourself.

Verified: with `'makeprg'` pointed at a script that emits `file:line:col: message` lines and `'errorformat'` set to match that shape, `:make` runs the script, populates the quickfix list with one entry per matched line, and **jumps the cursor to the first error's exact file and line automatically** — no separate `:cfirst` needed for the first one. `:clist` afterward showed both parsed entries correctly, each with the right file, line, and message text.

```vim
:make
:copen
```

`'makeprg'` doesn't have to be literal `make` — pointing it at a linter, a test runner, or any other build-like tool, paired with an `'errorformat'` that matches that tool's output shape, is the standard way to get *any* external tool's results into quickfix navigation. Once populated, every quickfix command from Ch. 18 — `:cnext`/`:cprev`, `:cdo`, `:copen` — works identically regardless of whether `:vimgrep`, `:grep`, or `:make` put the entries there.

---

## Rules of thumb

- `:!cmd` for "run this and show me the output" with no effect on the buffer; `:r !cmd` when you want that output inserted as text, after the current line.
- `:{range}!cmd` (or `!!`/`!{motion}` from Normal mode) replaces the range with the command's output — this is a filter, not an insertion; know the difference before running one on a range you care about.
- `!{motion}` composes like any other operator — `!2j`, `!}`, `!ip` all resolve to a range the same way `d2j`/`d}`/`dip` would.
- Check `+terminal` with `vim --version` before relying on `:terminal` in a script or a minimal build — it isn't guaranteed to be compiled in.
- `'makeprg'`/`'errorformat'` aren't tied to literal `make` — point them at any tool that produces file/line-shaped output, and `:make` becomes "run this tool, then let me navigate its results with quickfix."
- Once results are in the quickfix list, it doesn't matter whether `:grep`, `:vimgrep`, or `:make` put them there — the navigation commands from Ch. 18 are the same either way.

---

*Previous: [25 — Tags and navigation](25-tags-and-navigation.md) · Next: [27 — Advanced regex and substitution](27-advanced-regex-and-substitution.md)*

*Tier 4 complete.*
