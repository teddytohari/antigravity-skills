# Installation and usage

## Recommended repository layout

Keep this repository as a source of truth for skills. Each skill should be a direct child of `.agents/skills/` and contain a `SKILL.md` file.

## Use in a workspace

1. Clone or otherwise make this repository available in the development environment.
2. Copy or sync the desired skill folder into the target project's `.agents/skills/<skill-name>/` directory, or open this repository as the agent workspace if that workflow is supported by your environment.
3. Confirm the resulting path ends in `.agents/skills/<skill-name>/SKILL.md`.
4. Reload the workspace or start a new agent session if the skill is not immediately detected.
5. Ask the agent to identify the skill and summarize its activation criteria as a smoke test.

## Android-only workflow

GitHub mobile can store and edit text files, but it is not a full local development environment. For ZIP-based skills:

1. Extract the ZIP with an Android archive manager.
2. Inspect the extracted folder and locate its `SKILL.md`.
3. Preserve all supporting directories such as `scripts/`, `references/`, and `assets/`.
4. Upload the extracted files to the matching skill folder in this repository using GitHub's web interface or a Git client for Android.
5. Do not upload the ZIP itself as a skill file. A ZIP archive is not the same as an installed skill directory.

If uploading a folder is inconvenient on mobile, use Termux with Git or a desktop Git client to clone, copy, and push the folder.

## Important notes

- A GitHub repository does not automatically install its contents into every Antigravity workspace.
- The exact connection or remote-workspace workflow depends on the Antigravity environment and its supported integrations.
- A skill is not complete merely because a folder exists; it needs a valid `SKILL.md` and any required support files.
- Keep third-party license and attribution notices with imported skills.
