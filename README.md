# Design Language Discovery

The problem is that Claude doesn't pay attention to you.

By attention, I don't mean it ignores your instructions. I mean it doesn't invest in discovering your *language*.

By language, I don't mean what you speak. I mean what you like and don't like. What makes you smile. What annoys you. What element are you? What song do you listen to? What's your happiest memory? What kind of things make you feel relaxed? All of these reveal tiny clues about our personalities.

Our personalities then inform our design. And design is not just visual — it's also in product choices. Rumi's humor. Its insistence on asking the teacher first what she thought of the lesson. Its insistence on using voice. All of these are my preferences. They're all design.

Give this file to your Claude. It's ~32 questions — kind of like [the 36 questions game](https://en.wikipedia.org/wiki/36_questions). At the end of the interview, it creates a new skill and agent — something that understands your design preferences and (hopefully) improves everything it builds for you.

---

## How it works

The interview has 4 phases:

1. **Who are you?** — Element, season, scent, music, material, animal. Personality discovery. Nothing about design.
2. **What moves you?** — Stories about beautiful spaces, craft you admired, childhood beauty, tiny delights.
3. **How do you see the world?** — Useful vs. beautiful? Simple vs. rich? Order vs. surprise?
4. **Visual preferences** — Interactive HTML pages open in your browser. You click what feels right. It comes straight back to Claude.

The AI maps your personality answers to design decisions using research-backed translation tables — crossmodal correspondences (scent → color), material → surface quality, music energy → animation timing. You never need to know anything about design.

## What it creates

After the interview, the protocol automatically generates:

- **`.claude/agents/designer.md`** — Your design identity (personality, philosophy, visual preferences)
- **`.claude/skills/design-language/SKILL.md`** — Concrete CSS tokens, component rules, anti-patterns
- **Stop hook** for continuous preference learning across sessions
- **`CLAUDE.md` update** — References the new agent and skill

Then it deletes itself. Your design language lives in `.claude/` from then on.

## Quick start

```bash
curl -O https://raw.githubusercontent.com/hyasin270/design-language-discovery/main/Design_Language_Discovery.md
```

Then in Claude Code:
```
Read Design_Language_Discovery.md
```

The interview starts automatically.

## The click-to-respond thing

For the visual questions (Phase 4), Claude opens interactive HTML pages in your browser. You see actual color palettes, fonts, layouts, shapes — and you just click the one that feels right. A tiny localhost server catches your click and sends it back to Claude. No copy-pasting, no describing what you see.

Works on macOS, Linux, and Windows. Falls back to text if no browser is available.

## Requirements

- [Claude Code](https://claude.ai/claude-code) (CLI or VS Code extension)
- Python 3 (for the visual aid server — standard library only)
- A browser (for visual aids — optional, has text fallback)

## License

MIT
