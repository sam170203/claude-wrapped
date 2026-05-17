<div align="center">

<img src="banner.svg" alt="Claude Wrapped" width="100%"/>

<br/>

[![Claude Code](https://img.shields.io/badge/Claude_Code-Skill-blueviolet?style=flat-square&logo=anthropic&logoColor=white)](https://claude.ai/claude-code)
[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey?style=flat-square)](#installation)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

**Like Spotify Wrapped, but for your AI coding sessions.**
Get a full interactive recap of your year with Claude Code — right in your terminal.

</div>

---

## Credits

This project is based on the original **[Claude-Code-Wrapped-Skill](https://github.com/natedemoss/Claude-Code-Wrapped-Skill)** by **[Nate DeMoss (@natedemoss)](https://github.com/natedemoss)**. All credit for the idea, design, and original code goes to him. ⭐ his repo!

This fork adds a **one-command terminal launcher** so you can run `wrapped` from anywhere in your shell — no need to open Claude Code first.

---

## What is this?

**Claude Code Wrapped** generates a beautiful, interactive year-in-review of everything you've built with AI.

It reads your local Claude Code session data — no API calls, no uploads, 100% private — and turns it into a **slide-by-slide terminal experience** with charts, stats, and your developer archetype.

<br/>

## Preview

<div align="center">
<img src="demo.svg" alt="Claude Wrapped Demo" width="100%"/>
</div>

<br/>

## Quick Install (run `wrapped` from any terminal)

Three steps. Works on macOS / Linux.

**1. Clone the repo:**

```bash
git clone https://github.com/sam170203/claude-wrapped.git ~/claude-wrapped
```

**2. Create the global command:**

```bash
sudo tee /usr/local/bin/wrapped > /dev/null <<EOF
#!/bin/bash
exec python3 \$HOME/claude-wrapped/wrapped.py "\$@"
EOF
sudo chmod +x /usr/local/bin/wrapped
```

> On Apple Silicon Macs with Homebrew, you can use `/opt/homebrew/bin/wrapped` instead (no `sudo` needed).

**3. Run it:**

```bash
wrapped
```

That's it. Open Ghostty, iTerm, or any terminal — type `wrapped` from anywhere. Done.

<br/>

## Use as a Claude Code Skill (alternative)

If you'd rather invoke it from inside Claude Code with `/wrapped`:

```bash
# macOS / Linux
cp -r ~/claude-wrapped ~/.claude/skills/wrapped

# Windows (PowerShell)
Copy-Item -Recurse claude-wrapped "$env:USERPROFILE\.claude\skills\wrapped"
```

Then in Claude Code, just type `/wrapped`.

<br/>

## Controls

| Key | Action |
|:----|:-------|
| `SPACE` or `ENTER` | Next slide |
| `Q` or `ESC` | Quit |

<br/>

## The Slides

| Slide | What you see |
|:------|:-------------|
| **Year at a Glance** | Total messages, sessions, tool calls, tokens, first session date |
| **Tools You Loved** | Bar chart of every tool ranked by usage |
| **When You Code** | Hour-by-hour heatmap with your peak coding time |
| **Your Coding Days** | Day-of-week breakdown — are you a weekend warrior? |
| **Legendary Session** | Your longest session ever, with duration and message count |
| **Your AI Fleet** | Model usage split — Haiku vs Sonnet vs Opus |
| **Your Claude Bill** | Estimated cost by model, plus daily / weekly / monthly projections |
| **Files You Couldn't Quit** | Most edited files across all your projects |
| **Go-To Commands** | Your most-used slash commands |
| **Developer Archetype** | The Marathon Runner? The Automator? Find out. |

<br/>

## How It Works

Claude Code Wrapped reads three local files that Claude Code maintains automatically:

| File | What it contains |
|:-----|:----------------|
| `~/.claude/stats-cache.json` | Aggregated session stats, token counts, model usage |
| `~/.claude/history.jsonl` | Your slash command history and prompt log |
| `~/.claude/projects/*/` | Raw session JSONL files for tool usage and file stats |

Everything stays on your machine.

### Performance

Results are cached at `~/.claude/wrapped-cache.json`. After the first run, subsequent runs are instant. The cache auto-invalidates whenever you use Claude Code.

| Scenario | Speed |
|:---------|:------|
| First run (no cache) | ~0.1s – 2s depending on session count |
| Cached run | < 0.1s |

<br/>

## Your Developer Archetype

At the end of every wrapped, you get a personality read based on how you actually code:

| Archetype | Trigger |
|:----------|:--------|
| 🏃 **The Marathon Runner** | Sessions lasting 3+ hours |
| 🤖 **The Automator** | Heavy Bash tool usage |
| 🏗️ **The Builder** | High Edit + Write ratio |
| 🦉 **The Night Owl** | Peak coding after 10pm |
| 🌅 **The Early Bird** | Peak coding before 8am |
| 🔄 **The Refactorer** | Edit far outweighs Write |
| 📖 **The Novelist** | Long average prompt length |
| 🎯 **The Minimalist** | Short, punchy prompts |
| 🗺️ **The Explorer** | Heavy Glob + Grep usage |
| ⚡ **The Sprinter** | Many short sessions |
| 👑 **The Delegator** | Heavy Agent tool usage |
| 🌟 **The All-Rounder** | Balanced across everything |

<br/>

## Requirements

- [Claude Code](https://claude.ai/claude-code) installed and used at least once
- Python 3.8+
- A terminal with ANSI color support (virtually all modern terminals)

<br/>

## Platform Notes

- **macOS / Linux** — runs directly in your terminal.
- **Windows** — launches in a new `cmd` window so the interactive slideshow works correctly.

<br/>

## License

MIT — same as the original. See [LICENSE](LICENSE). Original copyright © 2026 Nathan DeMoss.

---

<div align="center">

If this was useful, give a star — and don't forget to ⭐ the **[original repo by @natedemoss](https://github.com/natedemoss/Claude-Code-Wrapped-Skill)**.

</div>
