---
name: file-pr
description: File a concise pull request. Use when the user asks to file, open, or create a PR.
argument-hint: [draft]
---

# File PR

Turn already-committed work into a pull request. For taking a change from intent through implementation to a merged PR, that is `ship-pr`.

By default, never stop for confirmation: update an existing PR instead of asking, take the base you determined without confirming, and open the PR without showing it first.

When invoked with `draft`, treat it as a hint to check in with the user before acting: ask before updating an existing PR, confirm the base when it is not the repo default, and show the title and body for approval before opening the PR.

## Workflow

### 1. Check for an existing PR

Check whether the current branch already has a pull request open. If one does, update it and report its URL (with `draft`, ask first); create only when the branch has none. **Done when** you have confirmed the branch has no open PR, or have chosen to update the existing one.

### 2. Establish base and diff

Determine the base branch - the repo default unless the branch was cut from another, in which case use that one (with `draft`, confirm). Read the commits and changed files this branch carries on top of that base. **Done when** you can name every commit and every file the PR carries.

### 3. Write the title

PR titles land in history as commit messages, so match this repository's convention: read enough recent history to see the pattern, then copy the shape you find there. Within that shape, write one short human-readable line that says why the change matters - the effect on the user or the codebase, not a restatement of the diff.

The title must stay within GitHub's 256-character limit, and should be far shorter: aim for 72 characters or fewer. Count it before filing and shorten it if it is over. **Done when** the title follows the convention observed in history, reads as a reason rather than an inventory, and is within the limit.

### 4. Write the body

Structure the body with `##` subheadings so a reviewer can scan it, in this order:

- `## Problem` - in plain language a reviewer can follow without the diff: what was broken, missing, or in the way.
- `## Solution` - a line or two on how the change addresses it. When the work followed a plan or issue and the change departs from it (scope cut, added, or approach swapped), add a `### Divergence` subsection under it: a numbered list, one one-liner per departure that states what changed and why. Omit it when the change matches the plan or there was none.
- `## Verify` - how to verify it.
- `## Review` - a short note on whether the PR needs human review, judged by the amount of change, the seams it touches (interfaces, shared modules, boundaries between components), and overall size. Say which of those drive the call, or state plainly that you are confident no human review is required.

Keep the whole thing to what a reviewer needs - file-by-file inventory belongs in the diff, not the body. Link the issue it closes when there is one. If the repo has a pull request template, fill every section of it and apply this order and these subheadings inside whatever sections it provides. **Done when** the body is split under the subheadings above, leads with the problem, names any divergence from the plan or issue, and the review note states a clear call.

### 5. File it

Push the branch, setting its upstream explicitly if it has none. Open the pull request (with `draft`, show the title and body and confirm with the user first). **Done when** the PR exists and its URL is reported.
