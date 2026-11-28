# Claude Code — commands & techniques (cheat sheet)

A practical reference for Claude Code (the CLI). The **source of truth on your version** is
`/help` (commands) and `/keybindings` (keys) — run those if anything here differs. `meta` below
means **⌘ on macOS**, **Alt on Windows/Linux**.

## Starting & resuming

| Command | What it does |
|---|---|
| `claude` | Start a new session in the current directory |
| `claude -c` / `--continue` | Resume the **most recent** conversation here |
| `claude -r` / `--resume` | Pick a past session to resume (shows a list) |
| `claude -p "…"` / `--print` | **Headless**: run one prompt, print the result, exit (scripting/CI) |
| `claude -p "…" --output-format json` | Headless with machine-readable output |
| `claude --model <name>` | Start on a specific model |
| `claude --add-dir <path>` | Give the session access to an extra directory |
| `claude --permission-mode <mode>` | Start in a permission mode (e.g. `plan`, `acceptEdits`) |
| Exit | `/exit`, or `Ctrl+C` twice, or `Ctrl+D` |

**Restart to apply an update:** fully `/exit`, then `claude -c` (relaunch picks up the new version).
`claude update` forces the update; `hash -r` if the shell still runs the old binary.

## Slash commands (common — `/help` for your version's full list)

| Command | Purpose |
|---|---|
| `/help` | List commands |
| `/clear` | Clear the conversation (fresh context) |
| `/compact` | Summarise & compress the conversation to free context |
| `/config` | Settings (theme, editor mode, model, etc.) |
| `/model` | Switch model |
| `/vim` | Toggle Vim keybindings in the prompt editor |
| `/keybindings` | View/customise key bindings (`~/.claude/keybindings.json`) |
| `/agents` | Manage & launch subagents |
| `/memory` | Edit memory / `CLAUDE.md` files |
| `/init` | Generate a `CLAUDE.md` for the current repo |
| `/mcp` | Manage MCP servers / connections |
| `/hooks` | Configure hooks (automated actions on tool events) |
| `/permissions` | View/edit tool permission rules |
| `/cost` | Token usage & cost for the session |
| `/status` | Session info (version, model, account) |
| `/doctor` | Diagnose the install/config |
| `/terminal-setup` | Fix terminal key handling (e.g. Shift+Enter) |
| `/login` · `/logout` | Account auth |

## Prompt prefixes (type at the start of your message)

| Prefix | Effect |
|---|---|
| `/` | Run a slash command |
| `@` | Reference a file/dir (include it, or autocomplete a path) |
| `!` | Run a **shell command** directly in the session (output goes into the chat) |
| `#` | Add the line to **memory** (`CLAUDE.md`) |

## Keyboard shortcuts (defaults — see `/keybindings`)

| Key | Action |
|---|---|
| `Enter` | Send message |
| `Ctrl+J` (or `\` then `Enter`) | Newline without sending |
| `Esc` | Cancel the current turn (stop Claude mid-response) |
| `Esc` `Esc` (double) | Rewind — edit a previous message / jump back |
| `Shift+Tab` | Cycle mode: normal → auto-accept edits → **plan mode** |
| `Ctrl+V` | **Paste an image** from the clipboard (not Cmd+V) |
| `Ctrl+R` | Search command history |
| `Up` / `Down` | Previous / next input from history |
| `Ctrl+L` | Clear the input box |
| `Ctrl+S` | **Stash** the prompt — saves the draft and clears the input; press `Ctrl+S` again on an **empty** prompt to **restore** it (text, cursor, mode). Same key both ways; no slash command |
| `Ctrl+T` | Toggle the to-do / task panel |
| `Ctrl+O` | Toggle the transcript view |
| `Ctrl+B` | Send a running task to the **background** |
| `Ctrl+_` / `Ctrl+-` | Undo in the input |
| `meta+P` | Model picker · `meta+T` thinking toggle |
| `Ctrl+G` / `Ctrl+X Ctrl+E` | Open the message in your `$EDITOR` |

## Core techniques

- **CLAUDE.md** — project memory. Put repo conventions, build/test commands and "always/never"
  rules in `CLAUDE.md` (repo root) or `~/.claude/CLAUDE.md` (global). Loaded every session.
  Add a line fast with `#`.
- **`@` file references** — pull exact files into context instead of describing them: `review @src/app.py`.
- **`!` shell** — run a command inline (e.g. `!git status`) and keep its output in context.
- **Plan mode** (`Shift+Tab` to it) — Claude investigates and proposes a plan **without editing**,
  you approve, then it executes. Good for non-trivial changes.
- **Thinking** — ask Claude to "think" / "think hard" / "ultrathink" to spend more reasoning on
  hard problems (more thinking = slower but deeper).
- **Subagents** (`/agents`, or Claude's Task/Agent tool) — fan out independent work (searches,
  reviews) into separate contexts; results come back summarised.
- **Images** — drag a file into the window, or copy an image and press `Ctrl+V`.
- **MCP servers** — connect external tools/data via `.mcp.json` (project) or global config; manage
  with `/mcp`. Tools appear as `mcp__<server>__<tool>`.
- **Hooks** — shell commands that fire on events (e.g. run a formatter after every edit); set in
  `settings.json` via `/hooks`. The harness runs them, so use hooks for "always do X" automation.
- **Custom slash commands** — drop a prompt in `.claude/commands/<name>.md` (project) or
  `~/.claude/commands/` (global); invoke with `/<name>`. `$ARGUMENTS` passes text through.
- **Permissions** — approve per-action, or pre-allow with `/permissions` (rules live in
  `settings.json`). Auto-accept edits with `Shift+Tab`; `acceptEdits`/`plan` modes via `--permission-mode`.
- **Resume & context** — long sessions auto-compact; `/compact` forces it, `/clear` starts clean,
  `claude -c` / `-r` return to past work.

## Headless / scripting

```sh
# one-shot, pipe-friendly
claude -p "summarise CHANGES since last tag" 

# JSON output for tooling
claude -p "list TODOs in src/" --output-format json

# feed it input
cat error.log | claude -p "what's the root cause?"
```

## Output styles (`/output-style`)

Output styles change Claude's manner by altering its system prompt (unlike `CLAUDE.md`, which only adds context). Built-in styles (v2.1.332):

| Style | What it does | Good for |
|---|---|---|
| **Default** | Standard software-engineering assistant | Everyday work |
| **Concise** | Terse; leads with results, skips preamble and narration | Less chatter while you watch |
| **Proactive** | Executes immediately, minimises interruptions, prefers action over planning | **Unattended / overnight runs** |
| **Explanatory** | Adds "Insights" on implementation choices and codebase patterns | Learning an unfamiliar codebase |
| **Learning** | Pauses and asks you to write small pieces (`TODO(human)`) | Practice — **avoid overnight** (it stalls waiting for you) |

- Pick with `/output-style` (or `/config`); saved as `outputStyle` in settings.
- **Custom styles:** a Markdown file with frontmatter in `~/.claude/output-styles/` (all projects) or `.claude/output-styles/` (one project). By default it *replaces* the coding instructions; add `keep-coding-instructions: true` to layer on top.
- **Overnight runs:** Proactive + a clear "done when…" goal + scoped `/permissions` + work on a branch + keep the session alive (tmux/Herdr, `caffeinate -i`). Optionally plan first in plan mode, then switch to Proactive.

## Model selection

- `/model` → pick a model. **Selecting one saves it as your default** (writes `"model": "…"` into `~/.claude/settings.json`), pinning you to it even as newer models ship.
- To follow Claude Code's default again, delete the `"model"` line from `~/.claude/settings.json` (or choose the default option in `/model`).
- One session only, without changing the default: `claude --model <name>`.

## Prompt cache TTL (5 min vs 1 hour)

- **API-key / cloud-provider users:** cache defaults to **5 minutes**. Subscriptions (within included usage) get **1 hour** on the main conversation automatically; subagents stay at 5 min.
- **Switch to 1 hour** (Claude Code v2.1.242+), in `~/.claude/settings.json`:
  - `"promptCacheTtl": "1h"` — main conversation
  - `"subagentPromptCacheTtl": "1h"` — subagents, compaction, other background requests
  - or `"env": { "ENABLE_PROMPT_CACHING_1H": "1" }` — both at once
- **Env-var equivalents:** `CLAUDE_CODE_PROMPT_CACHE_TTL=1h`, `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL=1h`. `FORCE_PROMPT_CACHING_5M=1` overrides everything.
- **Linux containers:** set it as an environment variable in the container definition so it survives rebuilds — Dockerfile `ENV ENABLE_PROMPT_CACHING_1H=1`, `docker run -e …`, compose `environment:`, or devcontainer `"containerEnv"`.
- **Behind a company gateway** (`ANTHROPIC_BASE_URL`): the gateway must forward the `anthropic-beta` header, or it silently stays at 5 min.
- **Verify:** `claude -p "hello" --output-format json` → `usage.cache_creation.ephemeral_1h_input_tokens` (vs `ephemeral_5m_input_tokens`); `/usage` shows the cache hit ratio.
- **Cost:** 1-hour writes cost 2× base input (5-minute: 1.25×); reads ~0.1×. Worth it when you leave a session idle 5–60 minutes and come back; for continuous work the 5-minute cache keeps refreshing for free.

---

_Keys and commands vary by Claude Code version and by your `~/.claude/keybindings.json`. Verify with
`/help` and `/keybindings` on each machine._
