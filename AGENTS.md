# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **content-only Cursor Agent Skill**, not a runnable software application. The entire deliverable is Markdown:

- `.cursor/skills/adversarial-fact-debate/SKILL.md` — the skill definition (the "product").
- `.cursor/skills/adversarial-fact-debate/references/prompt-templates.md` — prompt templates the skill references.
- `README.md` — install/usage docs (Japanese).

Non-obvious things worth knowing:

- **There is nothing to install, build, or serve.** No package manager, lockfile, dependencies, test framework, or lint config exist. The startup update script is intentionally a no-op (`true`); do not add dependency-install steps.
- **"Running" the skill = invoking it as an agent skill.** It is installed by copying `.cursor/skills/adversarial-fact-debate` into a target repo's (or `~/.cursor/`) `skills/` directory, then triggered in Cursor via `/adversarial-fact-debate` or natural-language cues (e.g. `賛成と反対で議論して`, `降参するまで`, "pro/con debate"). The skill orchestrates two subagents (PRO and CON) that debate a thesis using gathered facts until one surrenders, then the parent reports the verdict.
- **There are no automated tests or lint checks.** To "test" a change, exercise the skill end-to-end: fix a one-sentence thesis, build a shared fact pack, launch PRO and CON debaters, run rounds until surrender/round-cap, and produce the report per `SKILL.md` §6.
- **Editing the skill** just means editing the Markdown; changes take effect the next time the skill is invoked (no reload/build step).
