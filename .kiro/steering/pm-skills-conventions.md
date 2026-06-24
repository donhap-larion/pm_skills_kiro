# PM Skills Marketplace — Authoring & Operations Guide

This repository is a marketplace of 9 independent plugins (skills + commands) for AI coding assistants. Follow these rules when creating or modifying any plugin content.

## Architecture

- **Skills = nouns/concepts.** Domain knowledge auto-loaded when a topic matches. One folder per skill under `pm-{name}/skills/{skill-name}/SKILL.md`.
- **Commands = verbs.** User-triggered workflows that chain skills. One file per command under `pm-{name}/commands/{command-name}.md`.
- **No cross-plugin references.** Commands may suggest follow-ups in natural language only — never hard-reference another plugin's command or skill. Intra-plugin `Uses` references are fine.

## Skill Authoring

### Frontmatter (required)

```yaml
---
name: skill-name
description: "Concise sentence including trigger phrases. Use when [context]."
---
```

- `name` **must match the directory name** exactly.
- `description` should include trigger phrases (e.g., "Use when exploring a lean canvas") so auto-loading fires at the right time.
- Keep frontmatter lean — it's always loaded. Put depth in the body (progressive disclosure).

### Body structure

1. `# Skill Title` — top-level heading
2. `## Metadata` — Name, Description, Triggers list
3. `## Instructions` — what Claude should do (reference `$ARGUMENTS` only in commands, not skills)
4. Domain-specific sections as needed
5. `## Notes` — usage caveats
6. `### Further Reading` (optional) — links to Product Compass articles. **Neutral tone only** — no CTAs, no "subscribe", no "check out". Just the article title and URL. Tag video courses with `(video course)`.

### Sizing

- Aim for 200–3000 words in the body (excluding frontmatter).
- If over 3000 words, consider splitting into multiple skills or using references.

## Command Authoring

### Frontmatter (required)

```yaml
---
description: Short actionable sentence describing what the command does
argument-hint: "<placeholder describing expected input>"
---
```

### Body structure

1. `# /command-name -- Display Title`
2. Brief intro paragraph
3. `## Invocation` — 2-3 example usages in a code block
4. `## Workflow` — numbered steps (Step 1, Step 2, …) with what Claude should ask/do
5. `## Notes` — constraints, recommendations

### Referencing skills

When a command uses a skill from the same plugin, bold it: `Apply the **skill-name** skill`. Never reference skills from other plugins.

## Operational Checklist

After making changes, always:

1. **Run the validator**: `python3 validate_plugins.py` from repo root.
2. **Sync counts** if skills/commands were added or removed:
   - Update `README.md` skill/command counts.
   - Update `marketplace.json` description with new totals.
3. **Sync descriptions** if changed:
   - A `plugin.json` description change → apply same edit to `README.md`.
4. **Bump versions** — all manifests stay in sync:
   - `marketplace.json` version
   - All 9 `pm-{name}/.claude-plugin/plugin.json` version fields
   - Current version baseline: keep them identical (no independent versioning).

## File Locations

| File | Purpose |
|------|---------|
| `.claude-plugin/marketplace.json` | Root manifest listing all 9 plugins |
| `pm-{name}/.claude-plugin/plugin.json` | Per-plugin manifest (name, version, description, author, keywords) |
| `pm-{name}/skills/{skill}/SKILL.md` | Skill definition |
| `pm-{name}/commands/{command}.md` | Command definition |
| `pm-{name}/README.md` | Per-plugin docs (GitHub-facing) |
| `validate_plugins.py` | Validator script |

## Naming Conventions

- Plugin directories: `pm-{name}` (kebab-case, prefixed with `pm-`)
- Skill directories: `{skill-name}` (kebab-case, must match frontmatter `name`)
- Command files: `{command-name}.md` (kebab-case)
- Versions: semver `x.y.z` format

## What the Validator Checks

- `plugin.json` required fields, name matches directory, semver format, author object, keywords array
- Skill frontmatter: `name` and `description` present, name matches directory
- Command frontmatter: `description` present, `argument-hint` recommended
- README presence and expected sections (overview, install, skill, command)
- Intra-plugin cross-references resolve to existing skills
