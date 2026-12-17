# Hermes Agent — The Complete Guide

**For:** Alfred (lonezebra) · **Written:** 17 December 2026 · **Your installed version:** v1.0.5 (macOS, Hermes Desktop + CLI)

This document explains Hermes Agent from zero: what it is, how it thinks, every major part of it (agents, routines, memory, skills, tools, surfaces, security), how your own installation is currently configured, and a step-by-step plan to finish setting it up. It is written to be read top to bottom once, then used as a reference.

> **How to read this:** every section starts with a short plain-English explanation and then drills down. Section 5 is about *your* machine. Section 20 is the hands-on setup checklist. Section 19 is a printable cheat sheet. Section 22 is a glossary if a term is unfamiliar.

**Official sources of truth** (worth bookmarking):
- Docs: <https://hermesagent.com/docs>
- Full docs index for LLMs: <https://hermesagent.com/docs/llms.txt>
- GitHub: <https://github.com/NousResearch/hermes-agent>
- Portal (subscription, cloud machines, API keys): <https://portal.nousresearch.com>

---

## Table of contents

1. [TL;DR — the 60-second version](#1-tldr--the-60-second-version)
2. [What Hermes Agent is](#2-what-hermes-agent-is)
3. [The mental model — how it actually works](#3-the-mental-model--how-it-actually-works)
4. [Installation and the surfaces](#4-installation-and-the-surfaces)
5. [Your setup today — an audit](#5-your-setup-today--an-audit)
6. [Models, providers and credentials](#6-models-providers-and-credentials)
7. [Configuration](#7-configuration)
8. [Agents — the full story](#8-agents--the-full-story)
9. [Routines (cron)](#9-routines-cron)
10. [Memory](#10-memory)
11. [Skills](#11-skills)
12. [Tools and toolsets](#12-tools-and-toolsets)
13. [Context files, personality and instructions](#13-context-files-personality-and-instructions)
14. [Surfaces in depth](#14-surfaces-in-depth)
15. [Sessions and state](#15-sessions-and-state)
16. [Automation beyond routines](#16-automation-beyond-routines)
17. [Security and permissions](#17-security-and-permissions)
18. [Extending Hermes](#18-extending-hermes)
19. [Cheat sheet](#19-cheat-sheet)
20. [Your setup plan — step by step](#20-your-setup-plan--step-by-step)
21. [Troubleshooting and FAQ](#21-troubleshooting-and-faq)
22. [Glossary](#22-glossary)
23. [Where to learn more](#23-where-to-learn-more)

---

## 1. TL;DR — the 60-second version

- **Hermes Agent is an AI agent that lives on a computer and does things for you.** You talk to it in plain English; it plans, runs commands, reads and writes files, searches the web, drives a browser, sends messages, remembers what it learned, and asks your permission before doing anything risky.
- It is made by **Nous Research**, is open source, and works with almost any AI model behind it — a Nous Portal subscription, Anthropic, OpenAI, Google, DeepSeek, xAI, OpenRouter, or a model running locally on your own machine.
- It is **not** just a chat window. The same agent runs in a **terminal CLI**, a **native desktop app**, a **browser webapp**, **20+ messaging platforms** (Telegram, Discord, Slack, WhatsApp, iMessage, Teams, email, …), inside **IDEs** (VS Code, Zed, JetBrains), and as an **OpenAI-compatible API**.
- The three ideas that make it different from a chatbot:
  1. **Memory** — it keeps a small, curated set of facts about you and your environment in files that load into every new conversation.
  2. **Skills** — reusable "how-to" documents it writes and refines as it works, loaded on demand.
  3. **Tools** — real actions on your machine and the web, not just text.
- **An agent is just a Hermes home directory** (`~/.hermes/`). **Named agents** are extra homes under `~/.hermes/profiles/<name>/`. **Subagents** are short-lived helpers a conversation spawns. **Routines** are scheduled prompts (cron jobs) that run by themselves.
- Everything you configure lives in two files: `~/.hermes/config.yaml` (settings) and `~/.hermes/.env` (secrets). Never put an API key in `config.yaml`, never put a setting in `.env`.

---

## 2. What Hermes Agent is

**Hermes Agent** is an open-source AI agent framework by Nous Research. It belongs to the same family of tools as Claude Code (Anthropic), Codex (OpenAI) and OpenClaw: **autonomous agents** that use *tool calling* to act on a computer rather than only answering questions.

Core properties:

| Property | What it means in practice |
|---|---|
| **Model-agnostic** | You pick the brain: Nous Portal (300+ frontier models), Anthropic, OpenAI / Codex, Google Gemini / Vertex, DeepSeek, xAI, OpenRouter, Mistral, Groq, local models (LM Studio, Ollama, vLLM), or any custom OpenAI-compatible endpoint. Switch mid-workflow. |
| **Cross-platform** | Linux, macOS, Windows (native), WSL2, Docker, Nix, Android (Termux). |
| **Many surfaces, one agent** | CLI, Ink TUI, native Electron Desktop app, browser Webapp, messaging gateway, IDE integration (ACP), OpenAI-compatible API server. Same config, memory, skills and sessions underneath. |
| **Self-improving** | After finishing a task it can save the procedure as a **skill**; it maintains those skills over time (a background **curator** archives stale ones); it writes notes to **memory** that carry into future sessions. |
| **Persistent memory** | Two small curated files (`MEMORY.md`, `USER.md`) plus full-text search over every past conversation (`session_search`). Optional external memory providers (Honcho, Mem0, etc.). |
| **Long-running / headless** | It does not need your laptop open: run it on a $5 VPS, a home server, or a Hermes Cloud instance and talk to it from Telegram. |
| **Extensible** | 60+ tools, MCP servers, plugins, hooks, webhooks, custom themes/skins, desktop UI plugins, TUI widgets, even animated "pet" mascots. |
| **Profiles** | Multiple fully isolated Hermes instances ("agents") on one machine, each with its own model, memory, skills, credentials and sessions. |

What it is **not**: an IDE-tethered autocomplete, a thin wrapper around a single chat API, or a closed service. It is an agent runtime with a learning loop that you own and can inspect — every memory entry, skill, session and config line is a plain file or SQLite row on your disk.

### 2.1 The learning loop (why it gets better)

```
you give a task  →  agent works (tools)  →  task ends / session ends
                                              │
              ┌───────────────────────────────┼─────────────────────────────┐
              ▼                               ▼                             ▼
      memory entry saved            skill created / patched            session stored
   (MEMORY.md / USER.md)            (~/.hermes/skills/<name>/)        (state.db, searchable)
              │                               │                             │
              └─────────────── loaded into the NEXT session's prompt ───────┘
```

- **Memory** holds *facts* (who you are, your conventions, your machine). It is small and bounded on purpose.
- **Skills** hold *procedures* (how to do a recurring kind of task). They load only when relevant, so they cost almost nothing until needed.
- **Session search** holds *everything else* — the agent can search old conversations when it needs a detail that wasn't worth memorising.
- The **curator** keeps the skill library tidy: tracks usage, marks idle skills stale, archives them (never deletes), and optionally (off by default) runs an LLM pass to merge overlapping skills.

---

## 3. The mental model — how it actually works

If you understand this section, every other feature will make sense.

### 3.1 The agent loop

A conversation is a loop:

1. Hermes assembles the **system prompt** (who it is, your memory, the skill index, project rules, tool definitions, environment info).
2. Your message goes to the **model** (e.g. your `main` model via the Bremsir LiteLLM endpoint, or Anthropic, or Nous Portal).
3. The model replies either with **text** (done) or with **tool calls** ("run `ls`", "read this file", "search the web for X").
4. Hermes executes the tools and feeds the **tool results** back to the model.
5. Repeat until the model produces a final answer — or hits `agent.max_turns` (yours: 150) or you interrupt it.

During that loop **you stay in control**: dangerous commands get an approval prompt (section 17), long jobs can be interrupted, and progress is streamed as it happens.

### 3.2 What the model sees on every turn

The system prompt is assembled at the **start of a session** and then kept stable (this is what lets providers cache the prompt and run cheaper/faster). Its layers:

| Layer | Source | Contents |
|---|---|---|
| Identity / voice | `~/.hermes/SOUL.md` + built-in instructions | Who Hermes is, how direct it should be, standing rules |
| Your profile | `~/.hermes/memories/USER.md` | Who you are, preferences, style |
| Agent notes | `~/.hermes/memories/MEMORY.md` | Environment facts, conventions, lessons |
| Skills index | `~/.hermes/skills/` (names + ≤60-char descriptions) | What procedures exist; full text is loaded only when used |
| Project context | `AGENTS.md`, `CLAUDE.md`, `.hermes.md`, `.cursorrules` in the working directory | Folder-specific rules (like "save projects to …/Hermes") |
| Tool schemas | Enabled toolsets | What the model is allowed to call |
| Environment | OS, cwd, date, model, session id (optional), runtime footer | Where it is and what time it is |

**Consequences of the frozen prompt:**
- Memory you save *during* a session is written to disk immediately but only shows up in the system prompt **next session** (run `/new` to see it).
- Enabling/disabling tools or skills takes effect on `/new` (or the next session), not mid-conversation.
- When the conversation gets long, **context compression** kicks in (yours: at 50 % of the context window, compressing down to ~20 %, protecting the first 3 and last 20 messages).

### 3.3 Tools — how it acts

Tools are functions the model can call. Hermes ships 60+: shell (`terminal`), file reading/editing (`read_file`, `write_file`, `patch`, `search_files`), web (`web_search`, `web_extract`), browser automation (`browser_exec`), vision/image generation, memory (`memory`, `session_search`, `skill_manage`), orchestration (`todo_list`, `clarify`, `execute_code`, `delegate_task`), automation (`cronjob_manage`), MCP connectors, and more. They are grouped into **toolsets** you can toggle (section 12).

Tools run in a **terminal backend**: on your Mac by default, or inside Docker, over SSH, or in a cloud sandbox (Modal, Daytona, Vercel Sandbox, …) — see section 12.3.

### 3.4 Sessions

A **session** is one conversation thread, stored in SQLite (`~/.hermes/state.db`) with full-text search.

- **CLI**: every `hermes` launch is a new session. `hermes -c` continues the most recent; `hermes --resume <id|title>` reopens a specific one.
- **Messaging platforms**: each chat is one continuous session that survives restarts — so the agent's "new day" only happens when you send `/new`. (That matters for memory; see section 10.4.)
- **Slash commands** in-session: `/new` (fresh), `/compact` (compress now), `/branch` (fork), `/undo`, `/retry`, `/title`, `/status`, `/goal`, `/bg`, `/btw`, `/queue`, `/steer`, `/help`.
- The agent can search all past sessions itself via the `session_search` tool.

### 3.5 The gateway

The **gateway** is a long-running background process that owns:
- all messaging-platform adapters (Telegram, Discord, iMessage, API server, …),
- the session store and routing,
- the **cron scheduler** (routines fire even when no window is open),
- and — on your Mac — *every local agent's sessions*. The Desktop app and HTTP clients attach to it rather than each running their own backend.

On your Mac it is installed as a **launchd service** (`~/Library/LaunchAgents/ai.hermes.gateway.plist`), auto-starts at login, and auto-restarts on crash. `hermes gateway status` shows it. Closing the Desktop window does **not** stop it; `hermes gateway stop` does.

If the gateway is not running: no messaging bots, no routines, no background sessions. CLI chats still work.

### 3.6 Everything lives in the Hermes home

One directory holds an agent's whole life. Yours (default agent) is `~/.hermes/`:

| Path | What it is |
|---|---|
| `~/.hermes/config.yaml` | All settings (model, tools, approvals, display, plugins, memory limits…) |
| `~/.hermes/.env` | Secrets only: API keys, tokens |
| `~/.hermes/auth.json` | OAuth tokens and credential pools |
| `~/.hermes/SOUL.md` | The agent's personality / standing instructions |
| `~/.hermes/memories/MEMORY.md`, `USER.md` | Curated memory files |
| `~/.hermes/skills/` | Skills (bundled, hub-installed, agent-created) |
| `~/.hermes/profiles/<name>/` | Named agents — each is a complete copy of this layout |
| `~/.hermes/state.db` | Sessions database (SQLite + FTS5) |
| `~/.hermes/sessions/` | Routing index, transcripts (`*.jsonl`), request dumps |
| `~/.hermes/cron/` | `jobs.json`, execution ledger, per-job output |
| `~/.hermes/plugins/` | Installed plugins |
| `~/.hermes/logs/` | Gateway and error logs (`hermes logs`) |
| `~/.hermes/checkpoints/` | Filesystem snapshots for `/rollback` |
| `~/.hermes/cache/`, `audio_cache/` | Scratch and cached media |
| `~/.hermes/skins/`, `desktop-plugins/`, `tui-widgets/`, `pets/` | Themes and extensions |
| `~/.hermes/hermes-agent/` | The Hermes source/venv (if installed to disk) |

> **Rule:** never hand-edit `config.yaml` if you can use `hermes config set KEY VALUE`. One bad indent can break a live gateway. Never put non-secret settings in `.env` and never put secrets in `config.yaml`.

### 3.7 Agent vocabulary at a glance

| Term | What it is | Lifetime | Isolated context? | Own memory/skills? | How to start it |
|---|---|---|---|---|---|
| **Default agent** | Your main Hermes home (`~/.hermes`) | Permanent | — | Yes | `hermes`, Desktop, any bot |
| **Named agent / profile** | Another Hermes home (`~/.hermes/profiles/<name>`) | Permanent | Yes | Yes | Desktop → Agents → New agent; `hermes profile create`; `hermes -p <name> chat` |
| **Subagent (delegate)** | Child run spawned by a session | Minutes; dies with the parent | Yes (separate conversation + terminal) | No | `delegate_task` tool (or the model decides) |
| **Background terminal process** | Shell job launched with `background=true` | Until it exits / host restarts | No (same session) | No | from the agent's terminal tool |
| **Spawned Hermes process** | A second `hermes` CLI process (tmux) | Hours | Yes | Uses its own profile | `hermes chat -q ...`, tmux |
| **Routine** | Scheduled prompt / script (cron job) | Permanent job | Fresh session each run | Uses the owning agent's memory/skills | `hermes cron create`, `/cron`, natural language |
| **Kanban worker** | Profile spawned to do one board task | Task lifetime | Yes | Yes | `hermes kanban` dispatcher |

---

## 4. Installation and the surfaces

### 4.1 Ways to install

| Method | Command / route | Notes |
|---|---|---|
| **Hermes Desktop installer** (recommended for Mac/Windows) | Download from <https://hermesagent.com> | Installs the Electron app *and* the CLI + runtime; handles updates |
| **Shell installer** (Linux / macOS / WSL2) | `curl -fsSL https://hermesagent.com/install.sh \\\\| bash` | CLI-only; bootstraps package manager, Python, deps |
| **Windows native** | `iex (irm https://hermesagent.com/install.ps1)` | See the Windows native guide |
| **Docker** | official setup guide | Runs Hermes in a container; can also use Docker as terminal sandbox |
| **Nix / NixOS** | `nix run` or the NixOS module | Declarative; container mode available |
| **Android (Termux)** | Termux APT guide | Separate signed repo |
| **Hermes Cloud** | Portal → create a machine | Managed hosted instance; Desktop connects to it remotely |

After installing: `hermes setup` (wizard) or the fast path `hermes setup --portal` — one OAuth login gives a model **plus** all four Tool Gateway tools (web search, image generation, TTS, cloud browser).

### 4.2 First-run commands

```bash
hermes setup              # interactive wizard: model, terminal, tools, gateway…
hermes setup --portal     # one OAuth covers model + web search + image gen + TTS + browser
hermes model              # pick/switching model & provider
hermes doctor             # health check (dependencies, connectivity, tools, credentials)
hermes doctor --fix       # auto-fix what can be fixed
hermes status --full      # summary of every component
hermes                    # start chat (TUI or CLI, per display.interface)
hermes chat -q "…"        # one-shot question
```

### 4.3 The surfaces (every way to talk to Hermes)

| Surface | Command | What it is | Best for |
|---|---|---|---|
| **CLI (classic REPL)** | `hermes` or `hermes --cli` | Terminal chat with streaming tool output, slash commands | Keyboard work, scripting, servers |
| **Ink TUI** | `hermes --tui` (or `display.interface: tui`) | Modern terminal UI: mouse support, docked widgets, overlays | Long CLI sessions; yours is set to TUI |
| **Desktop app** | `hermes desktop` / `hermes gui`; or the installed app | Native Electron app: streaming chat, session list, ⌘K command palette, drag-and-drop files, side-by-side **preview pane**, file tree, Git diff review, voice, settings, **Agents**, **Routines**, **Library**, **Hermes Market**, host terminal, multi-machine connections | Everyday use, visual work, managing agents/routines |
| **Webapp** | `hermes webapp` | The same Desktop workspace served by the gateway in a browser | Remote access from another computer/tablet |
| **Web dashboard** | `hermes dashboard` | Legacy admin panel + embedded chat (docs mark it deprecated; Desktop/Webapp replace it) | Legacy admin tasks |
| **Messaging gateway** | `hermes gateway …` | Bots on Telegram, Discord, Slack, WhatsApp, Signal, iMessage, Email, Teams, Matrix, SMS, LINE, IRC, Home Assistant, and more | Chatting with the agent from your phone |
| **API server** | `platforms.api_server` / `hermes proxy` | OpenAI-compatible HTTP endpoint backed by Hermes or your OAuth provider | Other apps/scripts using Hermes as an LLM; Open WebUI |
| **IDE (ACP)** | `hermes acp` | Agent inside ACP-compatible editors (VS Code, Zed, JetBrains) | Editor-native workflows |
| **Mobile** | Hermes Mobile app + gateway | Connect the phone app (device tools, push, location, calendar…) | On-the-go |

### 4.4 Updating and backups

- **Desktop / packaged installs**: updates arrive through the app / baked release channel; you don't need to run anything.
- **Source installs**: `hermes update` (makes a pre-update backup if configured; stashes local changes).
- **Breaks after an update?** `hermes doctor`, then `hermes --safe-mode` (disables all customizations: rules, memory, skills, plugins) to isolate.
- **Backups**: `hermes backup snapshot` (config + state), Settings → Backup & Transfer in Desktop, and `hermes profile export <name>` for a single agent.

---

## 5. Your setup today — an audit

This is the state of your **Mac's local Hermes install** as checked on 17 Dec 2026.

### 5.1 What you have

| Component | Your setting | What it means |
|---|---|---|
| **Version** | Hermes Agent **v1.0.5** (stable) | CLI at `/Users/lonezebra/.local/bin/hermes`; Desktop app at `/Applications/Hermes Agent.app`; Python 3.14.9 |
| **Surfaces** | Desktop app running, CLI, TUI (`display.interface: tui`). Webapp, dashboard, ACP, API server also available | Desktop is your main surface |
| **Model** | provider `hp-buddy` (Bremsir LiteLLM at `https://litellm.tailda18bf.ts.net`), model `main`, `api_mode: chat_completions`, key from env var `HERMES_PROVIDER_BUDDY_E2284DC3_API_KEY`. `reasoning_effort: high`, `max_turns: 150` | Your primary brain is a custom LiteLLM gateway over your tailnet. The provider also lists `main-uncensored`, `helper`, `vision`, `embed` models |
| **Other providers available** | Nous Portal (OAuth), Anthropic, LM Studio (local) | Good fallback candidates |
| **Gateway** | **Running**, supervised by launchd (`ai.hermes.gateway.plist`), auto-start at login | Bots and routines run without the window open |
| **Gateway platforms** | `api_server` on `127.0.0.1:8642`; **iMessage via Photon** | API server is on; iMessage bridge is configured |
| **Terminal backend** | `local`, working directory `/Users/lonezebra/Local Documents/Hermes`, timeout 180 s | Agent runs shell commands on your Mac, rooted in your Hermes projects folder |
| **Approvals** | `mode: smart`; deny patterns for `git push --force*`, `git push -f*`, `git reset --hard*`, `rsync *--delete*`, `*curl*\\\|*sh*`, `scp *`; `cron_mode: deny`; `unattended_mode: deny`; `destructive_slash_confirm: true` | Safe-but-smooth: routine commands run, risky ones ask, forbidden ones are refused; scheduled/unattended runs refuse anything needing approval |
| **Hook** | `pre_tool_call` → `/Users/lonezebra/.hermes/hooks/scope_guard.py`, fail-closed, 10 s timeout | A custom guard that can block tool calls outside your allowed scope; if it errors, the call is blocked |
| **Checkpoints** | Enabled | Filesystem snapshots available for `/rollback` |
| **Memory** | Enabled: `MEMORY.md` (0 / 2,200 chars), `USER.md` (567 / 1,375 chars — you have a user profile). Nudge every 10 turns; no write-approval gate | Built-in memory active; no external provider |
| **Skills** | **15 enabled** — 12 builtin, 3 local, 0 hub-installed. Extra skill directory: `/Users/lonezebra/.hermeslink/hermes-skills` | See the list below |
| **Named agents** | **None yet** — only `default` profile | `~/.hermes/profiles/` does not exist yet |
| **Routines** | **0 jobs** | `hermes cron list` → empty |
| **Plugins enabled** | 12: `blender`, `disk-cleanup`, `google`, `google_chat-platform`, `hermes-browser-extension`, `hermes-mobile-app-connector`, `hermes-security`, `memory-wiki`, `photon`, `qqbot`, `rea`, `weixin` | Adds tools/channels beyond core |
| **Voice / STT** | STT enabled, local Whisper model `base`; voice chat mode "chained" | Voice messages auto-transcribe; `/voice on` to talk |
| **Display** | TUI interface, streaming on, reasoning shown, cost shown, timestamps on, runtime footer on | Informative terminal output |
| **Compression** | On, threshold 0.50, target 20 %, protect first 3 / last 20 messages | Long sessions compress automatically |
| **Browser** | inactivity timeout 120 s; default headless Chromium | `browser_exec` automation available |
| **Code execution** | `execute_code`: 300 s timeout, 50 tool calls per script | Programmatic multi-step tool pipelines |
| **SOUL.md** | A custom "be direct, no filler, plain claims, depth is earned" persona | Shapes every session |
| **Project context** | `AGENTS.md` in `~/Local Documents/Hermes` with your standing "save every project here" rule | Any session rooted in that folder reads it |
| **Hooks auto-accept** | Off | Hook changes need your confirmation |

**Your 15 skills**

- Builtin (12): `email-inbox-triage`, `document-to-action-items`, `meeting-action-items`, `microsoft-office`, `pdf`, `product-price-monitor`, `weekly-review-planning`, `competitor-news-monitor`, `grounded-citations`, `github`, `plan` (note: `/plan` is a built-in command, so invoke with `/skill plan`), `blocked-page-recovery`
- Local (3): `hermes-organization-guide` (your file-organization conventions), `project-status-automation-system` (Google Chat + LM Studio + Sheets automation), `hermes-link` (external dir; HermesPilot mobile companion)

> **Note on `plan`:** the skill named `plan` collides with the built-in `/plan` command, so the slash shortcut is `/skill plan`. It is still in the skills index the model sees.

### 5.2 What I changed during this session

| Change | Why | Verified |
|---|---|---|
| `hermes config set network.force_ipv4 true` | `hermes doctor` reported a **dead IPv6 route** (every IPv6-first connection stalled 2 s before falling back). This was the only doctor issue. | `hermes doctor` now reports **0 issues**; config reads back `true` |
| `hermes skills list` (initialised the Skills Hub directory) | Doctor warned the Hub directory wasn't initialised. Running a list command creates it. | Lists 15 enabled skills, 0 hub-installed |

### 5.3 What's optional / missing (all covered in section 20)

- A **fallback provider chain** (`hermes fallback add`) in case the LiteLLM endpoint is down.
- **Named agents** to specialise (researcher, writer, ops, inbox, etc.).
- A **first routine** (morning brief, inbox triage, weekly review…).
- More messaging channels if you want to reach Hermes from Telegram/Discord — iMessage and the API server are already live.
- **Backups** (`hermes backup snapshot`) and possibly a Nous Portal sign-in for portability/unattended OAuth.
- **Voice** and **wake word**, if you want hands-free use.
- Themes/skins, pets, desktop plugins — cosmetic or power-user extras.

---

## 6. Models, providers and credentials

### 6.1 Two kinds of model slots

- **Main model** — the one that runs your conversation loop and most subagents. Set by `model.default` + `model.provider` in `config.yaml`.
- **Auxiliary models** — smaller/cheaper models used for background chores: summarising long sessions, the memory/skill review pass, curator consolidation, title generation, vision helpers, etc. They default sensibly and can be overridden (`auxiliary:` section).

### 6.2 Providers

Hermes ships 35+ provider profiles. The common ones:

| Provider | Auth | Env var / command |
|---|---|---|
| **Nous Portal** | OAuth device code | `hermes auth add nous` (or `NOUS_API_KEY`); `hermes setup --portal` |
| **OpenRouter** | API key | `OPENROUTER_API_KEY` |
| **Anthropic** | API key or Claude OAuth | `ANTHROPIC_API_KEY` / `CLAUDE_CODE_OAUTH_TOKEN` |
| **OpenAI / Codex** | API key or OAuth | `OPENAI_API_KEY` / `hermes auth add openai-codex` |
| **Google Gemini / Vertex** | API key / OAuth / service account | `GOOGLE_API_KEY` or `GEMINI_API_KEY` |
| **xAI (Grok)** | API key or SuperGrok OAuth | `XAI_API_KEY` |
| **DeepSeek** | API key | `DEEPSEEK_API_KEY` |
| **Mistral, Groq, Together, Fireworks, DeepInfra, HuggingFace, …** | API key | `<NAME>_API_KEY` |
| **Local (LM Studio, Ollama, vLLM)** | none / local | `hermes model` → local, or a `custom` provider with `base_url` |
| **Custom OpenAI-compatible** | whatever it needs | `providers:` block in `config.yaml` with `base_url`, `api_mode`, `api_key`/`key_env` — this is how your `hp-buddy` works |

**Nous Portal** is the least-friction option: one subscription and OAuth covers 300+ frontier models **and** the **Tool Gateway** (web search, image generation, TTS, cloud browser) with no separate API keys, and OAuth refresh is automatic — which makes it the best fit for unattended routine runs.

### 6.3 Choosing and switching models

```bash
hermes model                          # interactive picker (provider + model)
hermes setup model                    # setup wizard for the model section
/model                                # in-session: switch for THIS session only
/model claude-sonnet-4.6 --global     # persist as default
/model my-alias                       # use a user-defined alias
hermes config set model.default <m>   # direct config
hermes config set model.provider <p>
```

**Aliases** make switching quick. Built-ins resolve against the active provider: `sonnet`, `opus`, `haiku`, `claude`, `gpt5`, `gpt`, `codex`, `o3`, `o4`, `gemini`, `deepseek`, `grok`, `llama`, `qwen`, `minimax`, `nemotron`, `kimi`, `glm`, etc. You can define your own (`model_aliases:` in config, or `hermes config set model.aliases.fav openrouter/anthropic/claude-sonnet-4.6`).

**Reasoning effort**: `agent.reasoning_effort` (yours: `high`). In-session: `/reasoning high|medium|low|none|show|hide`. Ranges up to `xhigh|max|ultra`. Models that don't support a level clamp or ignore it.

### 6.4 Fallbacks and credential pools

```bash
hermes fallback list
hermes fallback add          # add a backup provider/model used when the primary fails
hermes fallback remove
hermes auth                  # interactive credential manager
hermes auth add anthropic    # add OAuth or API key credential
hermes auth list             # show credentials and pools
hermes auth status
```

- **Fallback chain** — if the primary provider errors out (rate limit, outage), Hermes tries the next one. Strongly recommended for reliability, especially for routines.
- **Credential pools** — add multiple keys/OAuth accounts per provider; Hermes rotates them automatically and skips exhausted ones.

### 6.5 Your provider situation in plain terms

Your primary model is **`main` served by `hp-buddy`** — a LiteLLM gateway at `https://litellm.tailda18bf.ts.net` reachable over Tailscale. That means **Hermes only works while the tailnet + LiteLLM are reachable**. If that machine sleeps or Tailscale drops, every call fails. So:

1. Add a **fallback** to something always-on (Anthropic, or Nous Portal, or local LM Studio when the Mac is on). Example: `hermes fallback add` and pick Anthropic/Nous.
2. Keep **Nous Portal** signed in as a backstop for web/image/TTS/browser tools too.
3. Local **LM Studio** is a good offline fallback for small tasks, not for your main loop (speed/quality).

---

## 7. Configuration

### 7.1 The two files

| File | Contains | Edit with |
|---|---|---|
| `~/.hermes/config.yaml` | **All settings** — model, tools, approvals, display, plugins, memory limits, hooks, platforms | `hermes config set KEY VALUE`, `hermes config edit` |
| `~/.hermes/.env` | **Secrets only** — API keys, tokens, passwords | `hermes config env-path` to locate; edit as text; `/reload` to reload into a live session |

Rules that never bend: **no secrets in `config.yaml`; no settings in `.env`; don't hand-edit `config.yaml`.**

### 7.2 Config commands

```bash
hermes config show                 # print effective config
hermes config get SECTION.KEY      # read one key
hermes config set SECTION.KEY VAL  # write one key (safe, validated)
hermes config unset SECTION.KEY
hermes config edit                 # open in $EDITOR
hermes config check                # list sections missing from an older config
hermes config migrate              # upgrade an old config
hermes config path | env-path      # where the files are
```

### 7.3 The sections that matter most

| Section | Key settings | What they control |
|---|---|---|
| `model` | `default`, `provider`, `base_url`, `api_mode`, `key_env`, `aliases` | Main model and custom providers |
| `providers` | named custom providers (`hp-buddy`, …) | Endpoints for OpenAI-compatible services |
| `agent` | `max_turns` (150 yours), `reasoning_effort`, `personalities`, `verbose` | Loop limits, thinking level, personas |
| `terminal` | `backend` (local/docker/ssh/…), `cwd`, `timeout`, `container_*` | Where and how shell commands run |
| `compression` | `enabled`, `threshold` (0.5), `target_ratio` (0.2), `protect_last_n` (20), `protect_first_n` (3) | When and how the context is compressed |
| `display` | `interface` (tui/cli), `skin`, `show_reasoning`, `show_cost`, `timestamps`, `runtime_footer`, `streaming`, `busy_input_mode` | The look and feel of CLI/TUI |
| `approvals` | `mode` (smart/manual/off), `deny`, `cron_mode`, `unattended_mode`, `timeout` | What needs your permission (section 17) |
| `memory` | `memory_enabled`, `user_profile_enabled`, `memory_char_limit` (2200), `user_char_limit` (1375), `nudge_interval`, `write_approval` | Memory behaviour |
| `skills` | `external_dirs`, `creation_nudge_interval`, `write_approval`, `index_desc_limit` | Skill discovery and creation |
| `delegation` | `model`, `provider`, `max_concurrent_children` (10), `max_iterations` (50), `max_spawn_depth` (1) | Subagent limits |
| `cron` | `model`, `preflight`, `max_parallel_jobs`, `output_retention` | Routine defaults |
| `curator` | `enabled`, `interval_hours`, `stale_after_days`, `archive_after_days`, `consolidate` | Skill-library maintenance |
| `stt` / `tts` / `voice` | `enabled`, `provider`, `model` | Speech-to-text / text-to-speech / voice chat |
| `browser` | `headed`, `engine`, `executable_path`, `user_data_dir`, `cloud_provider`, `cdp_url` | Browser automation |
| `security` | `redact_secrets`, `website_blocklist` | Secret masking, blocked sites |
| `checkpoints` | `enabled`, `max_snapshots` (50) | `/rollback` snapshots |
| `hooks` | `pre_tool_call`, event hooks | Custom scripts at lifecycle points |
| `plugins` | `enabled`, `disabled` | Which plugins load |
| `platforms` | per-platform settings (e.g. `api_server` host/port/key) | Messaging adapters |
| `platform_toolsets` | toolsets per surface (`hermes-cli`, `hermes-telegram`, …) | Which tools each platform gets |
| `session_reset` | `mode`, `idle_minutes`, `at_hour` | Automatic session resets (yours: `none`) |
| `network` | `force_ipv4` | Network quirks (you just set `true`) |

### 7.4 Profiles and `HERMES_HOME`

Every Hermes process resolves its home from **`$HERMES_HOME`** if set, otherwise `~/.hermes`. A **profile** is simply `~/.hermes/profiles/<name>/` with the same layout inside. `hermes -p <name> …` sets `HERMES_HOME` to that folder for that run. Never hard-code `~/.hermes` in scripts — check `$HERMES_HOME`.

---

## 8. Agents — the full story

"Agent" is used for three different things in Hermes. This section separates them clearly, because they solve different problems.

### 8.1 The three meanings

| Meaning | Example | Think of it as |
|---|---|---|
| **The Hermes agent** | the default assistant in your CLI/Desktop/Telegram | The worker |
| **Named agent (profile)** | "Researcher", "Newsletter Editor", "Inbox Triage" in the Agents sidebar | A *permanent colleague* with its own desk, tools, memory and phone number |
| **Subagent (delegate)** | a helper the agent spawns for one research task inside a conversation | A *temporary intern* for one job |

### 8.2 The default agent

Your `default` profile (`~/.hermes`) is what you use when you type `hermes`, open the Desktop chat with no agent selected, or message your bot. It is the agent that already has your model, 15 skills, memory, plugins, approvals and gateway.

### 8.3 Named agents (profiles) — permanent specialists

**What an agent actually is:** an isolated Hermes home. There is no new primitive: `~/.hermes/profiles/<name>/` contains its own `config.yaml`, `.env`, `auth.json`, `memories/`, `skills/`, `state.db`, `cron/`, `plugins/`. Everything in this guide applies to each agent separately.

Because of that isolation, every agent can have:
- its **own model/provider** (e.g. Researcher on Anthropic, Newsletter on Nous Portal, Coder on local LM Studio),
- its **own SOUL.md** (persona, role, standing instructions),
- its **own memory** (what it has learned about its domain),
- its **own skills** (only the procedures it needs),
- its **own credentials** (each agent has its own key store),
- its **own routines** (scheduled jobs that run as it),
- its **own chat history** and its **own permanent "Bot Chat"**.

**Creating an agent**

*In the Desktop app / Webapp* — open **Agents** (left rail or the Agents section of the Chats sidebar) → **New agent** (or **+** beside your machine):
- **Quick fields:** Name, Title, Description → agent created in seconds; it introduces itself as the first message of its new Bot Chat.
- **Advanced** opens the full capabilities surface:
  - **Clone from agent** — start from another agent's config, skills, SOUL and memory; or **Fresh agent**; or **Create empty** (no bundled skills).
  - **Model & provider pin** — give this agent its own brain; leave unset to inherit.
  - **Custom SOUL.md** — persona and standing instructions.
  - **Per-skill, per-toolset, per-MCP-server enablement** — tick exactly what this specialist needs.
  - **Copy API keys from the main agent** (default on) — static API keys are copied; single-use OAuth logins are **not** copied (sign the agent in itself with `hermes -p <name> auth add <provider>`).
  - **Create on** (when multiple machines are connected) — pick which machine hosts the agent.

*From the CLI*
```bash
hermes profile create research                 # fresh agent
hermes profile create writer --clone           # clone the default agent's config/skills/SOUL/memory
hermes profile create coder --clone-all        # clone everything possible
hermes profile create ops --no-skills          # empty skill set
hermes profile list                            # list agents (◆ = active)
hermes -p research chat                        # chat as that agent
hermes profile use research                    # make it the default for this shell
hermes profile show research
hermes profile rename old new
hermes profile delete research
hermes profile export research > research.hermes   # share a whole agent
hermes profile import research.hermes
```
(`--clone-from <agent>` clones a specific agent; `hermes profile alias` gives an agent a short alias.)

**The Bot Chat — one permanent conversation per agent**

- Every agent gets a canonical, pinned **Bot Chat** the moment it's born. Clicking the agent always reopens that same conversation.
- Inside a Bot Chat, `/new` and `/reset` are **rerouted to `/compact`** — fresh working context, same relationship. (Ordinary side sessions on the same agent keep full `/new` freedom.)
- **Archiving** a Bot Chat retires it; the next click starts a fresh conversation that becomes the new canonical chat. The archived one is kept in the DB but hidden.
- Right-click (or ⋯ menu) → **Open recent session** jumps to the agent's most recently active ordinary conversation (a cron run, a delegated job, a side thread).

**Organising the roster (Agents view)**

- **Sections** — folders you create (Clients, Team, …) as a second axis beside the automatic per-machine grouping: right-click → **Move to section** → **New section…**; rename/reorder/delete from the heading; deleting a section never deletes agents (they go back to Unassigned).
- **Hiding** — display-only: `@mentions` still resolve, group memberships stay, routines keep running. Hidden agents sit in a collapsible drawer.
- **Activity marks** — live status on agent cards; the "Active now" filter includes whoever owns the focused turn, wrote in the last 90 s, or has a recent worker heartbeat.
- **Search** filters the roster as you type.

**Group chats, @mentions and agent-to-agent messaging**

- Create a **Group chat** with several agents; in the composer, `@AgentName` routes a message to that agent; agents can also talk to each other directly (agent-to-agent DMs).
- In a group, each member keeps its own memory/skills/model; the group is a shared conversation surface.
- Across machines: cross-machine agent-to-agent DMs via the client relay need a Desktop window or Webapp tab connected; `hermes peer` is the always-on headless alternative.
- In the Webapp, Agents/group chats/`@mentions`/Routines behave like native Desktop.

**How many agents run at once (important)**

- Desktop does **not** run a backend per agent. **One gateway per host** owns every local agent's sessions; opening an agent just attaches to that gateway. There is no "slot limit" and no idle reaper.
- **The gateway's lifetime is independent of Desktop windows.** Quitting Desktop forgets the connection but never stops the gateway — so bots, routines and in-flight turns keep running. Stop it deliberately with `hermes gateway stop`.
- An agent marked `gateway.standalone: true` keeps a gateway of its own (for isolation or a different environment).
- Agents on **remote machines / SSH hosts / Hermes Cloud** are separate hosts with their own gateways.
- Agent **routines** show up in `hermes cron list` as `[bot:<name>] …` and run as that agent (its model, memory, skills).

**CLI parity**

| In the Agents view | From a shell |
|---|---|
| Chat with an agent | `hermes -p <bot> chat` |
| Agent's files, skills, memory | `~/.hermes/profiles/<bot>/` |
| Its routines | `hermes cron list` |
| Create / inspect agents | `hermes profile create`, `hermes profile list` |

**Sharing agents** — an **agent distribution** packages a whole agent (personality, skills, cron jobs, MCP connections, config) as a git repo; anyone can install it with one command and updates keep their own memories/sessions/keys. `hermes profile export/import` covers the simple case.

### 8.4 Subagents — delegation inside a conversation

The `delegate_task` tool spawns **isolated child agents** for you (or the model decides to use it). Each child gets its own conversation, its own terminal session, a subset of the parent's tools, and only returns a final summary.

```
delegate_task(
    goal="Research X and summarise the 5 most important findings",
    context="…everything the child needs, it knows nothing of this conversation…",
    images=["/path/to/screenshot.png"],          # optional: images the child must see
    output_schema={...}                           # optional: JSON Schema for the final answer
)
```

- **Batch mode:** `tasks=[{goal, …}, {goal, …}]` runs children **in parallel**, capped by `delegation.max_concurrent_children` (default 10).
- **Background:** a top-level call in an interactive session returns a handle immediately and the result arrives as a new message later. One-shot runs, cron jobs, Kanban workers and stateless API requests wait for their children inline.
- **Nesting:** a child may itself delegate only if depth stays under `delegation.max_spawn_depth` (default 1 = flat, so children cannot delegate).
- **Not durable:** if the parent process exits, background children are lost. Use a **routine** for work that must outlive the process.
- **Children cannot**: ask you clarifying questions, delegate, write memory, or create cron jobs. (They return findings; the parent applies changes.)
- **Cost/limits:** `delegation.max_iterations` (50). `delegation.model`/`provider` can make children cheaper than the parent.

**When to use it:** reasoning-heavy subtasks, work that would flood the main context (big extractions, long research), and independent parallel workstreams (research 5 topics at once).
**When not to:** mechanical multi-step work with no reasoning (use `execute_code`), a single tool call, or anything needing your input mid-way.

Check what's running with `/agents` (alias `/tasks`). You can also point delegation at named agents or specific models via a *delegation provider plugin* (e.g. "run this task as the Researcher agent").

### 8.5 Spawning separate Hermes processes

For **long autonomous missions** or **interactive parallel agents**, start extra `hermes` processes instead of delegating. They are fully independent (own process, tools, environment).

```bash
# Fire-and-forget one-shot (no PTY needed)
hermes chat -q "Research GRPO papers and write a summary to ~/research/grpo.md"

# Interactive session in tmux (worktree mode = isolated git branch)
tmux new-session -d -s agent1 -x 120 -y 40 'hermes -w'
# then send keys to it once the ❯ prompt appears

# Resume
hermes --continue            # most recent session
hermes --resume <session-id> # specific session
```

Use `-w` / `--worktree` when several agents edit the same repository: each gets its own git worktree, so there are no conflicts.

### 8.6 Kanban — the multi-agent work board

A durable SQLite-backed task board for coordinating several agents/profiles:

```bash
hermes kanban init
hermes kanban create "Research competitors and draft a brief" --assign researcher
hermes kanban list            # (alias: ls)
hermes kanban show <id>
hermes kanban comment <id> "…"
hermes kanban complete <id>
hermes kanban block <id> | unblock <id>
hermes kanban assign <id> <profile>
hermes kanban link <a> <b>
hermes kanban dispatch        # run the dispatcher now
```
- The **dispatcher** normally runs inside the gateway (`kanban.dispatch_in_gateway: true`): it reclaims stale claims, promotes ready tasks, claims atomically, and spawns the assigned profile as a worker. A task is auto-blocked after `failure_limit` (default 2) spawn failures.
- Workers get a focused `kanban_*` toolset (show/complete/block/heartbeat/comment/create/link), gated by being a dispatcher-spawned worker. Normal sessions see no kanban tools unless enabled.
- The **board is the hard boundary** (workers are pinned to `HERMES_KANBAN_BOARD`); a "tenant" is a soft namespace for workspace/memory isolation.

Use it when you want a queue of tasks that outlives conversations and is worked by specialist agents.

### 8.7 Choosing the right mechanism

| You want… | Use |
|---|---|
| A permanent specialist with its own persona, model, memory, chat | **Named agent** (Desktop → Agents → New agent) |
| One-off parallel research / analysis inside a conversation | **Subagent** (`delegate_task`) |
| A task that repeats on a schedule | **Routine** (cron) |
| A task that must survive restarts and be run by a specific agent | **Routine** with `--workdir`/skills, or **Kanban** |
| A long autonomous mission with full control | **Spawned `hermes` process** (`hermes chat -q`, tmux, `-w`) |
| Several agents editing the same repo safely | Spawned processes with **`-w` worktrees** |
| A queue of tasks with assignment and retries | **Kanban** |
| A quick side question without derailing the main thread | `/btw <question>` |
| A long-running job in a separate session | `/bg <prompt>` |

### 8.8 Agent recipes (starting points)

1. **Researcher** — model: strong reasoning (Anthropic/Nous); skills: `grounded-citations`, `arxiv` (if installed), `blocked-page-recovery`; toolsets: web, browser, file, delegation; SOUL: "You produce cited research briefs; every claim carries a source; end with an open-questions list." Routine: "Every Monday 8am, scan the last week's arXiv/industry news on <topic> and deliver a brief."
2. **Newsletter Editor** — clone from default; skills: your newsletter skill; tools: file, pdf, microsoft-office, web; SOUL: house style. Routine: "1st of the month, draft the newsletter from the outline in ~/…/fmd-newsletter."
3. **Inbox Triage** — skills: `email-inbox-triage`, `meeting-action-items`, `document-to-action-items`; tools: email/himalaya, calendar, file; routines at 7:30 and 17:00.
4. **Ops / Monitor** — skills: `product-price-monitor`, `competitor-news-monitor`, `blocked-page-recovery`; routines: hourly price check, daily competitor digest; no conversation needed (or script-only routines).
5. **Coder** — clone from default, model pinned to a coding model, terminal backend Docker/SSH for isolation, approvals manual or smart, `-w` worktrees for parallel work.
6. **Writer / Personal Assistant** — memory-heavy; USER.md well curated; routine: morning brief; tools: web, python, calendar, messaging delivery.

---

## 9. Routines (cron)

A **routine** is just a Hermes **cron job**: a prompt (or a script) that runs on a schedule, in a fresh session, with a chosen set of skills, delivering its output somewhere. In the Desktop/Webapp they live in the **Routines** view (left rail) and as quick toggles in each chat's Overview pane. In the CLI they are `hermes cron …`.

### 9.1 Creating a routine

**Natural language** (easiest — in any chat):
> "Every morning at 9am, check Hacker News for AI news and send me a summary on Telegram."

Hermes uses its `cronjob_manage` tool to create the job (you'll see it appear in `hermes cron list`).

**Slash command in chat:**
```
/cron add "in 30m" "Remind me to check the build"
/cron add "every 2h" "Check server status"
/cron add "every 1h" "Summarise new feed items" --skill blogwatcher
/cron add "every 1h" "Use both skills and combine the result" --skill blogwatcher --skill maps
```

**CLI:**
```bash
hermes cron create "every 2h" "Check server status"
hermes cron create "every 1h" "Summarise new feed items" --skill blogwatcher --name "Hourly feeds"
hermes cron create "0 9 * * *" "Audit open PRs, summarise CI health, and post to #eng" \
    --workdir /Users/lonezebra/projects/acme
hermes cron list
hermes cron status
hermes cron pause <id> | resume <id> | run <id> | remove <id>
hermes cron edit <id> …
hermes cron notepad <id> set cursor 42     # small persistent state between runs
```

**Schedule formats** (any of these):

| Format | Example | Meaning |
|---|---|---|
| Duration | `"30m"`, `"2h"` | After that delay / every duration (one-shot or interval as configured) |
| "every" phrase | `"every monday 9am"`, `"every 2h"` | Natural recurring schedule |
| 5-field cron | `"0 9 * * *"` | Minute hour day-of-month month day-of-week |
| ISO timestamp | `"2030-01-01T09:00:00Z"` | One specific time |
| Event (webhook) | a webhook route with `cron_job` set | Fires the moment the event arrives, not on a clock |

### 9.2 Anatomy of a job

| Field | What it does |
|---|---|
| **name** | Display name (e.g. `[bot:researcher] Morning brief`) |
| **prompt** | The instruction. **Must be self-contained** — the job runs in a brand-new session with no conversation history. Skill text is added on top if you attach skills. |
| **schedule** | As above; pause/resume/edit/remove; **one-shot** jobs can be re-armed with `hermes cron resume <id> --at <ISO>` |
| **skills** | Zero, one or several skills loaded in order before the prompt (like `/skill-name`), including their config block |
| **model / provider** | Per-job pin. Resolution at fire time: **per-job pin → `cron.model` → main model at that moment**. `--pin` locks the current main model; `--unpin` follows it again. The agent cannot point a job at a different model — inference pins are user-owned. |
| **reasoning_effort** | Per-job thinking level (`none`…`ultra`), independent of the model pin |
| **workdir** | Run inside a project folder: its `AGENTS.md`/`CLAUDE.md`/`.cursorrules` are injected and terminal/file tools use it as cwd. Must be an existing absolute path. |
| **context_from** | Chain: job A's output becomes context for job B |
| **script** | Pre-run data collection script (output fed to the prompt) |
| **no_agent** | Script-only mode: the script runs on schedule and its stdout is delivered verbatim — **zero LLM tokens** |
| **delivery** | Where the result goes: origin chat, a local file, or configured platform targets (Telegram, Discord, …) |
| **notepad** | Small per-job key/value state (≤16 KiB per value, 64 KiB total) — e.g. cursor of last processed ID |
| **enabled / pause** | Toggle without deleting |

**Cron-run rules worth knowing:**
- Runs are **fresh sessions** → prompt must stand alone.
- Cron-run sessions **cannot create more cron jobs** (prevents runaway scheduling loops).
- Cron sessions **skip memory writes** by default (`skip_memory=True`), so a routine cannot pollute your memory — it can still read it.
- **Preflight validation**: before running, the scheduler checks that the provider credential resolves, attached skills are ready (no missing env/commands), delivery targets exist, and named MCP servers resolved. If not, `last_status = blocked_config`, **one** alert is sent, and **no LLM call is made** (a misconfigured job never spends tokens). Disable with `cron.preflight: false`.
- **Security scan at creation**: prompts are scanned for prompt-injection and exfiltration patterns; `curl` sending an `Authorization` header built from a secret is blocked (use `gh api` or a script with `terminal.env_passthrough` instead).
- **Durability**: jobs are plain JSON (`~/.hermes/cron/jobs.json`) surviving updates and restarts. A run interrupted by a restart is marked `unknown` and not retried; the next tick fires normally. If recovery can't identify the outcome, the job pauses for review.
- **Output retention**: newest 50 markdown outputs per job under `~/.hermes/cron/output/JOB_ID/` (configurable).
- **Approvals in cron**: your `approvals.cron_mode: deny` means any command that would normally ask for approval is **denied** in a cron run (nobody is there to approve). So routine prompts should only use commands that are allowed outright. You can pre-approve specific patterns in `approvals` or narrow prompts.
- **No recursive cron**, **no sudo prompts** in headless runs (see `SUDO_PASSWORD` if ever needed).

### 9.3 Event-triggered routines (webhooks)

A cron job can be fired **immediately by an external event** instead of on a clock: create a webhook route (GitHub, GitLab, generic) with `cron_job` set to the job's ID. Useful for: "when a PR gets a review comment, review it"; "when a service posts an alert, triage it". `hermes webhook subscribe|list|remove|test`.

### 9.4 Script-only routines (no LLM)

For watchdog-style jobs: a shell/python script runs on schedule, its stdout is delivered to you. `no_agent=True` (or the CLI equivalent). Zero tokens, zero model risk. Good for disk/memory alerts, CI pings, health checks. Put scripts under `~/.hermes/scripts/`; pass a credential with `terminal.env_passthrough` under your own variable name.

### 9.5 Blueprints and ideas

- `hermes blueprint` / `/blueprint` lists ready-made automation blueprints (daily brief, PR review, price watch, …) you can install and tweak.
- Good first routines for you: **morning brief** (calendar + news + tasks), **inbox triage** (7:30 + 17:00), **weekly review** (Friday 16:00), **price monitor** (every 6h), **competitor news digest** (daily), **weekly research brief** (Monday), **backup/health check** (daily, script-only), **newsletter draft** (monthly).
- Each named agent can have its own routines; they appear in the Routines view and in `hermes cron list` as `[bot:<name>] …`.
- Link into your existing folder: a routine with `--workdir "/Users/lonezebra/Local Documents/Hermes/fmd-newsletter"` picks up that folder's `AGENTS.md` and files.

---

## 10. Memory

### 10.1 What memory is

Two small text files in `<HERMES_HOME>/memories/`, injected into the system prompt at the start of every session:

| File | Purpose | Limit (yours) |
|---|---|---|
| **`MEMORY.md`** | The agent's own notes: environment facts, conventions, lessons learned, completed-work diary | 2,200 chars (~800 tokens) |
| **`USER.md`** | Your profile: name, role, timezone, preferences, communication style, pet peeves, skill level | 1,375 chars (~500 tokens) |

They are **curated**, not a log. The agent maintains them itself with the `memory` tool; you can also edit them directly (they are plain text).

### 10.2 How the agent writes memory

`memory(target="memory"|"user", operations=[{action: "add"|"patch"|"remove", content?, old_text?}])`:
- **add** — new entry
- **patch** — replace one span inside an entry (substring match), keep the rest
- **remove** — delete an entry (substring match)
- No "read" action: memory arrives via the system prompt. There is no "replace" (it wiped multi-fact entries); use patch.
- Writes are atomic and rejected if they would exceed the limit — the agent must consolidate or remove in the same turn.
- **Nudges**: the agent is prompted to review memory every `memory.nudge_interval` turns (yours: 10) and on session end (`flush_min_turns: 6`).

### 10.3 The frozen snapshot (why new memories "don't show up")

The system-prompt memory block is **captured once at session start** and never changes mid-session (this preserves prompt caching). When the agent saves a memory mid-session, it's written to disk immediately and visible in tool results — but the model only *sees it in the prompt* in the **next** session (`/new`, or a fresh CLI launch).

### 10.4 Session boundaries matter

Memory's whole design assumes sessions **end**: you regroup into the small memory file, and `session_search` fills gaps later. In a single endless session the agent never needs to recall and the snapshot never refreshes.

- **CLI**: every launch is a new session — fine.
- **Messaging platforms**: each chat is one continuous session that survives restarts. If you never reset, a chat can run for weeks: expensive (compaction over a growing history) and the memory loop rarely fires.
- **Practice**: send `/new` at natural boundaries — finished task, new topic, start of a day.

### 10.5 What to save vs skip

Save: preferences ("prefers metric units"), environment facts ("this Mac runs macOS 27, Python 3.14 via Hermes venv"), corrections ("don't use sudo for docker"), conventions ("tabs, 120 cols, Google docstrings"), completed milestones, explicit "remember this".

Skip: trivia, re-discoverable facts, raw data dumps, temporary paths, anything already in SOUL.md/AGENTS.md.

### 10.6 Write approval and troubleshooting

- `memory.write_approval: true` stages writes outside interactive CLI for review: `/memory pending`, `/memory approve all`, `/memory reject …`. Yours is **off** (writes land immediately).
- **"I told it to remember and it forgot":**
  1. Check the file actually changed: `cat ~/.hermes/memories/MEMORY.md` — models sometimes claim to save without calling the tool (small/weak models especially). Ask explicitly: "use the memory tool to save X."
  2. Check nothing is staged (`/memory pending`).
  3. Check you're reading the same agent's memory (memory is per profile).
  4. Check memory is enabled (`memory.memory_enabled`, and `memory` not under `agent.disabled_toolsets`).
  5. Remember the snapshot is frozen: start a new session after the write.
- `.env` variables are **not** memory. Facts mentioned in passing without a "remember" are not memory.
- For a location a recurring task needs every run, a **skill** is often better than memory (loads only when relevant, doesn't compete for the 2,200-char budget).

### 10.7 External memory providers

Built-in memory can be complemented (never replaced) by provider plugins: **Honcho** (dialectic user modelling), **OpenViking**, **Mem0**, **Hindsight**, **Holographic**, **Supermemory** (plus labs: ByteRover, RetainDB). They add knowledge graphs, semantic search, automatic fact extraction.

```bash
hermes memory setup      # pick and configure a provider
hermes memory status
hermes memory off
```

### 10.8 Your memory today

- `MEMORY.md`: empty (0 / 2,200) — nothing saved yet.
- `USER.md`: 567 / 1,375 chars — you already have a profile.
- No external provider; no write gate; nudge every 10 turns.

---

## 11. Skills

### 11.1 What a skill is

A **skill** is an on-demand knowledge document (`SKILL.md` + optional reference files/scripts) that teaches the agent a procedure. It is the agent's *procedural memory*. Hermes loads skills with **progressive disclosure** so they cost almost nothing until needed:

- **Level 0** — the index in the system prompt: name + short description for every skill (~3k tokens total for a big library).
- **Level 1** — full `SKILL.md` content, loaded only when the skill is invoked/relevant.
- **Level 2** — specific reference files under `references/`, loaded only when asked for.

Skills follow the open **agentskills.io** standard, so they're portable.

### 11.2 Using skills

Every installed skill is a slash command in any surface (CLI, Desktop, Telegram, …):

```
/architecture-diagram sketch the request flow for our API
/arxiv find recent papers on speculative decoding
/github create a PR for the auth refactor
/architecture-diagram                 # just the name loads it and asks what you need
```

**Stacking:** up to 5 leading `/skill` tokens in one message load together; the rest is your instruction:
```
/github /test-driven-development fix issue #123 and open a PR
```
**Bundles:** `hermes bundles` — a short `/<bundle>` alias loads several skills at once.

**Learning a new skill from anything:** `/learn <source>` — a folder, a URL, the conversation you just had, pasted notes, or a book/PDF (which becomes a knowledge-base skill with a lean SKILL.md + one reference file per chapter).

### 11.3 Your skills today

15 enabled (12 builtin, 3 local): `hermes-organization-guide`, `project-status-automation-system`, `hermes-link` (local/external); `email-inbox-triage`, `document-to-action-items`, `meeting-action-items`, `microsoft-office`, `pdf`, `product-price-monitor`, `weekly-review-planning`, `competitor-news-monitor`, `grounded-citations`, `github`, `plan` (invoke as `/skill plan`), `blocked-page-recovery` (builtin). Hub directory initialised in this session; 0 hub-installed yet. Extra skill dir: `/Users/lonezebra/.hermeslink/hermes-skills`.

### 11.4 Where skills live

- `~/.hermes/skills/` — primary directory and source of truth (bundled skills are copied here on install; hub-installed and agent-created skills also go here).
- **External directories** — extra folders scanned alongside (yours: `/Users/lonezebra/.hermeslink/hermes-skills`), configured via `skills.external_dirs`.
- Categories are just subfolders (e.g. `software-development/github/`).
- Each agent has its own `skills/` inside its profile.

### 11.5 Creating and editing skills

The agent creates skills itself with the `skill_manage` tool when it learns a procedure (it is nudged every `skills.creation_nudge_interval` turns — yours: 15), and patches them when it finds a better way. You can also:

- `/learn …` — author a skill from sources (see above).
- Ask: "Save this workflow as a skill called …".
- Hand-write `SKILL.md`.

**`SKILL.md` format:**
```markdown
---
name: my-skill
description: Short description (≤60 chars) used in the index
version: 1.0.0
platforms: [macos, linux]          # optional: restrict by OS
metadata:
  hermes:
    tags: [python, automation]
    category: devops
    requires_toolsets: [terminal]  # optional conditional activation
    fallback_for_toolsets: [web]
    config:                        # optional settings exposed to /skill config
      - key: my.setting
        description: "What this controls"
        default: "value"
---

# Skill Title

## When to Use
Trigger conditions.

## Procedure
1. Step one
2. Step two

## Pitfalls
- Known failure modes and fixes

## Verification
How to confirm it worked.
```

Quality rules that make skills work well: a precise ≤60-char description (that's all the model sees before loading); concrete commands/facts rather than vague advice; "when to use" triggers; pitfalls with fixes; a verification step; reference material split into `references/` files.

### 11.6 The curator (skill maintenance)

A background janitor that only touches **agent-created** skills (`created_by: "agent"`); bundled and hub skills are off-limits; it **never deletes** — at most archives; pinned skills are exempt.

```bash
hermes curator status | usage | run | pause | resume | pin <name> | unpin <name>
hermes curator archive <name> | restore <name> | list-archived | prune | backup | rollback
```
- Tracks `use_count`, `view_count`, `patch_count`, `last_activity_at`, `state` in `~/.hermes/skills/.usage.json`.
- Deterministic sweeps (staleness, archive) cost **zero tokens**. The optional LLM "consolidate overlapping skills" pass is **off by default** (`curator.consolidate: true` to opt in).
- Slash equivalents: `/curator …`.

### 11.7 Skills Hub, bundles, gates

```bash
hermes skills browse
hermes skills search "react" --source skills-sh
hermes skills inspect <id>
hermes skills install official/security/1password     # official optional skill
hermes skills install <hub-id-or-URL>
hermes skills update | check | uninstall <name>
hermes skills tap add <github-repo>                    # add a repo as a skill source
hermes bundles                                          # list skill bundles
hermes skills opt-out [--remove]                        # stop seeding bundled skills
hermes skills reset <name> [--restore]                  # reset a modified bundled skill
```

- **`skills.write_approval: true`** stages every skill write from `skill_manage` for review: `/skills pending`, `/skills diff <id>`, `/skills approve <id>|all`, `/skills reject <id>|all`. Yours is off.
- **Skills created during a live conversation** are announced to the model on its next message (a one-time note naming new skills); the system prompt itself picks the change up at the next compaction. `/reload skills` only refreshes the slash commands.
- Bundled skills you edit are treated as **user-modified** and never overwritten by updates (`hermes skills diff <name>` shows the difference; `hermes skills reset` re-baselines).

---

## 12. Tools and toolsets

### 12.1 The tool families

| Family | Tools | Notes |
|---|---|---|
| **Terminal & processes** | `terminal`, `process_manage` | Shell commands, background jobs, PTYs |
| **Files** | `read_file`, `write_file`, `patch`, `search_files` | PDFs/Office/notebooks auto-extract to text; syntax checks after writes |
| **Code execution** | `execute_code` | Python that calls Hermes tools via RPC — collapses multi-step pipelines into one turn (yours: 300 s, 50 tool calls) |
| **Web** | `web_search`, `web_extract` | Providers configurable (yours: Firecrawl; also SearXNG, Tool Gateway, …) |
| **Browser** | `browser_exec`, `browser_cdp`, `browser_dialog`, `browser_vault` | Real Chromium via CDP, Python helpers, screenshots, logins from vault; cloud browsers; your own Chrome via `/browser connect` |
| **Computer use** | desktop GUI control (`cua-driver`) | Clicks/types in the background on macOS/Windows/Linux without moving your cursor |
| **Vision & media** | `vision_analyze`, `image_generate`, video tools, `text_to_speech` | Paste images, generate images/video, TTS |
| **Memory & recall** | `memory`, `session_search` | Curated memory + FTS5 over all past sessions |
| **Skills** | `skills_list`, `skill_view`, `skill_manage` | Progressive-disclosure skill system |
| **Orchestration** | `todo_list`, `clarify`, `delegate_task`, `execute_code` | Planning, asking you questions, subagents |
| **Automation** | `cronjob_manage` | Routines: create/list/update/pause/resume/run/remove |
| **Connections** | `manage_connections` | Hosted app accounts (Nous Portal connectors) + MCP servers; every change asks you |
| **Project** | named multi-folder workspace tools | `hermes project` workspaces |
| **Kanban** | `kanban_*` | Only for dispatcher-spawned workers (or opted-in profiles) |
| **Phone** | `mobile_*` (16 tools) | Calendar, reminders, health, contacts, location, alarms via Hermes Mobile (plugin installed by default) |
| **Browser vault** | `browser_vault` | Fill saved logins/2FA/cards without the password entering the chat |
| **Desktop UI** | preview pane, annotations, theme, tour | Hermes Desktop control tools |

### 12.2 Using and toggling tools

```bash
hermes tools                      # interactive picker per platform
hermes tools list
hermes tools enable <toolset>
hermes tools disable <toolset>
hermes chat --toolsets "web,terminal"   # one run only
```
- Toolsets: `web`, `search`, `terminal`, `file`, `browser`, `vision`, `image_gen`, `video`, `video_gen`, `x_search`, `tts`, `skills`, `memory`, `session_search`, `code_execution`, `delegation`, `cronjob`, `clarify`, `todo`, `project`, `kanban`, `computer_use`, `connections`, `security`, `debugging` (off by default), `safe` (minimal), plus plugin/MCP toolsets (`mcp-<server>`).
- `platform_toolsets` in config assigns a different toolset bundle per surface (yours: `hermes-cli` for CLI, `hermes-telegram`, `hermes-discord`, etc., `hermes-api-server` for the API).
- **Changes take effect on `/new`** — never mid-conversation (prompt caching).
- **Tool search**: when many MCP/plugin tools are attached, their schemas can be loaded on demand instead of all at once (the model searches for the tool it needs).

### 12.3 Terminal backends

| Backend | Where commands run | Best for |
|---|---|---|
| `local` (yours) | On the Mac, as you | Trusted daily work |
| `docker` | One persistent long-lived container shared across the process (`/workspace`, `/root` persist with `container_persistent`) | Sandboxing, reproducibility |
| `ssh` | Remote host (`TERMINAL_SSH_HOST/USER/KEY`) | Keeping the agent away from its own code; servers |
| `modal` / `daytona` / `vercel_sandbox` | Cloud sandboxes; serverless persistence | Cheap idle cloud environments |
| `singularity` / `sprites` (plugins) | HPC containers / Fly.io sandboxes | Specialised |

Yours: `local`, cwd `/Users/lonezebra/Local Documents/Hermes`, 180 s timeout. (Tip: shell rc files that are slow or interactive can hang agent commands — keep a non-interactive guard at the top of `.zshrc`.)

### 12.4 MCP (Model Context Protocol)

Connect external tool servers:
```bash
hermes mcp add NAME --url https://… --auth oauth
hermes mcp add NAME --command "npx …"
hermes mcp list | test NAME | configure NAME | remove NAME
```
Each server's tools become a dynamic toolset `mcp-<server>`; you can filter which tools load. `/reload mcp` refreshes in-session. `manage_connections` in chat can install/authorize MCP servers for you (with your consent). Hosted app accounts (Google, etc.) can also be connected through the Nous Portal — see `manage_connections`.

### 12.5 Plugins (yours)

`hermes plugins list|install|enable|disable|remove`. Plugins add toolsets, platform adapters, memory providers, model providers, themes, hooks. Your 12 enabled: `blender`, `disk-cleanup`, `google`, `google_chat-platform`, `hermes-browser-extension`, `hermes-mobile-app-connector`, `hermes-security`, `memory-wiki`, `photon` (iMessage), `qqbot`, `rea`, `weixin`. Browse the catalog in **Hermes Market → Plugins** (Desktop) or `hermes plugins`.

---

## 13. Context files, personality and instructions

### 13.1 `SOUL.md` — who Hermes is

`~/.hermes/SOUL.md` is a global persona + standing instructions file injected into the system prompt for every session of that agent. Yours is a custom "be direct, no fluff, plain claims, depth is earned" text. Each named agent can have its own SOUL.md.

- Keep it short, behaviour-shaped, and stable — it's in every prompt.
- Built-in `agent.personalities` (yours defines `surfer` and `hype`) can be switched with `/personality <name>` without editing SOUL.md.

### 13.2 Project context files

When a session starts in a directory, Hermes looks for and injects, in order: `.hermes.md`, `AGENTS.md`, `CLAUDE.md`, `.cursorrules` (from cwd upward). They hold folder-specific rules and conventions.

- Yours: `/Users/lonezebra/Local Documents/Hermes/AGENTS.md` contains your "save every project under `.../Hermes/<project-name>/`" rule. Any session whose cwd is that folder (including terminal `cwd` default and `--workdir` cron jobs) reads it.
- `--ignore-rules` skips all of it for one run (debugging).

### 13.3 The four files at a glance

| File | Who writes it | When the agent sees it |
|---|---|---|
| `SOUL.md` | You | Every session (global persona) |
| `USER.md` | Agent (via memory tool), you can edit | Every session (frozen at start) |
| `MEMORY.md` | Agent | Every session (frozen at start) |
| `AGENTS.md` / `CLAUDE.md` / `.hermes.md` | You | Sessions rooted in that folder |

### 13.4 Context references

Type `@` in a message to attach files, folders, git diffs, or URLs directly into a message (e.g. `@file:src/app.py`, `@git:diff`). Attachments are resolved and included in that turn without the agent having to read them itself.

---

## 14. Surfaces in depth

### 14.1 Hermes Desktop (the app you have)

Native Electron app for macOS/Windows/Linux. What it gives you beyond a chat box:

- **Streaming chat** with tool output shown live; **session list**; **⌘K command palette**; **drag-and-drop files**; native notifications.
- **Preview pane** beside the chat (HTML/web pages/files/diffs), **file tree**, **Git diff review**, **host terminal**.
- **Agents** page + sidebar (section 8), **Group chats**, **Routines** view, **Library**, **Hermes Market** (plugins/skills).
- **Voice** input and **wake word**, **Agent Screen** for headless-hosted agents (watch and take over the remote desktop when 2FA/CAPTCHA appears).
- **Settings → Machines** (multi-connection): register local runtime, remote machines on LAN/VPS, SSH hosts, Hermes Cloud instances, and use agents across all of them side by side — every registered machine stays connected; background agents keep streaming whichever machine you're viewing.
  - **Add connection → Remote gateway** (Session token or Sign in). **Primary gateway → Connection mode → Remote gateway** swaps the app's own backend (Remote URL + token or OAuth).
  - **Create on** lets the New Agent dialog create an agent on any connected machine.
- **Plugins** (`~/.hermes/desktop-plugins/`) extend the app UI: panes, widgets, ⌘K commands, pages, status-bar items, keybinds, themes.
- **Backup & Transfer** in Settings backs up the whole agent.
- Closing the window never stops the gateway or routines.

### 14.2 Webapp

`hermes webapp` serves the same Desktop workspace from the gateway in a browser — including Agents, Group chats, Routines, Library, Market, file tree, Git review, previews, host terminal. Native-only things stay in Electron (global shortcuts, overlays, OS-window inspection, external terminal launch, updater). Screen/mic features need HTTPS or `127.0.0.1`. Remote sign-in is configured via Nous Portal OAuth, username/password, deployment tokens, or OIDC.

### 14.3 CLI and TUI

```bash
hermes                       # interactive (TUI if display.interface: tui)
hermes --cli                 # force classic REPL
hermes chat -q "question"    # single query, non-interactive
hermes -z "question"         # one-shot: prints ONLY the final response (scripts/pipes)
hermes -m MODEL --provider P # override model for this run
hermes -t web,terminal       # restrict toolsets for this run
hermes -s skill1,skill2      # preload skills
hermes -c / --continue       # continue most recent session
hermes -r <id|title>         # resume a session
hermes -w                    # isolated git worktree
hermes -p NAME               # run as a named agent
hermes --yolo                # skip command approval for this run
hermes --safe-mode           # disable all customisations (troubleshooting)
hermes --ignore-rules        # skip AGENTS/SOUL/memory/skill injection
```

### 14.4 Messaging gateway

`hermes gateway run|install|start|stop|restart|status|setup`. One gateway process serves **all** platforms configured; each platform is an adapter. 20+ platforms include Telegram, Discord, Slack, WhatsApp (Baileys bridge or Business Cloud API), iMessage (Photon / BlueBubbles), Signal, Email (IMAP/SMTP), SMS (Twilio), Matrix, Mattermost, Teams, Google Chat, LINE, IRC, SimpleX, ntfy, Home Assistant, DingTalk, Feishu, WeCom, Weixin, QQ, Yuanbao, Webhooks, A2A, and the OpenAI-compatible API server.

- Setup: `hermes gateway setup` (per-platform wizards); tokens live in `.env`.
- **Authorization**: only allow-listed users/chats are served; pairing flow for new users; `/approve` `/deny` for risky commands; home channel via `/sethome`.
- **Sessions**: a chat is one continuous session (see 10.4); group chats get per-user sessions by default (`group_sessions_per_user: true`); `/topic` for Telegram DM topics.
- **Delivery**: results, generated files, images, and voice messages are sent natively (files/audio detected by path; `[[as_document]]` forces attachment delivery).
- **Voice**: voice messages auto-transcribed (STT); TTS replies with `/voice tts`/`/voice on`; Discord voice channels supported.
- **Your gateway**: `api_server` on `127.0.0.1:8642` + iMessage via Photon, supervised by launchd.
- **Diagnostics**: `~/.hermes/logs/gateway.log`, `hermes logs [-f] [errors]`, `/platforms [pause|resume|list]`.

### 14.5 API server, proxy, ACP, mobile

- **API server**: an OpenAI-compatible endpoint so any OpenAI client (scripts, Open WebUI, other tools) can talk to Hermes. Enabled on yours at `127.0.0.1:8642` with a key in `platforms.api_server.extra.key`. Toolsets: `hermes-api-server` + `clarify`.
- **`hermes proxy`**: a local OpenAI-compatible API backed by whichever **OAuth** provider you're signed into (e.g. use your Nous Portal subscription from Codex CLI, Aider, Cline) — API key printed by `hermes proxy start` (also in `$HERMES_HOME/proxy_token`).
- **ACP** (`hermes acp`): agent inside ACP-compatible IDEs (VS Code, Zed, JetBrains).
- **Mobile**: Hermes Mobile app pairs with your gateway (over Tailscale/Cloudflare tunnel), gives push notifications and the `mobile_*` phone tools (permission-granted per agent on the phone). Your `hermes-mobile-app-connector` plugin is installed; Hermes Link (`hermeslink` daemon) is running for the HermesPilot app.

---

## 15. Sessions and state

- **Storage**: `~/.hermes/state.db` (SQLite + FTS5) holds session metadata, full message history, and model config; `~/.hermes/sessions/` holds routing index and `*.jsonl` transcripts.
- **Manage**: `hermes sessions list|browse|rename <id> <title>|delete <id>|export <file>|prune|stats`.
- **Resume**: `hermes -c`, `hermes --resume <id|title>`, `/resume [name]` in chat.
- **In-session control**: `/new` (fresh), `/compact [here N]` (compress now), `/branch [name]` (fork), `/undo [N]`, `/retry`, `/title`, `/status` (tokens/context), `/stop` (kill background), `/bg <prompt>` (separate background session), `/btw <question>` (side question without derailing), `/queue` (send after next turn), `/steer` (inject after next tool call).
- **The agent can search history**: `session_search` (FTS5 + summarisation) across all past sessions of that agent.
- **Checkpoints**: with `checkpoints.enabled` (yours: true), destructive edits create shadow-git snapshots; `/rollback [N]` lists and restores filesystem checkpoints.
- **Auto-archive/reset**: `session_reset.mode` (yours `none`) can auto-reset idle sessions on gateways; `sessions.auto_archive` retires old ones (never Bot Chats).
- **Logs**: `~/.hermes/logs/`, `hermes logs`, `hermes logs -f`, `hermes logs errors`.

---

## 16. Automation beyond routines

| Feature | What it does | How to use |
|---|---|---|
| **Routines (cron)** | Scheduled prompt/script, fresh session, own skills/model/workdir/delivery | Section 9 |
| **Delegation** | Parallel subagents inside a session | `delegate_task` (8.4) |
| **Loops** | Re-run a prompt on a recurring interval inside the current session (Hermes' take on `/loop`) | `/loop 10m <prompt> [--later] [--forever]` (old `/heartbeat` was merged into it) |
| **Persistent goals** | A standing objective the agent keeps working toward across turns until done | `/goal <text>`, `/goal sub`, `/goal pause\\\|resume\\\|clear` |
| **Webhooks / event triggers** | An external event (GitHub PR, alert, form) fires a routine immediately | `hermes webhook subscribe …` + routine `cron_job` link; docs: Webhooks |
| **Event hooks** | Your own scripts run at lifecycle points (pre/post tool call, session events, etc.) | `hooks:` in config; yours has `pre_tool_call` → `scope_guard.py` |
| **Batch processing** | Run the agent over many inputs to generate trajectories/datasets in parallel | docs: Batch Processing |
| **Blueprints** | Ready-made automation setups you can install and tweak | `/blueprint`, `hermes blueprint` |
| **`hermes send`** | One-off message through a configured platform from any shell script | `hermes send --platform … "text"` |
| **Mixture of Agents** | Named presets that combine several models for one prompt | `hermes moa`, `/moa <prompt>` |
| **A2A** | Agent-to-agent protocol plugin so other agents can send *your* Hermes tasks over HTTP | Plugin in catalog |

---

## 17. Security and permissions

### 17.1 Approvals

Risky commands are gated by the **approval system** (`approvals:` in config):

| Mode | Behaviour |
|---|---|
| `smart` (yours) | Routine/safe commands run; dangerous ones ask (or match the deny list) |
| `manual` | Every command asks |
| `off` / `--yolo` | No prompts (use only in throwaway environments) |

- **`approvals.deny`** — patterns always refused (yours: `git push --force*`, `git push -f*`, `git reset --hard*`, `rsync *--delete*`, `*curl*|*sh*`, `scp *`).
- **`approvals.cron_mode: deny`** and **`unattended_mode: deny`** — in scheduled/unattended runs, anything needing approval is denied instead of hanging (yours).
- `approvals.timeout`, `destructive_slash_confirm` (yours: true).
- On messaging platforms: `/approve [session|always]`, `/deny [all] [reason]`.

### 17.2 Secrets and privacy

- **Secrets only in `~/.hermes/.env`**. Read with `${VAR}` references in config (like your `api_key: ${HERMES_PROVIDER_BUDDY_E2284DC3_API_KEY}`).
- **Secret redaction** (`security.redact_secrets`) masks API keys/tokens in tool output, logs and transcripts.
- **Website blocklist** (`security.website_blocklist`) blocks domains.
- **Credential vault** (`browser_vault`): the agent can sign into sites and fill cards/addresses without ever seeing the password.
- **External secret stores**: `hermes secrets bitwarden|onepassword` pull keys at startup instead of keeping them in `.env`.

### 17.3 Isolation

- **Terminal backend** — run the agent's shell in Docker/SSH/cloud so prompt-injected commands can't touch your Mac.
- **Egress proxy** — for remote sandboxes, real API keys stay on the host; the sandbox only holds opaque proxy tokens (optional, advanced).
- **Checkpoints** — `/rollback` undoes destructive changes.
- **Backups** — `hermes backup snapshot`, Settings → Backup & Transfer; `hermes profile export`.

### 17.4 Your posture today (summary)

Smart approvals ✓, deny list ✓, cron/unattended deny ✓, pre-tool hook with `fail_closed` ✓, checkpoints ✓, secret redaction (defaults) ✓, local terminal backend (the main risk: the agent can act on your Mac within its scope; tighten with Docker if you start doing untrusted work).

---

## 18. Extending Hermes

| Extension | What it does | Where |
|---|---|---|
| **Plugins** | Add tools, platforms, model/memory/search providers, hooks | `hermes plugins install\\\|enable\\\|disable\\\|list`; **Hermes Market** in Desktop |
| **MCP servers** | External tool servers via Model Context Protocol | `hermes mcp add …` |
| **Skills** | Procedures (section 11) | `~/.hermes/skills/`, Hub, `/learn` |
| **Themes / skins** | Recolour every surface | `hermes skin list\\\|use\\\|set <key> <hex>`; `display.skin`; edit the **active** skin, never fork `default` |
| **Desktop plugins** | UI panes/widgets/commands/pages in the Desktop app | `~/.hermes/desktop-plugins/` |
| **TUI widgets** | Docked panel apps in the Ink TUI | `~/.hermes/tui-widgets/` |
| **Pets** | Animated mascots reacting to agent activity | `hermes pets`; `~/.hermes/pets/` |
| **Language packs** | UI translations | docs: Language Packs |
| **Agent distributions** | Package an agent as a git repo | `hermes profile export/import` |
| **Hooks** | Run your code on lifecycle events | `hooks:` in config |
| **MoA presets** | Multi-model ensembles | `hermes moa` |

---

## 19. Cheat sheet

### 19.1 Everyday CLI

| Goal | Command |
|---|---|
| Chat | `hermes` |
| One-shot | `hermes chat -q "…"` / `hermes -z "…"` |
| Resume | `hermes -c` / `hermes -r <id>` |
| Health | `hermes doctor` · `hermes status --full` |
| Model | `hermes model` |
| Config | `hermes config get\\\|set\\\|edit\\\|show` |
| Tools | `hermes tools [list\\\|enable\\\|disable]` |
| Skills | `hermes skills list\\\|browse\\\|install\\\|update` |
| Agents | `hermes profile list\\\|create\\\|use\\\|show\\\|delete`; `hermes -p <name> chat` |
| Routines | `hermes cron list\\\|create\\\|edit\\\|pause\\\|resume\\\|run\\\|remove` |
| Gateway | `hermes gateway status\\\|start\\\|stop\\\|restart\\\|setup` |
| Sessions | `hermes sessions list\\\|browse\\\|export\\\|prune` |
| Logs | `hermes logs [-f] [errors]` |
| Plugins | `hermes plugins list\\\|install\\\|enable\\\|disable` |
| MCP | `hermes mcp list\\\|add\\\|test\\\|remove` |
| Auth | `hermes auth list\\\|add\\\|status` |
| Backup | `hermes backup snapshot` |
| Curator | `hermes curator status\\\|run\\\|pin\\\|archive` |

### 19.2 In-session slash commands (most used)

| Area | Commands |
|---|---|
| Session | `/new`, `/compact`, `/branch`, `/undo`, `/retry`, `/title`, `/status`, `/stop`, `/rollback`, `/diff`, `/backup snapshot` |
| Flow | `/bg <prompt>`, `/btw <question>`, `/queue <prompt>`, `/steer <prompt>`, `/goal`, `/loop 10m <prompt>` |
| Model | `/model [name] [--global]`, `/reasoning [level]`, `/personality [name]`, `/fast`, `/verbose` |
| Tools | `/tools`, `/toolsets`, `/skills`, `/skill <name>`, `/bundles`, `/learn <source>`, `/curator`, `/plugins`, `/reload [mcp\\\|skills]` |
| Automation | `/cron [sub]`, `/blueprint [name]`, `/kanban [sub]`, `/suggestions` |
| Memory | `/memory [pending\\\|approve\\\|reject]` |
| Info | `/help`, `/usage`, `/insights`, `/whoami`, `/profile`, `/platforms`, `/journey`, `/billing`, `/version` |
| Voice/UI | `/voice [on\\\|off\\\|tts]`, `/skin [name]`, `/statusbar`, `/timestamps`, `/pet` |
| Exit | `/quit` (`/exit`) |

---

## 20. Your setup plan — step by step

### 20.1 Already done (verified today)

- [x] Hermes Desktop v1.0.5 + CLI installed (`/Applications/Hermes Agent.app`, `/Users/lonezebra/.local/bin/hermes`)
- [x] Model provider `hp-buddy` (Bremsir LiteLLM over tailnet) active; Anthropic, LM Studio, Nous Portal also configured
- [x] Gateway running under launchd, auto-start at login; `api_server` + iMessage (Photon) platforms live
- [x] Terminal backend `local`, cwd `~/Local Documents/Hermes`; project rule in `AGENTS.md`
- [x] Memory on (USER.md filled, MEMORY.md empty yet), checkpoints on, smart approvals + deny list + scope guard hook
- [x] 15 skills enabled (12 builtin, 3 local); plugins enabled; STT local Whisper `base`; TUI interface
- [x] **Fixed this session:** dead IPv6 route → `network.force_ipv4: true`; Skills Hub directory initialised (`hermes skills list`)

### 20.2 Do these next (in order, ~15 minutes total)

1. **Confirm health**
   ```bash
   hermes doctor            # expect 0 issues
   hermes status --full
   ```

2. **Add a fallback provider** (so Hermes keeps working if the LiteLLM tailnet endpoint is down):
   ```bash
   hermes fallback list
   hermes fallback add      # pick a secondary model/provider, e.g. Anthropic or a Nous Portal model
   ```
   If you haven't already signed into Nous Portal, `hermes auth add nous` (or `hermes setup --portal`) gives you one OAuth for models **and** web/image/TTS/browser tools.

3. **Have a first real conversation in the CLI/TUI**
   ```bash
   cd "/Users/lonezebra/Local Documents/Hermes"
   hermes
   ```
   Then try: `/help`, ask it to list your skills ("what skills do you have?"), and give it a small task in a test folder. Run `/status` to see model/context, `/new` when you switch topics.

4. **Put something in memory deliberately**
   Tell it a durable preference ("Use the memory tool to save: …"), then verify:
   ```bash
   cat ~/.hermes/memories/MEMORY.md ~/.hermes/memories/USER.md
   ```
   Then `/new` and ask "what do you remember about me?" — it should answer from the new snapshot.

5. **Try a skill and `/learn`**
   ```
   /skills browse
   /github list my open PRs
   /learn the procedure we just used in this conversation
   ```

6. **Create your first routine** (one of these):
   ```
   /cron add "every day 8am" "Give me a short morning brief: today's calendar, overnight news on AI tools, and any open items from yesterday's session."
   /cron add "every monday 9am" "Summarise last week's activity in ~/Local Documents/Hermes and list what to do this week." --skill weekly-review-planning
   ```
   Check it with `hermes cron list`; test immediately with `hermes cron run <id>`. Remember `cron_mode: deny` — keep routine prompts to commands that don't need approval.

7. **Create your first named agent** (Desktop → **Agents** → **New agent**, or CLI):
   ```bash
   hermes profile create researcher --clone
   hermes -p researcher chat
   ```
   In the dialog: give it a Title, a Description, a SOUL.md ("You are my research analyst…"), and untick skills/toolsets it doesn't need (e.g. leave terminal off if it only researches). Open its Bot Chat and start a group chat with it + default to test `@mentions`.

8. **Wire up your phone (optional but recommended)**
   - iMessage via Photon is already live; add Telegram/Discord when useful: `hermes gateway setup`.
   - Pair the Hermes Mobile app (plugin installed) for push + phone tools; Hermes Link is already running.

9. **Back it up**
   ```bash
   hermes backup snapshot
   ```
   Or Desktop → Settings → **Backup & Transfer**.

10. **Optional polish**
    - Voice: `/voice on` in a chat; wake word config in docs.
    - Theme: `hermes skin list`, `hermes skin set <key> <hex>`.
    - Local models: `hermes model` → LM Studio for offline work.

### 20.3 A 7-day ramp

| Day | Do | Why |
|---|---|---|
| 1 | Steps 1–3 above | Get a clean baseline and a working chat |
| 2 | Step 4–5 (memory + a skill) | See the learning loop work |
| 3 | Step 6 (one routine) | Automation starts paying off |
| 4 | Step 7 (first named agent) | Separate concerns, better focus |
| 5 | Telegram/mobile (step 8) | Reach Hermes away from the Mac |
| 6 | Fallback provider + backups (steps 2, 9) | Resilience |
| 7 | Review `hermes curator status`, `/journey`, `/insights` | See what it has learned and prune |

---

## 21. Troubleshooting and FAQ

**The agent seems less capable / "dumber" than before**
- Check the model actually in use: `/status` or `hermes status`. A session-level `/model` switch or a provider fallback may have quietly changed it.
- Long session? `/compact` or `/new` — context pressure degrades quality.
- Did memory/skills load? `hermes --ignore-rules` or `--safe-mode` isolates customisations.
- Wrong folder context? `AGENTS.md` only loads from cwd upward.
- Docs: "Troubleshooting: My Agent Feels Dumber".

**"It said it remembered, but next session it forgot"** → section 10.6 checklist (write actually happened? staged? same agent? memory enabled? new session started?).

**A command hangs or times out** → shell rc files (`.zshrc`) that prompt or run heavy init; see 12.3 tip. Or the approval prompt is waiting on a gateway platform (`/approve`). `hermes doctor` for connectivity.

**Gateway won't start / bots are silent**
```bash
hermes gateway status
hermes logs -f
hermes gateway restart
```
On macOS it's a launchd service (`~/Library/LaunchAgents/ai.hermes.gateway.plist`); `launchctl print gui/$(id -u)/ai.hermes.gateway` for details.

**Cron job didn't run** → `hermes cron list` for `last_status`; `blocked_config` means preflight failed (credential, skill deps, delivery target). `hermes cron run <id>` runs now. Logs: `hermes logs`.

**Update / install issues** → `hermes update` (source), or reinstall Desktop installer. `hermes --safe-mode` to rule out plugins/skills/memory.

**Emergency reset** → `hermes --safe-mode`; config backup files `~/.hermes/config.yaml.bak-*`; `hermes backup snapshot`; `hermes doctor --fix`.

---

## 22. Glossary

| Term | Meaning |
|---|---|
| **Agent** | A Hermes instance = a Hermes home directory (`~/.hermes` or a profile). Also the general term for the AI worker. |
| **Profile / named agent** | An isolated Hermes home under `~/.hermes/profiles/<name>/` with its own config, keys, memory, skills, sessions. |
| **Subagent / delegate** | Temporary child run spawned by `delegate_task`; isolated context, returns a summary. |
| **Routine** | A cron job: scheduled prompt/script with its own skills, model pin, working dir and delivery. |
| **Gateway** | The long-running background service owning messaging adapters, sessions, and the cron scheduler. |
| **Tool / toolset** | A function the model can call / a named group of such functions you can enable or disable. |
| **Skill** | On-demand procedure document (`SKILL.md`) loaded progressively. |
| **Memory** | The two curated files (`MEMORY.md`, `USER.md`) injected at session start. |
| **Session** | One conversation, stored in `state.db`. |
| **Bot Chat** | The permanent canonical conversation of a named agent in the Agents view. |
| **Curator** | Background maintenance of agent-created skills (usage tracking, staleness, archive — never delete). |
| **Prompt cache / frozen snapshot** | The system prompt is fixed at session start (including memory), which is why changes appear next session. |
| **Terminal backend** | Where the agent's shell runs: local, Docker, SSH, or cloud sandbox. |
| **Compression** | Automatic summarising of old context when the conversation nears the context limit. |
| **Checkpoint** | Shadow-git snapshot of files, restorable with `/rollback`. |
| **MCP** | Model Context Protocol — standard for connecting external tool servers. |
| **ACP** | Agent Client Protocol — how Hermes runs inside IDEs. |
| **Tool Gateway** | Nous Portal's bundle of web search, image generation, TTS, cloud browser under one subscription. |
| **Kanban** | Durable multi-agent task board with a dispatcher and worker lanes. |
| **Distribution** | A git-packaged whole agent (personality, skills, routines, config) others can install. |

---

## 23. Where to learn more

Key docs pages (all at `https://hermesagent.com/docs/…`):

- **Getting started:** `/getting-started/installation`, `/getting-started/quickstart`, `/getting-started/first-week`, `/getting-started/memory-explained`
- **Core:** `/user-guide/configuration`, `/user-guide/configuring-models`, `/user-guide/sessions`, `/user-guide/profiles`, `/user-guide/bot-mode`
- **Features:** `/user-guide/features/tools`, `/user-guide/features/skills`, `/user-guide/features/memory`, `/user-guide/features/cron`, `/user-guide/features/delegation`, `/user-guide/features/kanban`, `/user-guide/features/curator`, `/user-guide/features/goals`, `/user-guide/features/loops`
- **Everything else:** `/llms.txt` (one-line index of every page) and `/llms-full.txt` (the whole documentation in one file)
- **Reference:** `/reference/cli-commands`, `/reference/slash-commands`, `/reference/tools-reference`, `/reference/toolsets-reference`, `/reference/profile-commands`
- **Security:** `/user-guide/security`, `/guides/secure-hermes-on-a-work-machine`
- **Troubleshooting:** `/reference/faq`, `/guides/troubleshooting-agent-quality`

---

*End of guide. This document lives in `/Users/lonezebra/Local Documents/Hermes/hermes-guide/`.*
