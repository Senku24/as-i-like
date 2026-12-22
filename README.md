# As I Like

An agent skill for a plan-first, design-led way of building and maintaining software, by Nixon Paul.

## What it does

The agent follows three gates:

1. **Plan first.** Research, write `plan.md`, and wait for your approval.
2. **Design before code.** Anything with a user interface needs design sign-off.
3. **Test before pushing.** No success claims without evidence.

It also keeps project context on disk (`AGENTS.md`, `toolkit.md`, `design.md`, and a `CONTEXT.md` in each project-owned folder) so another agent can pick up where the last one stopped.

This is a deliberately thorough process. Even a small bug fix gets a short plan that you approve.

## Install

Any supported agent, through the [skills CLI](https://skills.sh):

```bash
npx skills add Senku24/as-i-like
```

GitHub CLI:

```bash
gh skill install Senku24/as-i-like as-i-like
```

Gemini CLI:

```bash
gemini extensions install https://github.com/Senku24/as-i-like
```

## Use

Include **"set up as I like"** anywhere in your prompt:

> Set up as I like: a habit tracker for iOS.

The skill is opt-in: use that phrase or call the skill by name. Ordinary requests do not trigger it.

## Contents

| Path | Purpose |
|---|---|
| `skills/as-i-like/SKILL.md` | The workflow |
| `skills/as-i-like/references/project-documents.md` | Templates for the project documents |
| `skills/as-i-like/agents/openai.yaml` | Display metadata for OpenAI hosts |
| `skills/as-i-like/assets/icon.svg` | Icon |
| `LICENSE` | MIT |
