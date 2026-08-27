# Vim Cheatsheet

Fast lookup. Each section links to the chapter that explains it.

---

## Modes · [Ch. 01](docs/01-orientation.md)

```vim
Esc                 " -> Normal mode, from almost anywhere
i a I A o O         " Normal -> Insert (see below)
v V Ctrl-v          " Normal -> Visual / Visual-line / Visual-block
:                   " Normal -> Command-line
R                   " Normal -> Replace (typing overwrites instead of inserting)
Ctrl-o              " Insert -> one Normal command, then back to Insert
```

`:q` quit · `:q!` quit, discard changes · `:wq` / `:x` save and quit (`:x` skips writing if unchanged) · `ZZ` = `:x` · `ZQ` = `:q!`.

---

## Motions · [Ch. 02](docs/02-basic-motions.md)

```vim
h j k l             " left/down/up/right, one char/line
w b e ge            " word start forward/back, word end fwd/back
W B E gE            " same, but WORD (whitespace-delimited, ignores punctuation)
0 ^ $ g_            " start of line, first non-blank, end of line, last non-blank
gg G                " first line, last line
5G  :5              " go to line 5
H M L               " top/middle/bottom of visible screen
Ctrl-f/b  Ctrl-d/u   " page fwd/back, half-page down/up
f{c} F{c}           " to next/prev occurrence of char c, on this line
t{c} T{c}           " up to (before) next/prev occurrence of char c
;  ,                " repeat last f/F/t/T, forward / reversed
```

Any motion takes a count prefix: `3w`, `10j`, `4fx`.

---

## Insert mode and basic edits · [Ch. 03](docs/03-insert-mode-and-basic-edits.md)

```vim
i a                 " insert before / after cursor
I A                 " insert at first non-blank / at end of line
o O                 " open new line below / above, enter insert
x X                 " delete char under / before cursor
r{c}                " replace one char with c, stay in Normal
R                   " Replace mode until Esc
s S                 " substitute char / whole line (delete + insert)
u  Ctrl-r           " undo / redo
.                   " repeat last change exactly
```

`.` repeats the last *change* — an insert, a delete, a `:s`-like operator run — not a motion by itself. Make one deliberate change per action and `.` becomes a free macro.

---

## Operators and text objects · [Ch. 04](docs/04-operators-and-text-objects.md)

```vim
d c y               " delete / change / yank  (operator, needs a motion or object)
gu gU g~            " lowercase / uppercase / toggle case
=                   " reindent
dw  ciw  y$  d/foo  " operator + motion: delete word, change inner word, yank to EOL, delete to match
dd cc yy             " double the operator: act on the whole line
```

```vim
iw aw               " inner word / a word (a word + trailing space)
i" a"  i' a'  i` a`  " inner/a quoted string
i( a(  i{ a{  i[ a[  " inner/a bracket pair (also `ib`/`ab`, `iB`/`aB`)
it at               " inner/a tag (HTML/XML)
ip ap               " inner/a paragraph
is as               " inner/a sentence
```

`i` = just the contents. `a` = contents plus the delimiter/surrounding whitespace. `ci"` is the single most-used text object in real editing.

---

## Visual mode · [Ch. 05](docs/05-visual-mode.md)

```vim
v                   " charwise visual
V                   " linewise visual
Ctrl-v              " blockwise visual
o                   " swap which end of the selection is active
gv                  " reselect the last visual selection
d c y  > <  gu gU   " any operator works on the selection instead of a motion
I A                 " (blockwise only) insert/append on every line of the block
```

Blockwise `I`/`A` only shows the edit on one line until you leave Insert mode — that's normal, not a bug.

---

## Search · [Ch. 06](docs/06-search.md)

```vim
/pattern<CR>  ?pattern<CR>   " search forward / backward
n N                          " repeat search, same direction / reversed
* #                          " search word under cursor, forward / backward
/pattern/e                   " land on the END of the match instead of the start
/pattern/+1                  " land one line below the match
:set incsearch hlsearch      " live preview while typing, highlight all matches
```

See [Ch. 16](docs/16-regular-expressions-in-vim.md) for the pattern syntax itself — it is not PCRE.

---

## Registers, yank, and paste · [Ch. 07](docs/07-registers-yank-and-paste.md)

```vim
"" (unnamed)        " every yank/delete lands here unless you name a register
"0                  " most recent YANK only (deletes don't touch "0)
"1 .. "9            " ring of recent deletes/changes, "1 most recent
"a .. "z            " named registers you control; "A appends instead of overwriting
"+                  " system clipboard  ·  "*  selection clipboard (X11)   <!-- requires +clipboard -->
".  "%  "/           " last inserted text · current filename · last search pattern
"_                  " black hole — deletes here vanish, unnamed register untouched
```

Check `+clipboard` with `:echo has('clipboard')` before relying on `"+`/`"*` — without it they silently act as an empty register rather than erroring.

```vim
p P                 " paste after / before cursor
"ayy  "ap           " yank a line into register a, then paste it explicitly
gp gP               " paste and leave cursor after the pasted text
```

⚠️ A **delete** overwrites `""` and shifts the `"1`-`"9` ring. A **yank** overwrites `""` and `"0`, nothing else. Deleting between a yank and its paste is the classic "wrong thing pasted" bug — check [Ch. 07](docs/07-registers-yank-and-paste.md).

---

## Marks and jumps · [Ch. 08](docs/08-marks-and-jumps.md)

```vim
m{a-zA-Z}           " set mark at cursor (lowercase: buffer-local, uppercase: global)
`{mark}             " jump to mark's exact position
'{mark}             " jump to mark's line, column 1
``                  " jump back to position before the last jump
`.  `^  `[ `]        " last change · last insert exit · start/end of last yank/change
Ctrl-o  Ctrl-i       " back / forward through the jumplist
g;  g,               " back / forward through the changelist
:jumps  :changes     " list either list
```

---

## Substitution and command-line mode · [Ch. 09](docs/09-substitution-and-command-line-mode.md)

```vim
:s/pat/rep/          " current line, first match only
:s/pat/rep/g         " current line, all matches   (g = global ON THIS LINE)
:%s/pat/rep/g        " whole file
:'<,'>s/pat/rep/g    " visual selection (auto-filled after using v/V/Ctrl-v then :)
:.,+3s/pat/rep/       " current line through 3 lines below
:'a,'bs/pat/rep/      " between mark a and mark b
```

Flags: `g` all matches per line · `c` confirm each · `i`/`I` force case-insensitive/sensitive.

```vim
:normal dw           " run Normal-mode keys from Ex mode (obeys your mappings)
:normal! dw          " same, but ignores mappings — safer inside scripts
Ctrl-r {reg}         " on the command line, insert a register's contents
Ctrl-r Ctrl-w         " insert the word under the cursor
q:                   " open the command-line window, edit history as a real buffer
```

---

## Files, buffers, windows, tabs · [Ch. 10](docs/10-files-buffers-windows-tabs.md)

```vim
:e file  :e!         " edit a file / reload discarding changes
:w  :w file          " write / write a copy (doesn't rename the buffer)
:ls  :bn  :bp  :b N   " list buffers, next, previous, jump by number/name
:bd                  " remove a buffer from the list entirely
:sp  :vsp            " horizontal / vertical split
Ctrl-w h/j/k/l        " move focus between splits
Ctrl-w s/v/c/o        " split horiz/vert, close current, close all-but-current
Ctrl-w +/-/</>         " resize current split
:tabnew  gt  gT       " new tab, next tab, previous tab
```

Buffer = the text in memory. Window = a viewport onto a buffer. Tab = a saved layout of windows. Two windows can show — and edit — the same buffer at once.

---

## .vimrc and options · [Ch. 11](docs/11-vimrc-and-options.md)

```vim
set number relativenumber
set expandtab shiftwidth=2 tabstop=2
set ignorecase smartcase
set hidden
set wildmenu
set scrolloff=5
set clipboard=unnamedplus   " requires +clipboard, see :version
let mapleader = " "         " must come BEFORE any mapping that uses <Leader>
```

`:set opt?` shows current value · `:set opt!` (or `set invopt`) toggles a boolean · `:verbose set opt?` shows which script last set it ([Ch. 32](docs/32-debugging-your-vimrc.md)).

---

## Key mapping · [Ch. 12](docs/12-key-mapping.md)

```vim
nnoremap <Leader>w :w<CR>          " Normal-mode mapping, non-recursive
vnoremap <Leader>y "+y             " Visual-mode mapping
inoremap <C-e> <End>               " Insert-mode mapping
nnoremap <expr> j (v:count ? 'j' : 'gj')
nnoremap <buffer> <Leader>r :ReloadThisFileType<CR>
```

⚠️ Use `noremap`, not `map`, unless you specifically want your mapping to trigger other mappings. `nnoremap` / `vnoremap` / `inoremap` / `cnoremap` are mode-scoped and almost always what you want.

---

## Autocommands · [Ch. 13](docs/13-autocommands.md)

```vim
augroup MyGroup
  autocmd!
  autocmd BufWritePre * :%s/\s\+$//e
  autocmd FileType python setlocal shiftwidth=4
augroup END
```

⚠️ Always wrap autocommands in `augroup NAME` / `autocmd!` / `augroup END`. Without the `autocmd!` reset, re-sourcing your vimrc registers the same autocommand again — and it fires N times for N sources.

---

## Folding · [Ch. 14](docs/14-folding.md)

```vim
zf{motion}           " create a fold (manual method)
zo zc za              " open / close / toggle fold under cursor
zR zM                 " open all folds / close all folds
zj zk                 " jump to next / previous fold
set foldmethod=indent " or: manual, syntax, expr, marker
```

---

## Macros · [Ch. 15](docs/15-macros.md)

```vim
qa ... q              " record into register a, then stop
@a                     " play register a once
@@                     " repeat the last @-played macro
10@a                   " play register a 10 times
:let @a='0f(ce  '      " write a macro's contents directly
:'<,'>normal @a         " run macro over a visual range
:g/pattern/normal @a    " run macro on every line matching pattern
```

Prefer search-based motions (`f`, `/`) over fixed counts inside a macro meant to repeat over lines of varying shape.

---

## Regex in Vim · [Ch. 16](docs/16-regular-expressions-in-vim.md)

```vim
\d \D  \w \W  \s \S    " digit/non, word-char/non, space/non   (magic mode)
\< \>                  " word boundaries (start / end)
\( \)  \1               " group, backreference             (magic: needs backslash)
\+  \?  \{n,m}           " one-or-more, optional, range      (magic: needs backslash)
\|                       " alternation                       (magic: needs backslash)
```

```vim
\v(foo|bar)\d+           " very magic: parens/+/| work bare, closer to PCRE
\c  \C                   " force case-insensitive / case-sensitive for this pattern
```

⚠️ Default (`magic`) mode needs a **backslash** in front of `(`, `+`, `?`, `{`, `|` to make them special — the opposite of PCRE. Prefix a pattern with `\v` when you want PCRE-like syntax.

---

## Advanced text objects and motions · [Ch. 17](docs/17-advanced-text-objects-and-motions.md)

```vim
( )                  " sentence back / forward
{ }                  " paragraph back / forward
%                    " jump to matching bracket/paren/brace
gn gN                " select the NEXT/previous search match as a text object
2i)                  " counts compose with text objects
```

`cgn` = "change the next match of my last search," repeatable with `.` across every occurrence — one of the highest-leverage combos in the book.

---

## Multi-file operations · [Ch. 18](docs/18-multi-file-operations.md)

```vim
:args *.js            " set the arglist
:argdo %s/foo/bar/ge | update   " run a command over every file in the arglist
:bufdo %s/foo/bar/ge | update   " same, but over every open buffer
:copen  :cnext  :cprev  :cdo    " quickfix list, global
:lopen  :lnext  :lprev          " location list, window-local
:vimgrep /pat/ **/*.py           " search into the quickfix list
:set grepprg=rg\ --vimgrep       " point :grep at ripgrep
```

---

## Diff mode · [Ch. 19](docs/19-diff-mode.md)

```vim
vimdiff a.txt b.txt   " or: vim -d a.txt b.txt
]c  [c                " next / previous diff hunk
do                     " diff OBTAIN — pull the other window's version into this one
dp                     " diff PUT — push this window's version into the other
:diffupdate            " recompute after manual edits
:diffget LOCAL/REMOTE   " during a git merge conflict three-way diff
```

---

## Formatting and spelling · [Ch. 20](docs/20-formatting-and-spelling.md)

```vim
gq{motion}  gqq  gqap   " reflow to 'textwidth'
gw{motion}               " reflow, but keep the cursor where it was
set textwidth=80
set formatoptions+=n     " recognize numbered lists when reflowing
set formatoptions+=c,o   " reflow comments too, and auto-insert comment leader on o/O
```

```vim
set spell spelllang=en_us
]s [s                 " next / previous misspelling
z=                    " suggestions for word under cursor
zg zw                  " permanently mark word as good / wrong
```

---

## Vimscript · [Ch. 21](docs/21-vimscript-basics.md) · [Ch. 22](docs/22-vimscript-in-practice.md)

```vim
let x = 42
let s:name = 'local to this script'
let g:name = 'global'

function! Double(n)
  return a:n * 2
endfunction

if condition
elseif other
else
endif

for item in mylist
endfor

command! MyCmd call MyFunction()
```

Scope prefixes: `g:` global · `s:` script-local · `l:` function-local · `b:`/`w:`/`t:` buffer/window/tab-local · `a:` function argument · `v:` Vim built-in.

---

## The plugin ecosystem · [Ch. 23](docs/23-the-plugin-ecosystem.md)

```vim
:packadd pluginname     " load a package sitting in pack/*/opt
:helptags path/to/doc    " (re)generate help tags for a package's docs
```

Native `pack/*/start` (auto-loaded) and `pack/*/opt` (loaded via `:packadd`) are the zero-dependency baseline. A plugin manager (vim-plug, minpac) just automates fetch/update/lazy-load bookkeeping on top of that.

---

## Completion · [Ch. 24](docs/24-completion.md)

```vim
Ctrl-n  Ctrl-p          " keyword completion, all open buffers
Ctrl-x Ctrl-n            " keyword completion, current buffer only
Ctrl-x Ctrl-f             " filename completion
Ctrl-x Ctrl-l             " whole-line completion
Ctrl-x Ctrl-o             " omni-completion (uses 'omnifunc')
Ctrl-x Ctrl-]             " tag-based completion
Ctrl-y  Ctrl-e            " accept / cancel, while the popup is open
```

---

## Tags and navigation · [Ch. 25](docs/25-tags-and-navigation.md)

```vim
$ ctags -R .            " generate a tags file (shell, not Vim)
set tags=./tags;        " trailing ; enables upward search through parent dirs
Ctrl-]                  " jump to definition of word under cursor
Ctrl-t   :pop            " pop back one level of the tag stack
:tags                   " show the whole tag stack
g]  :tselect             " show candidates when a tag name is ambiguous
```

---

## Terminal and external commands · [Ch. 26](docs/26-terminal-and-external-commands.md)

```vim
:!cmd                    " run a shell command, show output, buffer untouched
:r !cmd                  " insert a command's output after the current line
:%!sort                  " filter the whole buffer through an external command
!ip  !!                  " filter a paragraph / current line through a command
:terminal                " open a real terminal in a window (needs +terminal)
set makeprg=...  :make    " run a build/lint tool, results land in quickfix
```

---

## Advanced regex and substitution · [Ch. 27](docs/27-advanced-regex-and-substitution.md)

```vim
\zs \ze                  " constrain the actual match start/end within a bigger pattern
foo\@=  foo\@!            " lookahead / negative lookahead
bar\@<=  bar\@<!           " lookbehind / negative lookbehind
:s/\d\+/\=submatch(0)+1/g  " \= runs a Vimscript expression per match
\{-}                       " non-greedy quantifier
```

---

## Sessions and viminfo · [Ch. 28](docs/28-sessions-and-viminfo.md)

```vim
:mksession! ~/.session.vim   " save open windows/tabs/buffers/cwd/folds
vim -S ~/.session.vim         " restore it
:oldfiles                     " files remembered in viminfo, across restarts
Ctrl-o                        " (from :oldfiles / after startup) reopen a recent file
```

---

## Digraphs and encoding · [Ch. 29](docs/29-digraphs-and-encoding.md)

```vim
Ctrl-k e'                " insert é via digraph (Insert mode)
Ctrl-v u00e9              " insert a raw Unicode codepoint by hex
:digraphs                " list all available digraphs
set fileformat=unix       " line-ending style: unix / dos / mac
set list listchars=tab:>-,trail:.  " make whitespace visible
```

---

## Performance and large files · [Ch. 30](docs/30-performance-and-large-files.md)

```vim
vim --startuptime out.log file   " profile your own startup
:profile start prof.log
:profile func *
:profile file *
```

For a huge file: `set syntax=off`, `set foldmethod=manual`, check `synmaxcol`, consider `less`/`sed`/`awk` instead of opening it at all.

---

## The expression register and advanced registers · [Ch. 31](docs/31-expression-register-and-advanced-registers.md)

```vim
Ctrl-r =              " (Insert or Command-line mode) evaluate an expression, insert result
:let @a = 'text'      " write a register directly
:call setreg('a', 'text', 'l')   " set contents AND type: v/c=char, V/l=line, b=block
:echo getreg('a')  :echo getregtype('a')
"_dd                  " delete the line, discard it — unnamed register untouched
```

---

## Debugging your vimrc · [Ch. 32](docs/32-debugging-your-vimrc.md)

```vim
:verbose set opt?          " which script last set this option
:verbose map <Leader>w      " where this mapping was defined (and if it was overridden)
:scriptnames                " every script loaded, in load order
:messages                   " accumulated messages/errors since startup
```

---

## Common gotchas

| Trap | Chapter |
|---|---|
| Vim regex needs `\(`, `\+`, `\|` in default magic mode — not PCRE | [16](docs/16-regular-expressions-in-vim.md) |
| `map`/`vmap`/etc. are recursive; use `noremap` variants unless you mean it | [12](docs/12-key-mapping.md) |
| Missing `augroup ... autocmd! ... augroup END` fires autocommands once per `:source` | [13](docs/13-autocommands.md) |
| A delete overwrites `""` and the `"1`-`"9` ring; only a yank touches `"0` | [07](docs/07-registers-yank-and-paste.md) |
| `mapleader` set *after* a mapping that uses `<Leader>` leaves it bound to the old value | [11](docs/11-vimrc-and-options.md) |
| `:s` without `g` only replaces the first match **per line** | [09](docs/09-substitution-and-command-line-mode.md) |
| Switching buffers with unsaved changes fails (`E37`) unless `'hidden'` is set | [10](docs/10-files-buffers-windows-tabs.md) |
| A tab is a window *layout*, not a list of open files | [10](docs/10-files-buffers-windows-tabs.md) |
| `do`/`dp` direction in diff mode is easy to get backwards — verify before trusting memory | [19](docs/19-diff-mode.md) |
| `gq` falls back to window width with no `'textwidth'` set | [20](docs/20-formatting-and-spelling.md) |
| Bare variable names outside a function behave like `g:` and can collide | [22](docs/22-vimscript-in-practice.md) |
| `-u NONE` alone still leaves `'compatible'` set — pair it with `-N` for a clean modern baseline | [11](docs/11-vimrc-and-options.md) |
| `!!`/`!{motion}` and `:r !cmd` behave oddly under a real pty vs. scripted batch mode — test interactively | [26](docs/26-terminal-and-external-commands.md) |
| Deleting text you meant to discard overwrites the register you actually wanted — use `"_d` | [31](docs/31-expression-register-and-advanced-registers.md) |
