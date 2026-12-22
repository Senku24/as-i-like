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

Claude Code:

```bash
git clone https://github.com/Senku24/as-i-like.git ~/.claude/skills/as-i-like
```

Codex:

```bash
git clone https://github.com/Senku24/as-i-like.git ~/.agents/skills/as-i-like
```

## Use

Include **"set up as I like"** anywhere in your prompt:

> Set up as I like: a habit tracker for iOS.

The skill is opt-in: use that phrase or call the skill by name. Ordinary requests do not trigger it.

## Contents

| Path | Purpose |
|---|---|
| `SKILL.md` | The workflow |
| `references/project-documents.md` | Templates for the project documents |
| `agents/openai.yaml` | Display metadata for OpenAI hosts |
| `assets/icon.svg` | Icon |
| `LICENSE` | MIT |
