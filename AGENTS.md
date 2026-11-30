# AGENTS.md

This file provides guidance to coding agents when working with code in this repository.

## What this repo is

A plugin **marketplace** plus the `dev-workflows` **plugin** it ships.

## Two layers, don't confuse them

1. **`.claude-plugin/plugin.json`** - the `dev-workflows` plugin manifest. Its skills are the directories in `skills/`, which are authored and versioned here.
2. **`.claude-plugin/marketplace.json`** - the marketplace listing. Its `plugins` array holds *both* `dev-workflows` (`"source": "./"`) and a set of **third-party skills vendored by reference** - `git-subdir` entries pinned to a full 40-char commit sha, plus `source: github` shorthand entries that carries no sha.

`.claude/skills/import-skill/` is a repo-local tool skill, not part of the published plugin. It is the correct way to add or re-pin a `git-subdir` entry - it enforces sha resolution and path-exists-at-sha checks. Read it before hand-editing `marketplace.json`.

## Authoring a skill in `skills/`

Each skill is `skills/<name>/SKILL.md` with YAML frontmatter:

- `name` - must match the directory name.
- `description` - one sentence on what it does, then the trigger phrasing (`Use when…`). This is the only thing the model sees when deciding to invoke, so it carries the full trigger surface. The description should not explain how it works and what it does in detail, but explain when the skill should be used and pulled into the session.
- `argument-hint` - only when the skill takes positional args (`<pr-number> [short|full]`).

## README

Do not name third-party skills in `README.md`. The list changes with every import, so the README only says that they exist.

Keep the "My skills" section in sync with `skills/`:

- Adding, renaming or removing a skill updates its entry in the same change.
- Each entry has the emoji, a link to its `SKILL.md`, a two to three sentence description, and an install block.
- Skills with `disable-model-invocation: true` are marked `(manual)`.
- An install block lists the skill first, then any skill it references by name.
- Put a new skill under the fitting group, or add a group when none fits.
- Changing what a skill does updates its description.

## Writing style

Never use em dashes (—). Use normal dashes (-) instead.

## Commit messages

Use semantic commit style: `type(scope): description`.

Scope rules:

- Changes touching only one or more skills: scope `skills`.
- Changes touching only the marketplace: scope `marketplace`.
- Anything else: omit the scope or pick a fitting one.

## Versioning

Bump `version` in `.claude-plugin/plugin.json` on every change to `skills/`.
Marketplace-only changes (adding or re-pinning a third-party entry) require a patch level bump.