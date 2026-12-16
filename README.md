# 🧰 Skills

The [agent skills](https://agentskills.io) I use, kept in one place and shared across my machines.

## 📦 Install

Needs Node.js 22.20 or later. `-g` installs for your user, so the skills work in every project.

```sh
npx skills add pippinmole/skills -g
```

To install just one, add `--skill <name>`.

## 🔄 Update

```sh
npx skills update -g
```

This updates the skills you already have. To pick up ones newly added to this repo, run the install command again.

## 🗂️ What's inside

| Skill | What it does | Source |
| --- | --- | --- |
| 📐 [isometric-technical-drawing](skills/isometric-technical-drawing/SKILL.md) | Draws technical subjects as isometric SVG line art | [Smintfy/skills](https://github.com/Smintfy/skills/tree/main/skills/isometric-technical-drawing) |

## ➕ Add a skill

1. Put it in `skills/<name>/`, with a `SKILL.md` inside.
2. Add a row to the table above, linking the source if it came from someone else.
3. Commit and push, then run the install command on each machine.

Skills from other repos are copies, so upstream changes only arrive when they're copied in again.
