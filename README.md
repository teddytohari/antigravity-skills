# Antigravity Skills

A curated, maintainable collection of Agent Skills for Google Antigravity and compatible coding agents.

## Repository layout

```text
.
├── .agents/
│   └── skills/
│       └── <skill-name>/
│           ├── SKILL.md
│           ├── scripts/       # optional
│           ├── references/    # optional
│           └── assets/        # optional
├── docs/
│   └── installation.md
├── templates/
│   └── SKILL.md
└── README.md
```

## Install a skill

1. Put each skill in its own direct child folder under `.agents/skills/`.
2. Ensure that folder contains a `SKILL.md` with valid YAML frontmatter and clear instructions.
3. Keep supporting files (scripts, references, assets) inside that skill's folder.
4. Open the repository as the workspace in your coding agent, or copy the `.agents/skills/` directory into the workspace where the agent looks for project skills.
5. Start a new agent session or reload the workspace, then ask the agent to list or use the skill.

> Important: A repository containing skills is not automatically installed into every Antigravity workspace just because it exists on GitHub. The repository must be cloned, connected as a workspace, or its skill folders copied into the appropriate workspace location.

## Add a new skill

Copy [templates/SKILL.md](templates/SKILL.md) into a new folder such as `.agents/skills/my-skill/SKILL.md`. Add only the supporting files that the skill actually needs.

## Skill collection areas

This repository is intended to hold skills for:
- UI/UX and product design
- Frontend, backend, and mobile engineering
- AI agents and automation
- Research and strategic intelligence
- Marketing and content
- Data analysis and productivity

These are collection themes, not preinstalled skills. Add real skill instructions before expecting an agent to use them.

## Quality and safety

- Preserve the original license and attribution when importing third-party skills.
- Review scripts before running them.
- Do not commit API keys, tokens, passwords, private data, or other secrets.
- Prefer small, focused skills with explicit inputs, outputs, constraints, and verification steps.

## License

The repository's collection license does not override licenses of imported third-party skills. Each imported skill retains its original license and attribution.
