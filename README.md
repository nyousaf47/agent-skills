# agent-skills

Skills I write for AI coding agents, in the
[Agent Skills](https://code.claude.com/docs/en/skills) format: one folder per
skill, with a `SKILL.md` that the agent follows.

## Skills

| Skill | What it does |
|---|---|
| [new-python-project](new-python-project/SKILL.md) | Sets up a new Python project with uv, ruff, pytest, VS Code settings, agent rules and a spec-driven workflow. Python is pinned to a tested version; libraries are the newest at setup |

## Use a skill

Copy the skill's folder into your project. The agent runs it on its own when
a request matches the skill's description, or you can call it by name.

| Tool | Copy the folder into | Call it by name |
|---|---|---|
| Claude Code | `.claude/skills/` | `/new-python-project` |
| OpenAI Codex | `.agents/skills/` | `$new-python-project`, or pick it from `/skills` |

Docs: [Claude Code skills](https://code.claude.com/docs/en/skills),
[Agent Skills standard](https://agentskills.io/).

## License

[MIT](LICENSE)
