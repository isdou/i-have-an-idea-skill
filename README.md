# I Have an Idea

[![skills.sh](https://skills.sh/b/isdou/i-have-an-idea-skill)](https://skills.sh/isdou/i-have-an-idea-skill)

Turn an unfinished but important idea into one traceable, AI-friendly Markdown document—without treating a shaped idea as permission to implement it.

把用户尚未成熟但可能重要的想法接住，与用户共同发展，并保存为一份可追溯、AI 友好的 Markdown；想清楚不等于自动开工，作者始终保留最后启动权。

## What it does

- Preserves the user's raw intent before discussion changes it.
- Searches existing project documents before creating a new idea record.
- Helps develop the idea through focused questions, alternatives, tradeoffs, and assumptions.
- Maintains one living Markdown document with explicit history and status.
- Separates idea maturity from implementation authorization.
- Stops at a documented handoff after the author explicitly authorizes implementation.

The workflow is Chinese-first. Its trigger metadata also recognizes common English phrases such as `I have an idea` and `What if...`.

## Install

```bash
npx skills add isdou/i-have-an-idea-skill --skill i-have-an-idea
```

To target Codex explicitly:

```bash
npx skills add isdou/i-have-an-idea-skill --skill i-have-an-idea -a codex
```

## Try it

```text
/idea 我希望重要但还不成熟的产品想法也能被保存和继续发展。
```

```text
I have an idea for a workflow, but I do not want the agent to start building it yet.
```

The skill distinguishes idea exploration from clear bug fixes, mechanical edits, factual questions, and implementation of already-understood work.

## Published skill contents

```text
skills/i-have-an-idea/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── assets/
    └── idea-record-template.md
```

Project-specific design history is intentionally excluded from the published skill.

## License

MIT
