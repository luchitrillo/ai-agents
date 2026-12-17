# AI Agents

## Introduction

AI agents and reusable prompts for miscellaneous tasks.

## Structure

- `agents/` — Agent definitions and behavioral instructions (`.md`).
- `prompts/` — Reusable prompt templates corresponding to tasks or agents (`.txt`).

```text
.
├── agents/
│   ├── agent folder 1
│   └── agent folder n
└── prompts/
    ├── prompt folder 1
    └── prompt folder n
```

## Current Agents

| Agent | Prompt | Purpose |
| :--- | :--- | :--- |
| `agent-readme-md` | `prompt-agent-readme-md.txt` | Generates a GitHub-flavored `README.md` from a codebase |
| `agent-readme-mdx` | `prompt-agent-readme-mdx.txt` | Generates an `README.mdx` file from a codebase |

## Scaling Convention

Keep adding new agents and prompts under the same structure so each capability stays modular as the repository grows:

- Add new agent instructions in `agents/folder/agent-<name>.agent.md`.
- Add matching prompt templates in `prompts/folder/prompt-<name>.txt`.