# my-skills

Personal skills for Claude, packaged as a plugin marketplace.

## Skills

- **explain-3d** (`/explain-3d <topic>`): researches a hard topic across several sources, resolves or lays out disagreements between them, and builds an interactive explainer page with 3D models, charts, sliders and a quiz.

## Install

- **Claude app (claude.ai / desktop):** Settings → Plugins → Add → Add marketplace → `utka235/my-skills`, then install **explain-3d**.
- **Claude Code:**

      /plugin install explain-3d --marketplace utka235/my-skills

- **Claude Code sessions on this repository** load the skill automatically from `.claude/skills/explain-3d` (a link to `plugins/explain-3d/skills/explain-3d`).

## Layout

    .claude-plugin/marketplace.json       marketplace catalog
    plugins/explain-3d/                   the plugin
      .claude-plugin/plugin.json
      skills/explain-3d/SKILL.md          the skill itself (edit here)
