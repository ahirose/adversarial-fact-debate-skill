# adversarial-fact-debate

Cursor Agent Skill: 賛成／反対の二エージェントに最新事実で議論させ、どちらかが降参するまで往復し、結果と経緯を報告する。

## Install

このリポジトリを clone したうえで、次のいずれか:

```bash
# プロジェクトに入れる
cp -R .cursor/skills/adversarial-fact-debate <your-repo>/.cursor/skills/

# または個人グローバル
cp -R .cursor/skills/adversarial-fact-debate ~/.cursor/skills/
```

Cursor で `/adversarial-fact-debate`、または「賛成と反対で議論して」「降参するまで」などで発火。

## Layout

```text
.cursor/skills/adversarial-fact-debate/
├── SKILL.md
└── references/
    └── prompt-templates.md
```
