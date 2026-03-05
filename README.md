# Design Language Discovery

A self-executing interview protocol for [Claude Code](https://claude.ai/claude-code) that discovers someone's personal design language — and translates it into concrete design tokens, a designer agent, and a reusable skill.

## What it does

Most people have a design language but can't articulate it. This protocol discovers it through a 32-question conversational interview across 4 phases:

1. **Who are you?** — Personality discovery (element, season, scent, music, material, animal)
2. **What moves you?** — Stories about beauty, craft, and delight
3. **How do you see the world?** — Values and worldview
4. **Visual preferences** — Interactive click-to-respond HTML visual aids opened in the browser

The AI maps personality answers to design decisions using research-backed translation tables (crossmodal correspondences, material-to-surface mappings, etc.) — the person never needs to know anything about design.

## What it creates

After the interview, the protocol automatically generates:

- **`.claude/agents/designer.md`** — Your design identity (personality, philosophy, visual preferences)
- **`.claude/skills/design-language/SKILL.md`** — Concrete CSS tokens, component rules, anti-patterns
- **Stop hook** for continuous preference learning across sessions
- **`CLAUDE.md` update** — References the new agent and skill

Then it deletes itself.

## How to use

1. Copy `Design_Language_Discovery.md` into any Claude Code project
2. Open a Claude Code session and read the file — the interview begins automatically
3. Answer the questions (personality questions via chat, visual questions by clicking in your browser)
4. Claude synthesizes everything into your design language files
5. The Discovery file self-deletes — your design language now lives in `.claude/`

```bash
# Quick start
curl -O https://raw.githubusercontent.com/hyasin270/design-language-discovery/main/Design_Language_Discovery.md
# Then in Claude Code: "Read Design_Language_Discovery.md"
```

## Interactive visual aids

Phase 4 questions open interactive HTML pages in your browser. You click your choice, and it automatically sends back to Claude via a one-shot localhost HTTP server. No copy-pasting answers.

![Flow: Claude generates HTML → opens browser → you click → answer returns](https://img.shields.io/badge/click--to--respond-interactive-blue)

Works on macOS, Linux, and Windows. Falls back to text-based questions if no browser is available.

## The key insight

> **Discover the person, not their design preferences.**

People don't know their design language — that's the whole point. Instead of asking about fonts and colors, we ask what element they are, what scent feels like home, what beautiful space they remember. Then the AI translates personality into design.

## Requirements

- [Claude Code](https://claude.ai/claude-code) (CLI or VS Code extension)
- Python 3 (for the interactive visual aid server — standard library only)
- A browser (for visual aids — optional, has text fallback)

## License

MIT
