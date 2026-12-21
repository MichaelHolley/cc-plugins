# Claude Code Plugins

Personal Claude Code marketplace - skills, MCPs, and agents for shipping code faster.

Supported in any harness with marketplace like Claude-Code, oh-my-pi, ...

This repo holds two things:

- **My own skills** in [skills/](skills/), also published as the `dev-workflows` plugin.
- **Third-party skills** that the marketplace lists by reference, pinned to a commit.

## Install options

### Skills install

Gets only my own skills from [skills/](skills/). Install all of them:

```sh
npx skills add michaelholley/cc-plugins/skills
```

or selected skills with:

```sh
npx skills add michaelholley/cc-plugins/skills --skill='the-skill-name'
```

Every skill below also has its own install command.

### Claude Marketplace install

Gets the same skills as the `dev-workflows` plugin. It also lists the third-party skills, which you can install one by one.

Add the marketplace, then install the plugins you want:

```sh
/plugin marketplace add MichaelHolley/cc-plugins
/plugin install dev-workflows@michaelholley
```

Browse everything the marketplace offers with `/plugin`.

## My skills

Skills marked **manual** never trigger on their own. You call them by name, for example `/huh`. All others are also picked up by the agent when your request matches.

### Delivering changes

From a scoped change to a merged PR. Each skill works on its own, and `ship-pr` hands off to `file-pr`.

#### 🚢 [`/ship-pr`](skills/ship-pr/SKILL.md)

> The full cycle for a feature, bugfix or change request: captures intent, branches, plans with a subagent, implements with tests, validates, and files the PR. Every step has a gate that must hold before the next one starts.

<details>
<summary>Install this skill</summary>

> ```bash
> npx skills add michaelholley/cc-plugins/skills --skill ship-pr file-pr
> ```
>
> The first name is the skill itself, `file-pr` is the skill it uses to open the PR.

</details>

#### 📦 [`/ship-it`](skills/ship-it/SKILL.md)

> Implements a scoped change and commits it locally, without a PR. Drafts a spec, grills you on open decisions, builds with tests, runs validation until green and confirms before committing. The lighter sibling of `ship-pr`.

<details>
<summary>Install this skill</summary>

> ```bash
> npx skills add michaelholley/cc-plugins/skills --skill ship-it
> ```

</details>

#### 📬 [`/file-pr`](skills/file-pr/SKILL.md)

> Turns already-committed work into a concise pull request. Checks for an existing PR, finds the base, writes a title that follows the repo's history and a body that explains why and flags where the change diverged from the plan or issue. Runs without confirmation by default; pass `draft` to be asked before it updates, picks a base, or opens the PR.

<details>
<summary>Install this skill</summary>

> ```bash
> npx skills add michaelholley/cc-plugins/skills --skill file-pr
> ```

</details>

#### 🪜 [`/stack-prs`](skills/stack-prs/SKILL.md) (manual)

> Splits one large set of changes into an ordered stack of small PRs. Maps dependencies, cuts along contexts instead of files, and presents the stack as a proposal. Branches are only cut after you approve.

<details>
<summary>Install this skill</summary>

> ```bash
> npx skills add michaelholley/cc-plugins/skills --skill stack-prs file-pr
> ```
>
> `file-pr` is the skill it uses to open each PR.

</details>

### Reviewing

#### 🔁 [`/review-loop`](skills/review-loop/SKILL.md) (manual)

> Reviews the current change with fresh-context subagents in a capped fix loop. Picks a tier from the risk of the change, gets lint, types and tests green first, has every finding verified by a second subagent, and stops once a round finds nothing new.

<details>
<summary>Install this skill</summary>

> ```bash
> npx skills add michaelholley/cc-plugins/skills --skill review-loop
> ```

</details>

#### 🎯 [`/matches-intent`](skills/matches-intent/SKILL.md)

> Checks whether a PR, branch or diff actually does what it was meant to do. Extracts the goal and acceptance criteria from an issue (including its comments and parent) or pasted spec, then reports what matches, what is missing and what diverges.

<details>
<summary>Install this skill</summary>

> ```bash
> npx skills add michaelholley/cc-plugins/skills --skill matches-intent
> ```

</details>

#### 🗂️ [`/triage-pr-feedback`](skills/triage-pr-feedback/SKILL.md)

> Groups and prioritizes all review feedback on a PR into one action list. Reads comments, reviews and threads, skips resolved ones, and ends with a recommendation. Report only, it never replies or edits. Takes a PR number and optionally `short`.

<details>
<summary>Install this skill</summary>

> ```bash
> npx skills add michaelholley/cc-plugins/skills --skill triage-pr-feedback
> ```

</details>

### Planning and issues

#### 🔥 [`/grill`](skills/grill/SKILL.md)

> Stress-tests a plan, design or decision by interviewing you. Models the plan as a tree of decisions and asks rounds of pickable questions, each with a recommended answer. Looks up facts itself instead of asking you.

<details>
<summary>Install this skill</summary>

> ```bash
> npx skills add michaelholley/cc-plugins/skills --skill grill
> ```

</details>

#### 🅿️ [`/park-task`](skills/park-task/SKILL.md)

> Captures an out-of-scope task as a GitHub issue sized for one PR, without touching your work in progress. Writes goal, paths, acceptance criteria and non-goals, and points to a plain issue when the task is too big.

<details>
<summary>Install this skill</summary>

> ```bash
> npx skills add michaelholley/cc-plugins/skills --skill park-task
> ```

</details>

#### ✍️ [`/rewrite-gh-issue`](skills/rewrite-gh-issue/SKILL.md)

> Rewrites an existing GitHub issue against the repo's issue template and codebase. Answers open questions from the repo first, interviews you on the rest, and only updates the issue after you confirm. Takes an issue number.

<details>
<summary>Install this skill</summary>

> ```bash
> npx skills add michaelholley/cc-plugins/skills --skill rewrite-gh-issue
> ```

</details>

### UI

#### 🎨 [`/ui-variants`](skills/ui-variants/SKILL.md)

> Turns one component request into three to five genuinely different variants, side by side, built in your stack with your existing tokens. You pick a winner and it gets wired in.

<details>
<summary>Install this skill</summary>

> ```bash
> npx skills add michaelholley/cc-plugins/skills --skill ui-variants
> ```

</details>

### Housekeeping

#### 🧹 [`/gone-cleanup`](skills/gone-cleanup/SKILL.md) (manual)

> Deletes local branches whose remote is gone, together with their leftover worktrees. Asks per branch, flags uncommitted changes, never forces, and confirms once more before deleting anything.

<details>
<summary>Install this skill</summary>

> ```bash
> npx skills add michaelholley/cc-plugins/skills --skill gone-cleanup
> ```

</details>

#### 🤔 [`/huh`](skills/huh/SKILL.md) (manual)

> For when the agent lost you. Makes it re-pitch its last message with context, in Simplified Technical English and the project's own terms.

<details>
<summary>Install this skill</summary>

> ```bash
> npx skills add michaelholley/cc-plugins/skills --skill huh
> ```

</details>

## Third-party skills

The marketplace also lists skills written by other people. They are not copied into this repo. Each one points to its original repo and is pinned to a full commit sha, so what you install is exactly what was reviewed, and re-pinning is a deliberate step.

They cover areas I use next to my own skills: planning and specs, handoffs, writing for agents, research, code review, and frontend design.

Install them one by one with `/plugin` after adding the marketplace. The full list with sources is in [marketplace.json](.claude-plugin/marketplace.json).
