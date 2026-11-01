# Vim Shortcuts (Cheat Sheet)

This is a practical “daily driver” Vim cheat sheet.

## Modes
- **Normal**: default (navigate/operate)
- **Insert**: `i` / `a` / `o` (type text)
- **Visual**: `v` (char) / `V` (line) / `⌃v` (block)
- **Command-line**: `:` (commands like `:w`, `:q`)
- **Return to Normal**: `Esc` (or `⌃[` )

## Moving around (Normal mode)
- **Basic**: `h` `j` `k` `l`
- **Words**: `w` (next word) / `b` (prev word) / `e` (end of word)
- **Line**: `0` (start) / `^` (first non-blank) / `$` (end)
- **Screen**: `H` (top) / `M` (middle) / `L` (bottom)
- **Scroll**: `⌃u` (up) / `⌃d` (down) / `⌃b` (page up) / `⌃f` (page down)
- **Scroll by line**: `⌃e` (down) / `⌃y` (up), cursor stays put
- **Reposition view**: `zz` (cursor line to middle) / `zt` (top) / `zb` (bottom)
- **Jumps**: `⌃o` (back) / `⌃i` (forward), e.g. after `gg`, `G`, a search or `gd`
- **File**: `gg` (top) / `G` (bottom) / `:{n}` (line n)
- **Brackets**: `%` (toggle between a bracket and its match; press again to jump back. Off a bracket, it uses the next one on the line) / `[(` `])` (back/forward to the enclosing `(` `)`) / `[{` `]}` (same for `{` `}`). Vim has no equivalent for `[ ]`: use `%`, or a text object such as `vi[`
- **Find in line**: `f{c}` / `F{c}` (to char) / `t{c}` / `T{c}` (to before char) / `;` (repeat) / `,` (reverse)

## Insert/append new text
- **Insert**: `i` (before cursor) / `I` (start of line)
- **Append**: `a` (after cursor) / `A` (end of line)
- **New line**: `o` (below) / `O` (above)

## Editing (Normal mode)
- **Delete**: `x` (char) / `dd` (line) / `D` (to end of line)
- **Change**: `cw` (word) / `cc` (line) / `C` (to end of line)
- **Yank (copy)**: `yy` (line) / `y{motion}`
- **Paste**: `p` (after) / `P` (before)
- **Undo/redo**: `u` / `⌃r`
- **Repeat last change**: `.`

## Operators + motions (the core idea)
Most edits look like: **operator + motion**
- **Operators**: `d` (delete), `c` (change), `y` (yank)
- **Examples**:
  - `dw` delete word
  - `ciw` change inner word
  - `yap` yank a paragraph
  - `d$` delete to end of line

## Text objects (very useful)
Use with `d`, `c`, `y`, `v`:
- **Words**: `iw` (inner word) / `aw` (a word)
- **Quotes/paren/brackets**: `i"` `a"` / `i)` `a)` / `i]` `a]` / `i}` `a}`
- **Paragraph**: `ip` / `ap`

## Visual mode
- **Select**: `v` / `V` / `⌃v`
- **Indent**: `>` / `<` (repeat with `.`)
- **Comment-style block edits**: `⌃v` then select, then `I` to insert on each line (finish with `Esc`)

## Search / navigation jumps
- **Search**: `/pattern` (forward) / `?pattern` (backward)
- **Next/prev match**: `n` / `N`
- **Word under cursor**: `*` (next) / `#` (prev)
- **Jump list**: `⌃o` (older) / `⌃i` (newer) / `:jumps` (show it). Jumps are big moves: `gg`, `G`, `%`, searches, `gd`, marks
- **Toggle last jump**: `''` (back to the line you jumped from; press again to return)
- **Marks (saved points)**: `ma` sets mark `a`; `'a` goes to its line, `` `a `` to the exact column
  - lowercase `a`–`z` are per file; uppercase `A`–`Z` are global and open the file too (`mA` … `'A`)
  - `:marks` lists them; `:delm a` deletes one, `:delm!` all lowercase ones
- **Change list**: `` `. `` (last change) / `g;` (older change) / `g,` (newer change)

## Substitute (search & replace)
- **Current line**: `:s/old/new/`
- **Current line (all)**: `:s/old/new/g`
- **Whole file**: `:%s/old/new/g`
- **Confirm each**: add `c` → `:%s/old/new/gc`

## Buffers, windows (splits), tabs
- **Buffers**: `:ls` (list) / `:bnext` (`:bn`) / `:bprev` (`:bp`) / `:buffer {n}` / `:bd` (close a buffer)
- **Splits**: `:split` (`:sp`, horizontal) / `:vsplit` (`:vs`, vertical) · or `⌃w s` / `⌃w v`
- **Move between splits**: `⌃w h` / `⌃w j` / `⌃w k` / `⌃w l` (or `⌃w w` to cycle)
- **Resize splits**: `⌃w +` / `⌃w -` (taller/shorter) · `⌃w >` / `⌃w <` (wider/narrower) · `⌃w =` (equalise) · `⌃w _` (max height) · `⌃w |` (max width)
- **Rearrange**: `⌃w H/J/K/L` (move window to edge) · `⌃w r` (rotate) · `⌃w x` (swap)
- **Close split**: `:q` (or `⌃w c`) · `⌃w o` (close all others)
- **Tabs**: `:tabnew` / `:tabedit {file}` (open) · `:tabclose` / `:tabonly` (close others) · `gt` / `gT` (next/prev) · `{N}gt` (go to tab N) · `:tabs` (list)

## Saving & quitting
- **Save**: `:w`
- **Quit**: `:q`
- **Save & quit**: `:wq`
- **Quit without saving**: `:q!`

## Registers & system clipboard (macOS)
- **Unnamed register**: default yank/delete/paste
- **Named register**: `"a` … `"z` (e.g., `"ayy` then `"ap`)
- **Register `0` (yank register)**: your *last yank* (copy) is stored here, even if you delete afterwards (handy: `"0p`).
- **Numbered registers `1`–`9`**: recent deletes/changes (roughly “clipboard history” for deletions). Example: `"1p`.
- **Small delete register `-`**: small deletes like `x`, `dw` (varies by operation).
- **Black hole register `_`**: delete/change without overwriting your paste buffer. Examples:
  - `"_dd` delete line but keep what you yanked earlier
  - `"_caw` change a word without clobbering clipboard
- **System clipboard** (if Vim supports it):
  - `"+y` / `"+p`: use the OS clipboard
  - `"*y` / `"*p`: “selection” clipboard (often same as `+` on macOS, depends on build)
  - Example: `"+yy` then paste in another app with `⌘V`

## Macros
- **Record macro**: `q{a-z}` … do actions … `q`
- **Run macro**: `@{a-z}`
- **Run N times**: `{N}@{a-z}`

---

_Sections below added 2026-11-01, following MichaelsTechTutorials' 5½-hour “Complete Vim Tutorial” (standard Vim), plus a few high-value extras at the end._

## Folding
Collapse/expand regions of a file. Default `foldmethod` is `manual`.
- **Create fold**: `zf{motion}` (e.g. `zf5j`, `zfa}`) · or select in Visual, then `zf`
- **Toggle**: `za` (open/close under cursor) · `zA` (recursively)
- **Open / close one**: `zo` / `zc` · recursive: `zO` / `zC`
- **All folds**: `zR` (open all) · `zM` (close all)
- **One level at a time**: `zr` (open a level) · `zm` (close a level)
- **Move between folds**: `zj` (next) · `zk` (previous)
- **Delete fold**: `zd` (one) · `zE` (all)
- **Fold methods**: `:set foldmethod=manual` (the default) · `=indent` (by indentation) · `=syntax` · `=marker`

## File explorer (netrw, built-in)
- **Open**: `:Ex` (`:Explore`, this window) · `:Sex` (horizontal split) · `:Vex` (vertical split) · `:Lex` (toggle a left sidebar)
- **Navigate**: `Enter` open file/dir · `-` up a directory
- **Create**: `%` new file · `d` new directory
- **Manage**: `D` delete · `R` rename
- **Copy/move (mark-based)**: `mf` mark a file · `mt` set target dir · `mc` copy marked · `mm` move marked
- **View / sort**: `i` cycle view (thin/long/wide/tree) · `s` cycle sort

## Search across files (vimgrep + quickfix)
- **Search**: `:vimgrep /pattern/ **/*.py` (recursive) · `:vimgrep /pattern/ %` (current file)
- **Quickfix list**: `:copen` (open) · `:cclose` (close)
- **Through results**: `:cnext` (`:cn`) / `:cprev` (`:cp`) · `:cfirst` / `:clast` · `:cc {n}` (jump to #n)

## Increment / decrement numbers
- **Number under/after cursor**: `⌃a` (increment) · `⌃x` (decrement)
- **By N**: `{N}⌃a` / `{N}⌃x` (e.g. `10⌃a`)
- **Make a sequence**: select lines in Visual, then `g⌃a` → 1, 2, 3 …
- Recognised formats set by `:set nrformats` (decimal, hex, …)

## Join, sort, info
- **Join**: `J` (join line below, with a space) · `gJ` (no space) · `{N}J` (join N lines)
- **Sort**: `:sort` (file or range) · `:sort!` (reverse) · `:sort u` (unique) · `:sort n` (numeric) · or select in Visual then `:sort`
- **File info**: `⌃g` (name, line count, position) · `g⌃g` (word/char count)

## Diffing (vimdiff)
- **Start**: `vimdiff file1 file2` (shell) · or in Vim `:diffsplit {file}` / `:vert diffsplit {file}`
- **Between changes**: `]c` (next) · `[c` (previous)
- **Transfer a change**: `do` (diff obtain — pull from the other side) · `dp` (diff put — push to the other side)
- **Refresh / move**: `:diffupdate` · `⌃w w` (switch windows)

## Config settings (`.vimrc`)
Put these in `~/.vimrc` to persist, or run with `:set …` for the session.
- **Line numbers**: `:set number` (`nu`) · `:set relativenumber` (`rnu`) · both together = hybrid
- **Tabs & indent**: `:set tabstop=4` (tab display width) · `:set shiftwidth=4` (indent for `>>`/`<<` and autoindent) · `:set softtabstop=4` · `:set expandtab` (`et`, tabs → spaces; `noet` keeps real tabs)
- **Auto-indent**: `:set autoindent` · `:set smartindent`
- **Fix existing tabs**: `:retab`
- **Inspect**: `:set` (show changed options) · `:verbose set sw?` (query one, and where it was set)

## Plugins (vim-plug)
- In `~/.vimrc`: `call plug#begin()` … `Plug 'owner/repo'` … `call plug#end()`
- **Install**: `:PlugInstall` · **Update**: `:PlugUpdate` · **Remove**: `:PlugClean` · **Status**: `:PlugStatus`

## More worth knowing (high-value extras)
- **Global command** (act on matching lines): `:g/pattern/d` (delete matching) · `:g/pattern/normal A;` (append `;` to each) · `:v/pattern/d` (delete *non*-matching)
- **Filter through a shell command**: `:%!sort` · `:%!python3 -m json.tool` (pretty-print JSON) · `!{motion}{cmd}`
- **Reformat / wrap text**: `gq{motion}` (e.g. `gqap` wrap a paragraph), `gqq` (current line) — needs `:set textwidth=N`
- **Reselect last Visual**: `gv`
- **Change case**: `~` (toggle char) · `gu{motion}` (lower) · `gU{motion}` (upper) · `g~{motion}` (toggle) — e.g. `gUiw` uppercase a word
- **Repeat last `:s`**: `&` (same line) · `g&` (whole file, same flags)
- **Command-line window** (edit past commands as text): `q:` (commands) · `q/` (searches) — edit a line, `Enter` runs it
- **Run keystrokes as a command** (great with a range): `:normal {keys}` · e.g. `:%normal A;`
- **Insert-mode editing**: `⌃w` (delete word back) · `⌃u` (delete to line start) · `⌃r{reg}` (paste a register, e.g. `⌃r0`) · `⌃o{cmd}` (one Normal-mode command, then back to Insert)
- **Undo over time**: `:earlier 5m` / `:later 5m` · `g-` / `g+` (step through the undo tree)
- **Jump to recent spots**: `` `. `` (last edit) · `` `^ `` (last insert) · `gi` (resume insert where you left off)

## Quick macOS note
In terminal Vim on macOS, **Control** shortcuts are written `⌃x` (hold `Control` and press `x`).

