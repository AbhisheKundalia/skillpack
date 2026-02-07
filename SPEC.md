# SkillPack Universal Skill Format

## Overview

A universal skill is a self-contained capability that can be exported to any AI agent platform.

## Directory Structure

```
skill-name/
├── skill.yaml          # Metadata + config
├── README.md           # Human documentation
├── prompt.md           # Core instructions
├── examples/           # Usage examples
│   └── example-1.md
├── tools/              # Tool definitions (if any)
│   └── tool-name.yaml
└── exports/            # Auto-generated platform exports
    ├── claude/
    ├── cursor/
    ├── chatgpt/
    ├── gemini/
    └── copilot/
```

## skill.yaml Schema

```yaml
name: web-search
version: 1.0.0
description: Search the web and summarize results
author: skillpack
license: MIT
tags:
  - search
  - research
  - web

# What the skill does
capabilities:
  - Search the web for information
  - Summarize search results
  - Cite sources

# Required tools/APIs
requirements:
  - type: api
    name: brave-search
    optional: true
  - type: tool
    name: web-fetch
    optional: false

# Platform compatibility
platforms:
  claude: full
  cursor: full
  chatgpt: partial  # no web access without plugin
  gemini: full
  copilot: partial

# Pricing (for marketplace)
pricing:
  type: free  # free | paid | freemium
  price: 0
```

## prompt.md Structure

```markdown
# [Skill Name]

## Purpose
[One-line description of what this skill does]

## When to Use
[Conditions that trigger this skill]

## Instructions
[Step-by-step instructions for the AI]

## Examples
[Input/output examples]

## Constraints
[What NOT to do]
```

## Platform Export Formats

### Claude (OpenClaw/Claude Code)
```
SKILL.md + scripts/
```

### Cursor
```
.cursorrules (in repo root)
```

### ChatGPT
```
Custom GPT instructions + Actions (OpenAPI schema)
```

### Gemini
```
Gem instructions + Extensions
```

### Copilot
```
.github/copilot-instructions.md
```

### Windsurf
```
.windsurfrules
```

## Skill Categories

1. **Research & Search**
   - Web search, academic search, news search

2. **Writing & Content**
   - Blog posts, emails, social media, documentation

3. **Coding & Development**
   - Code review, debugging, testing, documentation

4. **Data & Analysis**
   - Data processing, visualization, reporting

5. **Productivity**
   - Email management, calendar, tasks, notes

6. **Communication**
   - Slack, Discord, Twitter, LinkedIn

7. **Business**
   - Sales, marketing, customer support

8. **Creative**
   - Image generation, design, brainstorming

## Quality Standards

Every skill must:
- [ ] Have clear, tested instructions
- [ ] Include at least 2 examples
- [ ] Work on at least 3 platforms
- [ ] Have proper error handling guidance
- [ ] Be self-contained (no hidden dependencies)
