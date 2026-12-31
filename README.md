# hstack

This is where I keep the skills I use with my coding agents. It's mostly stuff I do often enough that it helps to have the steps written down.

## Adding a skill

Add each skill in its own directory under `skills/`, with a `SKILL.md` that defines its name, description, and instructions.

To include a skill in the Claude Code plugin, add its directory path to the `skills` array in `.claude-plugin/plugin.json`. Use paths relative to the repository root, such as `./skills/my-skill`.
