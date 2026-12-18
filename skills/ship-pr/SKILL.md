---
name: ship-pr
description: The full implementation cycle of a new feature, bugfix or change-request. Use when the user wants a change delivered as a new branch including a Pull-Request.
---

# Ship PR

Take a change from intent to a pull request. Every step has a gate; do not cross it until the criterion holds.

## Workflow

### 1. Capture intent

Get what the user wants changed: a pasted description, a linked issue, or a PRD. Read the issue/plan if referenced, then explore the codebase for the relevant files and conventions. If scope is ambiguous, ask before guessing past a user-owned decision. **Done when** you can name the files to change and why.

### 2. Branch

The change lands on its own feature branch. Check where you are first: a named branch other than the default one (e.g. a worktree prepared) is already that branch - use it. Otherwise create a new branch, confirming the base with the user. **Done when** you are on a named feature branch dedicated to this change.

### 3. Plan

Spawn a subagent (the `Plan` agent) to produce an ordered implementation plan: steps, files touched, tests to add. Present it briefly, then proceed. **Done when** you have a plan naming every step and its files.

### 4. Implement

Build the plan, matching the surrounding code's style. Add or update tests covering the new behavior and its edge cases; if the repo has no test setup, propose the minimal one rather than skip silently. **Done when** every plan step is reflected in code and tests.

### 5. Validate

Detect and run the project's validation scripts; fix failures and re-run until green. Never claim green without running them.

- **package.json first**: run the relevant `scripts` when present - `typecheck`, `lint`, `test`, `build`.
- **Fallback**: if no package.json, use the ecosystem's equivalents.

**Done when** every validation script passes.

### 6. Ship

Commit, then invoke the `file-pr` skill with `auto` if available. Otherwise push the branch and open the PR (`gh pr create`); if the repo has a PR template fill it out and use it as the PR body. **Done when** the PR exists and its URL is reported.
