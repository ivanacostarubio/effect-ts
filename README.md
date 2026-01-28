# Effect TypeScript Skill for Claude Code

A Claude Code skill for working with [Effect](https://effect.website/), a powerful TypeScript library for building type-safe, composable programs.

## Installation

### Step 1: Install the Skill

**Personal Installation (Available Across All Projects)**

```bash
mkdir -p ~/.claude/skills
cp -r effect-ts ~/.claude/skills/
```

**Project Installation (Shared with Team)**

```bash
mkdir -p .claude/skills
cp -r effect-ts .claude/skills/
git add .claude/skills/effect-ts
git commit -m "Add Effect TypeScript skill for Claude Code"
```

### Step 2: Add CLAUDE.md to Your Project (IMPORTANT!)

The `CLAUDE.md` file tells Claude to **always use Effect for all TypeScript code**. Copy the template to your project root:

```bash
cp effect-ts/CLAUDE.md.template /path/to/your/project/CLAUDE.md
```

Then add the content of `CLAUDE.md.template` to your project's `CLAUDE.md` file (if it already exists).

**Without `CLAUDE.md`, Claude will only use Effect when you explicitly ask for it.**

## What's Included

| File | Description |
|------|-------------|
| `SKILL.md` | Main skill file with core concepts and quick reference |
| `CLAUDE.md.template` | **Copy to project root** - Enforces Effect for all TypeScript |
| `CORE.md` | Creating, running, and composing effects |
| `ERRORS.md` | Error handling patterns and strategies |
| `SERVICES.md` | Dependency injection with Services and Layers |
| `SCHEMA.md` | Data validation with Schema |
| `CONCURRENCY.md` | Fibers, queues, and concurrent patterns |
| `PATTERNS.md` | Common patterns and best practices |

## Usage

Once installed, Claude will automatically use this skill when you ask questions about Effect. For example:

- "How do I create an Effect that fetches data from an API?"
- "Show me how to use dependency injection in Effect"
- "How do I handle errors with Effect?"
- "Help me validate data using Effect Schema"
- "What's the best way to run concurrent tasks in Effect?"

## Effect Resources

- **Documentation**: https://effect.website/docs/getting-started/introduction/
- **API Reference**: https://tim-smart.github.io/effect-io-ai/
- **Discord**: https://discord.gg/effect-ts
- **GitHub**: https://github.com/Effect-TS/effect

## Skill Structure

```
effect-ts/
├── SKILL.md              # Main skill (required)
├── CLAUDE.md.template    # Copy to project root as CLAUDE.md
├── README.md             # This file
├── CORE.md               # Core Effect concepts
├── ERRORS.md             # Error handling
├── SERVICES.md           # Dependency injection
├── SCHEMA.md             # Schema validation
├── CONCURRENCY.md        # Concurrency patterns
└── PATTERNS.md           # Best practices
```

## How It Works

1. **CLAUDE.md** (project root) - Sets the rule: "All TypeScript must use Effect"
2. **SKILL.md** - Gets invoked when Claude writes TypeScript, provides Effect patterns
3. **Reference files** - Claude reads these as needed for detailed guidance

The combination ensures Claude uses Effect automatically without you having to ask.