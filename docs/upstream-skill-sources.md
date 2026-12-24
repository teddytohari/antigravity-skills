# Curated upstream Agent Skill sources

These are evaluated sources, not proof that their skills have already been imported. Import selected skill folders into .agents/skills/<skill-name>/, preserving dependencies and licenses.

| Source | Best use | Import guidance | Status |
|---|---|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) | Agent Skills format, official examples, skill-authoring patterns | Select individual directories under skills/; preserve notices and each license | Candidate source |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | Frontend, React, web development workflows | Inspect skills/ and package-specific instructions; import only compatible skill directories | Candidate source |
| [obra/superpowers](https://github.com/obra/superpowers) | Software engineering workflow: planning, debugging, testing, code review | Prefer its Antigravity-compatible integration/skill layout; inspect plugin instructions and dependencies before copying | Candidate source |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | Research, content, business and productivity skill ideas | Curated collection; inspect each folder's SKILL.md, dependencies, license and Claude-specific assumptions before adapting | Candidate source |

## Import policy

1. Audit the upstream repository and pin the exact commit SHA used.
2. Select skills relevant to this workspace; do not bulk-copy blindly.
3. Preserve full skill folders and required sibling assets.
4. Preserve LICENSE, NOTICE, and attribution.
5. Check whether each skill is compatible with Google Antigravity's Agent Skills format.
6. Add imported skills to docs/skill-catalog.md with source, license, revision, and validation status.
7. Re-run validation after each import.

## Important distinction

A source repository being linked in this document does not install its skills. A skill becomes part of this repository only after its files have been imported. Runtime availability in Antigravity must then be confirmed in a workspace that has loaded this repository.
