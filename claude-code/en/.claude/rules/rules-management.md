---
globs: .cursor/rules/**
---

# Cursor rule management

## Placement

- **Base rules** (needed in every conversation: AI behavior, safety, git, language, response format) — in the main `.cursorrules` file.
- **Domain rules** (for specific file types, tools, formats) — in `.cursor/rules/*.mdc` with appropriate globs.
- Do **not** place rules in `rules/*.md` — Cursor does not load them automatically.

## File naming

- Kebab-case: `technical-documents.mdc`, `video-editing.mdc`.
- The name reflects the rule’s purpose.

## Frontmatter

Each `.mdc` file starts with YAML frontmatter. When creating a new rule — open and use the template `.cursor/rules/FRONTMATTER_of_rules_TEMPLATE.md`.

## Rule registry

All rules are registered in `.cursor/rules/RULES_REGISTRY.md`. When creating, changing, or deleting a rule — update the registry:

- **On create** — fill the "Creation date" and "Last updated" columns (same values, with time; format: "10 March 2026, 14:30").
- **On change** — update the "Last updated" column (with time).
- **On delete** — remove the row from the registry.

## Choosing activation type

- **`alwaysApply: true`** — only if the rule is needed in EVERY conversation. Test: "If the user asks 'what is 2+2?' — is this rule needed in context?" If not — use globs.
- **`globs`** — preferred for domain rules. Specify concrete file patterns.
- **`description` without globs** — for rules hard to tie to files; Cursor loads them by semantic relevance.

## One rule = one goal

If a rule mixes unrelated topics — split into separate files with their own globs.

## Size control

A good target for one rule is up to 50 lines. This is not a hard limit, but a rule that fits in ~50 lines is usually focused and easy to read.

If a rule exceeds ~500 lines — ask the user: "Rule [name] has [N] lines. Whether to split it or shorten it is your decision. Show how that could be done?" The user decides.

## No duplication

Each rule exists in one place. If you find a duplicate — merge into one file, remove from other locations, leave a short pointer.

## Separate rules from other artifacts

- **Rule** — conditional prescription for classes of situations: "if [situation] — then do [X] and not [Y]". Stored in `.cursor/rules/*.mdc`.
- **Skill** — expertise package for a specific task, loaded on demand. Stored in `.cursor/skills/name/SKILL.md` (project) or `~/.cursor/skills/name/SKILL.md` (global).
- **Command** — ready-made prompt invoked via `/name`. Stored in `.cursor/commands/name.md`.
- **Analytical document / case write-up** — in `technical/` or a topic folder, not in `.cursor/rules/`.

## Process for changing rules

**Rule**: New rules and changes to existing ones are NOT inserted directly into the main section of the file.

### Algorithm

1. **When adding a new rule or changing an existing one**:
   - Append the rule text to the **end of the relevant file** (`.cursorrules` or `.mdc`), under `## After last sync`
   - If that section is missing — create it at the end of the file
   - Add an entry to `.cursor/rules/rules_changelog.md` (format — see below)

2. Moving text from the buffer into the corpus is done by the pipeline after the owner's reply "yes" to the `--show` output. This step does not set a manual move of a paragraph from the buffer into the main section.
   - A fragment is applied by `apply-sync-markers.py`. The marker scheme is in `workflows/meta-update.md` and in `scripts/apply-sync-markers_spec.md`. Do not copy the marker scheme into this file (record of 25 November 2026).
   - A whole file: the marker is an HTML comment with the word sync, an identifier, and the type file; the body is in `data/file-sync/<ID>/`, the composition and order are in `data/rules-layout.json` (record of 26 November 2026, 13:30, option B).
   - An old `.mdc` in `~/Cursor/.cursor/rules/`, other than the deploy allow-list, is removed by the cleanup script `cleanup-cycle.py` at the end of the cycle. The script was written and accepted on 27 November 2026.

### Entry format for rules_changelog.md

```
### [NEW / CHANGE] Rule title

- **File**: file-name.mdc / .cursorrules
- **Date**: YYYY-MM-DD
- **Why it was added**: ...
- **What it affects**: ...
- **Outcome**: ...
- **For specifics — processes and conditions**: ...
- **Status**: awaiting sync / synced YYYY-MM-DD
```

Fill changelog fields so they can be copied into pipeline META without inventing extra wording. Fields `category` and `scope` are not required yet when a rule first appears.

## Validation before saving a rule

- File name is kebab-case, extension `.mdc`
- Frontmatter includes `description`, `globs`, or `alwaysApply`
- `alwaysApply: true` is justified ("2+2" test)
- Globs are not too broad (not `**/*`)
- Content is conditional prescriptions, not workflows
- No duplication with other rules
- If > 500 lines — propose splitting to the user
- Rule is listed in `RULES_REGISTRY.md` with "Creation date" and "Last updated" filled (date + time)
- `.cursorrules` includes a `## [Rule name] [MANDATORY]` section with a pointer line to the `.mdc` file
- For new format rules where glob may not fire in agent mode (including `**/*.odp`), `.cursorrules` includes a separate "explicit read trigger" block under `## After last sync`
