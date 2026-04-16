# ICE Framework — Claude Code Plugin

A Claude Code plugin packaging the ICE planning framework: a structured dialogue system that surfaces requirements, enforces critical review, and produces documented blueprints before implementation begins.

## Skills

| Skill | Purpose |
|-------|---------|
| `/ice-framework:ice` | Full ICE planning session — Intent, Constraints, Expectations — with blueprint output |
| `/ice-framework:q` | Clarifying questions before starting work |
| `/ice-framework:challenge` | Challenge assumptions from hostile positions |
| `/ice-framework:verify` | Sceptical review of AI output before accepting |

## Why ICE?

Most poor AI results stem from vague inputs, not AI limitations. The ICE framework front-loads the thinking that should happen before work begins:

- **Intent** — What are we actually trying to achieve, and why?
- **Constraints** — What limits exist? What can we not do?
- **Expectations** — How will we verify success?

The `/challenge` and `/verify` skills form an anti-sycophancy chain around `/ice`, ensuring the plan is stress-tested before building and the output is reviewed critically after.

## Install

```
/plugin marketplace add markturner/ice-framework
/plugin install ice-framework@ice-framework
```

Or install directly from the official Anthropic marketplace (pending submission):

```
/plugin install ice-framework@claude-plugins-official
```

## Usage

Run before starting any complex or ambiguous task:

```
/ice-framework:q        ← Start here to clarify requirements
/ice-framework:challenge ← Challenge your approach
/ice-framework:ice       ← Full planning session with blueprint
/ice-framework:verify    ← Review AI output before accepting
```

### Recommended workflow

```
/q or /challenge  →  /ice (blueprint)  →  build  →  /verify
```

## When to use ICE

ICE adds value for:
- Complex, ambiguous tasks
- Multi-step implementations
- Tasks where requirements might evolve
- Anything where getting it wrong would be costly

ICE is overkill for:
- Simple, well-defined tasks
- Quick fixes with obvious solutions

## Licence

MIT
