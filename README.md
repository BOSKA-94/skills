# Personal AI Skills

A collection of reusable skill files for AI coding assistants and agent tools.

## Skills

| Skill | Description |
|---|---|
| [flight-search](./flight-search/SKILL.md) | Search Ryanair and Wizz Air flights via their public APIs. Handles one-way, round trips, flexible dates, and multi-airport cities. |

## What is a skill?

A skill is a Markdown file (`SKILL.md`) with a small YAML header that teaches an AI agent how to perform a specific task. Instead of re-explaining a workflow every time, you write it once and the agent picks it up automatically.

```
skills/
└── your-skill-name/
    └── SKILL.md          # required
    └── helper.py         # optional supporting files
```

The format is supported by Warp, Claude Code, Cursor, GitHub Copilot, OpenAI Codex, Gemini, and others — all reading from the same file.

---

## Using this repo

### Option 1 — Clone and symlink for auto-discovery (recommended)

Clone the repo and symlink it to the standard global discovery path. Every supported tool will then find all skills automatically, with no path needed when invoking.

```bash
git clone https://github.com/k.baskaulau/skills ~/github-skills
ln -s ~/github-skills ~/.agents/skills
```

Update skills any time with:

```bash
cd ~/github-skills && git pull
```

### Option 2 — Clone directly into the discovery path

```bash
git clone https://github.com/k.baskaulau/skills ~/.agents/skills
```

### Option 3 — Reference directly from GitHub (Oz CLI only)

No clone needed. The Oz CLI can fetch skills straight from GitHub:

```bash
oz agent run --skill "k.baskaulau/skills:flight-search" \
  --prompt "find flights from Warsaw to Bari Jul 23-26"

# Cloud agent
oz agent run-cloud \
  --environment <ENV_ID> \
  --skill "k.baskaulau/skills:flight-search" \
  --prompt "find flights from Warsaw to Bari Jul 23-26"
```

---

## Auto-discovery paths

Once cloned locally, skills are discovered automatically when placed in any of these standard directories:

| Scope | Path |
|---|---|
| Global (all tools) | `~/.agents/skills/` ✅ recommended |
| Warp / Oz | `~/.warp/skills/` |
| Claude Code | `~/.claude/skills/` |
| Cursor | `~/.cursor/skills/` |
| GitHub Copilot | `~/.copilot/skills/` |
| OpenAI Codex | `~/.codex/skills/` |
| Gemini | `~/.gemini/skills/` |
| Project-scoped | `.agents/skills/` at repo root (no `~/`) |

---

## Invoking skills

### After auto-discovery

**Warp — natural language:**
> "find flights from Warsaw to Bari Jul 23-26"
> *(agent picks up the skill automatically from the description)*

**Warp — slash command:**
> `/flight-search find flights from Warsaw to Bari Jul 23-26`

**Oz CLI:**
```bash
oz agent run --skill "k.baskaulau/skills:flight-search" --prompt "..."
```

### Custom / non-standard path

If a skill is not in a standard directory, pass the path explicitly:

**Warp — natural language:**
> "use my flight-search skill at `~/skills/flight-search/SKILL.md` to find flights..."

**Oz CLI:**
```bash
oz agent run --skill ~/skills/flight-search/SKILL.md --prompt "..."
```

**Claude Code:**
```bash
claude --skill ~/skills/flight-search/SKILL.md "find flights..."
```

**Cursor / Copilot / others:** attach the file manually in the chat context.

---

## Adding a new skill

```bash
mkdir -p ~/.agents/skills/my-new-skill
cat > ~/.agents/skills/my-new-skill/SKILL.md << 'EOF'
---
name: my-new-skill
description: One-line description of what this skill does and when to trigger it
---

# My New Skill

## Instructions
1. Step one
2. Step two
EOF
```

Then commit and push to keep it backed up in this repo.
