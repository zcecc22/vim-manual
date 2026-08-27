# 24 — Completion

*After this chapter you can complete words, filenames, whole lines, and tags from inside Insert mode using nothing but built-in Vim, and you'll know exactly which popup key does what.*

---

## Keyword completion: `Ctrl-n` and `Ctrl-p`

The baseline, always-available completion in Vim is keyword completion, bound to `Ctrl-n` (next match) and `Ctrl-p` (previous match) in Insert mode. Type a prefix, press `Ctrl-n`, and Vim searches for `'iskeyword'`-matching words starting with that prefix — by default, scanning the current buffer, other buffers in other windows, other *loaded* buffers in the buffer list, unloaded buffers in the buffer list, tags, and included files, in that order (the exact scan order and sources are controlled by `'complete'`).

```
placeholder text only
```

With a second, already-loaded buffer containing `zzzalpha` and the cursor here, typing `zzz` then `Ctrl-n` completes to `zzzalpha` — pulled from the other buffer, not this one, because this one has no match of its own. Verified.

`Ctrl-p` does the identical scan in the opposite direction, which matters once there's more than one match: `Ctrl-n` first, then `Ctrl-n` again, cycles *forward* through matches (verified: `ba` + `Ctrl-n` + `Ctrl-n` over a buffer containing `banana` then `band` lands on `banana`, then `band`); `Ctrl-p` walks the same list backward from wherever you are.

> **Coming from a modeless editor:** there's no "autocomplete popup that appears as you type" by default — completion is always something you explicitly invoke with a key, mid-Insert. This is deliberate: Vim doesn't guess when you want completion, you ask for it.

---

## Scoping the source: the `Ctrl-x` completion sub-mode

Prefixing a completion key with `Ctrl-x` switches from "scan everything `'complete'` allows" to "scan exactly one specific source." Each of the following starts its own completion sub-mode — the second key only means what it means immediately after `Ctrl-x`:

| Keys | Source |
|---|---|
| `Ctrl-x Ctrl-n` | Current buffer *only* |
| `Ctrl-x Ctrl-f` | Filenames (relative to the buffer's directory, respecting `'path'`) |
| `Ctrl-x Ctrl-l` | Whole lines matching what you've typed so far |
| `Ctrl-x Ctrl-]` | Tags (see [Ch. 25](25-tags-and-navigation.md)) |
| `Ctrl-x Ctrl-o` | Omni-completion (below) |

`Ctrl-x Ctrl-n` is the precise complement to plain `Ctrl-n`: same keyword matching, but restricted to the buffer you're actually in. Verified: with the current buffer containing no `zzz`-prefixed word and a second, loaded buffer containing `zzzalpha`, typing `zzz` then `Ctrl-x Ctrl-n` produces **no completion at all** — the exact same setup that plain `Ctrl-n` completed successfully in the section above. Reach for this specifically when a common word elsewhere in your session (a variable name in a different file, say) keeps hijacking a completion you wanted scoped to the file you're editing.

`Ctrl-x Ctrl-f` completes filenames:

```
placeholder
```

Typing `af` then `Ctrl-x Ctrl-f` in a directory containing `afile.txt` completes to `afile.txt`. Verified.

`Ctrl-x Ctrl-l` completes an entire line, matching against other lines in the buffer that start the same way:

```
the quick brown fox
the q
```

`Ctrl-x Ctrl-l` on the second line completes it to `the quick brown fox`. Verified. This is the one to reach for on repetitive boilerplate lines — log statements, repeated assertions — where retyping the whole line by hand is wasted motion and the line already exists once nearby.

---

## Omni-completion: `Ctrl-x Ctrl-o` and `'omnifunc'`

Keyword completion doesn't know anything about a language's structure — it just matches character sequences. Omni-completion is the built-in mechanism for *semantically aware* completion: `'omnifunc'` names a function that Vim calls to compute candidates, and `Ctrl-x Ctrl-o` invokes whatever that function is currently set to.

You rarely set `'omnifunc'` yourself — filetype plugins set it for you, when `:filetype plugin on` is active (Vim ships omni-completion functions for a long list of languages under `$VIMRUNTIME/autoload/`). Verified on this build, with `filetype plugin on` and the filetype set explicitly:

| Filetype | `'omnifunc'` |
|---|---|
| `css` | `csscomplete#CompleteCSS` |
| `html` | `htmlcomplete#CompleteTags` |
| `javascript` | `javascriptcomplete#CompleteJS` |
| `xml` | `xmlcomplete#CompleteTags` |
| `php` | `phpcomplete#CompletePHP` |

For CSS specifically, given a buffer whose filetype is `css`, typing a partial property name and pressing `Ctrl-x Ctrl-o` invokes `csscomplete#CompleteCSS`, which understands CSS syntax well enough to offer only valid property/value completions at that position — not just "words that appear somewhere in this buffer." You can also write your own `'omnifunc'`: it's called twice per completion, once with a flag asking "where does the word start?" and once asking "what are the candidates for this base text?" — the same two-phase contract [Ch. 22](22-vimscript-in-practice.md)'s autoload conventions would let you package as a plugin, if you needed a fully custom completion source. `:help complete-functions` documents that contract if you go that route; writing one from scratch is beyond this chapter's scope.

---

## The popup menu keys

Once any completion is active — keyword, `Ctrl-x`-scoped, or omni — a small set of keys controls the popup itself, regardless of which source triggered it:

- **`Ctrl-n` / `Ctrl-p`** — move to the next/previous match in the popup (this is also how you keep cycling after the first `Ctrl-n`/`Ctrl-x ...` opened the menu).
- **`Ctrl-y`** — accept ("yes") the currently selected match and close the popup. Verified: `ba` + `Ctrl-n` (selects `banana`) + `Ctrl-y` leaves `banana` in the buffer.
- **`Ctrl-e`** — cancel completion and revert to exactly what you'd typed before it started. Verified: `ba` + `Ctrl-n` (inserts `banana`) + `Ctrl-e` leaves `ba` — not `banana`, and not empty.
- Continuing to type further characters, rather than pressing a control key, narrows the candidate list live.
- `Esc` (or leaving Insert mode any other way) also ends completion, but — unlike `Ctrl-e` — keeps whatever match was currently inserted rather than reverting it.

> ⚠️ **Gotcha:** `Ctrl-e` and `Ctrl-y` only behave this way *while the popup is active*. Once you've typed another character or otherwise closed the menu, both keys mean something else again (`Ctrl-e`/`Ctrl-y` are also the scroll-window-by-one-line keys in other contexts) — this is a small window of key-remapping that only exists during an active completion.

---

## `'completeopt'`

`'completeopt'` controls how the popup itself behaves. The default on a stock build is `menu,preview`; the flags worth knowing:

- `menu` — show the popup menu at all (without it, completion still works, just silently, cycling through matches with no visible list).
- `menuone` — show the menu even when there's only one match (useful paired with `longest`, since otherwise a single match completes silently and gives no visual confirmation).
- `longest` — insert only the longest common prefix of all matches, rather than the full first match, and let you keep typing or explicitly select from the menu to go further.
- `preview` — show extra information about the selected match in the preview window, when the completion source provides it (most useful for omni-completion on typed languages).
- `noselect` — don't auto-select a match; you have to explicitly move to one before `Ctrl-y` accepts anything.

Verified: with `'completeopt'` set to `longest,menuone`, typing `ba` against a buffer containing `banana` and `bandage` and pressing `Ctrl-n` inserts `ban` — the longest common prefix of both matches — not the full first match. Without `longest`, the same buffer and keys insert the complete first match instead.

---

## Where this stops and LSP-based plugins start

Everything in this chapter is either literal-text matching (keyword, filename, whole-line, tag) or a hand-written function you or a filetype plugin supplies (omni-completion). None of it understands your code the way a real compiler or type-checker does — it can't tell you a function's actual parameter types, or that a completion candidate is out of scope, or rename a symbol correctly across files.

That gap is what Language Server Protocol–based plugins fill: a background process that actually parses and type-checks your code (or your project's language server does) feeds completion, diagnostics, and navigation back into the editor. That's a real and common reason people add a completion plugin on top of everything above — but the protocol itself, and how to configure a client for it, is out of scope for a vanilla-Vim reference: this manual stops at the built-in mechanisms this chapter covers, and at naming *why* people reach further, not at teaching what they reach for.

---

## Rules of thumb

- `Ctrl-n`/`Ctrl-p` are always available and need no configuration — reach for them first, for anything already spelled out somewhere in your open buffers.
- Use `Ctrl-x Ctrl-n` specifically when you want completion scoped to *this* buffer only, ignoring matches from other open files.
- `Ctrl-x Ctrl-f` and `Ctrl-x Ctrl-l` are underused — filename and whole-line completion save real retyping on paths and boilerplate lines.
- `'omnifunc'` is usually already set for you by a filetype plugin; `Ctrl-x Ctrl-o` is the key that invokes whatever it's currently set to.
- `Ctrl-y` accepts, `Ctrl-e` reverts — and both only mean that while the completion popup is actually open.
- Add `menuone` to `'completeopt'` if you're also using `longest`, so a single match still shows visual confirmation instead of completing silently.
- Built-in completion is text/tag-based, not semantic — an LSP-based plugin is the honest next step once you want type-aware completion, not a built-in Vim feature.

---

*Previous: [23 — The plugin ecosystem](23-the-plugin-ecosystem.md) · Next: [25 — Tags and navigation](25-tags-and-navigation.md)*
