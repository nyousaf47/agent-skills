# agent-skills

Skills I write for AI coding agents, in the open
[Agent Skills](https://agentskills.io/specification) format. Each skill is one
folder with a `SKILL.md` that the agent follows and a `README.md` that explains
it.

## Skills

| Skill | What it does |
|---|---|
| [new-python-project](new-python-project/) | Sets up a new Python project with uv, ruff, pytest, a Makefile, VS Code settings and agent rules |
| [new-spec](new-spec/) | Starts a feature, fix or chore with an intent, a spec and a plan, each approved by a human before any code |

## How each skill is built

```
skill-name/
├── SKILL.md      # Required: frontmatter (name, description, license,
│                 # compatibility, metadata) + the steps the agent follows
├── README.md     # What it does, files, install, use, requirements
└── assets/       # Templates and files the skill copies, if any
```

- **Follows the spec:** `name` matches the folder name; `SKILL.md` stays short,
  with longer material in separate files.
- **Clear trigger:** the `description` says what the skill does and when to use
  it, so the agent picks it up from a plain request.
- **Human in charge:** a skill never commits, pushes or handles secrets. It
  hands back the command and the human runs it.
- **Tested on real projects** before it is added here.
- **Versioned** in `metadata.version`.

## Install a skill

Copy the skill's folder, keeping its name, into your project:

| Tool | Path | Call it by name |
|---|---|---|
| Claude Code | `.claude/skills/<skill-name>/` | `/<skill-name>` |
| OpenAI Codex | `.agents/skills/<skill-name>/` | `$<skill-name>`, or pick it from `/skills` |

The agent also runs a skill on its own when a request matches its description.

## Validate

```bash
skills-ref validate ./<skill-name>
```

Docs: [Agent Skills specification](https://agentskills.io/specification),
[Claude Code skills](https://code.claude.com/docs/en/skills).

## License

[MIT](LICENSE)
