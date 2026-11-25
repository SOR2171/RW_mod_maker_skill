# RW Mod Maker Skill

**Rusted Warfare 1.15+ Modding Agent Skill**

![Rusted Warfare](https://img.shields.io/badge/Rusted_Warfare-1.15%2B-3B82F6?style=flat)
![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-10B981?style=flat)

[zh](./README.md) | en

---

An **Agent Skill** for AI coding agents (Claude Code, Cursor, Codex, Antigravity, etc.) focused on creating, editing, debugging, and looking up **Rusted Warfare 1.15+ INI mods**.

It covers mod loading and `.rwmod` packaging rules, `mod-info.txt` metadata schema, recommended project structure, the four-tier variable system (compile-time macros, `@memory` scalars/arrays, cross-unit reads & messaging, and custom resources), assembly-style Action chains with frame-timing semantics, plus full 1.15 INI and constant reference tables with line-indexed TOCs for on-demand lookup.

## Installation

### Install via Skills CLI (Recommended)

Install directly into your local AI coding agents using the [`skills`](https://skills.sh/) CLI:

```bash
npx skills add SOR2171/RW_mod_maker_skill
```

Common options:

- Global non-interactive install: `npx skills add SOR2171/RW_mod_maker_skill -g -y`
- List available skills in this repository: `npx skills add SOR2171/RW_mod_maker_skill --list`

### Manual Installation

Clone or symlink this repository into your agent's skills directory, or register its parent directory in your agent's skill configuration.

## What's Included

- **[SKILL.md](./SKILL.md)**: Main skill instructions (written in Chinese with exact English INI keys/identifiers) covering mod fundamentals, `mod-info.txt` schema, recommended mod layout, variable/memory/cross-unit APIs, assembly-style Action chains & frame timing, RW 1.15 gotchas & patterns, development workflow, and a 6-point pre-delivery audit checklist.
- **[references/rw-1.15-ini-reference.md](./references/rw-1.15-ini-reference.md)**: Complete RW 1.15 INI section key dictionary, `spawnUnits`/`spawnProjectiles` parameters, and `LogicBoolean` reference (23 sections, 96 Markdown tables, line-range TOC).
- **[references/rw-1.15-constants.md](./references/rw-1.15-constants.md)**: Complete RW 1.15 constants & built-in assets reference (`movementType`, `displayType`, `autoTriggerOnEvent`, waypoints, `setUnitStats` fields, decal `layer`, `aiUse`, built-in sounds/images/sprite frames, and vanilla unit IDs).

## Repository Structure

```text
RW_mod_maker_skill/
├── README.md                          # Chinese README (default)
├── README_en.md                       # English README
├── SKILL.md                           # Main skill document
├── references/
│   ├── rw-1.15-ini-reference.md       # Complete RW 1.15 INI & LogicBoolean reference
│   └── rw-1.15-constants.md           # Complete RW 1.15 constants & built-in assets reference
└── scripts/                           # Helper scripts directory
```
