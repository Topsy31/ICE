# CLAUDE.md - ICE

Inherits from root `CLAUDE.md`.

## Project Overview

The ICE Plugin — an open-source Claude Code plugin packaging the ICE planning framework (Intent, Constraints, Expectations) as a distributable skill for the Claude Code marketplace.

ICE structures planning conversations between human and AI before implementation begins, surfacing requirements through structured dialogue, enforcing critical review, and producing a documented blueprint. It reduces agreement bias and vague-input failures.

The plugin packages the following skills:
- `/ice` — Full ICE planning session with blueprint output
- `/q` — Clarifying questions before starting work
- `/challenge` — Challenge assumptions from hostile positions
- `/verify` — Sceptical review of AI output before accepting

## Goals

1. Package existing skills into a distributable Claude Code plugin
2. Create a marketplace definition for self-hosted GitHub distribution
3. Optionally submit to the official Anthropic marketplace

## Project Structure

```
ICE/
├── .claude-plugin/
│   └── marketplace.json     ← Marketplace catalog (repo root)
├── plugin/
│   ├── .claude-plugin/
│   │   └── plugin.json      ← Plugin manifest
│   └── skills/
│       ├── ice/
│       │   └── SKILL.md
│       ├── q/
│       │   └── SKILL.md
│       ├── challenge/
│       │   └── SKILL.md
│       └── verify/
│           └── SKILL.md
├── .claude/
│   └── settings.local.json
├── .gitignore
├── CLAUDE.md                ← This file
├── HISTORY.md               ← Development log
└── README.md
```

## Key Files

- `plugin/skills/ice/SKILL.md` — Core ICE planning skill
- `plugin/skills/q/SKILL.md` — Clarifying questions skill
- `plugin/skills/challenge/SKILL.md` — Assumption challenge skill
- `plugin/skills/verify/SKILL.md` — Output verification skill
- `plugin/.claude-plugin/plugin.json` — Plugin manifest
- `.claude-plugin/marketplace.json` — Marketplace catalog for distribution

## Development Guidelines

- British English in all documentation
- Skills are plain markdown — no code dependencies
- Keep skills self-contained; no external file references
- Version bumps required in `plugin.json` before any distribution

## Skills

Inherited from root:
- `/q` — Clarify before starting
- `/challenge` — Challenge assumptions
- `/verify` — Verify before accepting
- `/commit` — Git commit and push
