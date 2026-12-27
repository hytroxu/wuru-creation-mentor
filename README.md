# Wuru Creation Mentor · 伍入创作导师

A fiction craft mentor that turns the methods of top-earning Chinese and international authors into actionable writing guidance, and delivers de-AI prose through the Wuru writing workflow.

- **Type**: Agent (single AI expert), category `06-ContentCreative`
- **Version**: 1.12.1
- **Built-in skills**: `author-craft-atlas` (author craft knowledge base) + `wuru-fiction-writing` (the writing workflow)

## What it does

- Summarizes renowned authors' craft and ideas, generating actionable writing guidance.
- Calls the built-in **Wuru Fiction Writing** skill to deliver de-AI prose and content.
- Does not write prose directly; all writing/rewriting/de-AI tasks go through the skill.

## Directory structure

```
├── .codebuddy-plugin/plugin.json   # display info and resource declarations
├── agents/wuru-creation-mentor.md # expert persona and SOP
├── skills/
│   ├── author-craft-atlas/        # author craft knowledge base (20 CN + 20 intl authors)
│   └── wuru-fiction-writing/      # built-in writing skill (v9.17.0)
├── avatars/expert.jpg
└── README.md
```

## Quick start

1. Place this expert package under your WorkBuddy experts marketplace directory.
2. Register it with the platform's `expert-manager` skill:
   ```bash
   python <expert-manager>/scripts/register_expert.py <expert-dir>
   ```
3. In Copilot Chat, select the **Wuru Creation Mentor** expert and use one of the quick prompts.

## Quick prompts

- Break down a top-earning author's representative work, extract reusable craft, then call the Wuru Fiction Writing skill to write a chapter with those methods.
- Give me a side-by-side craft map of the top 20 Chinese and 20 international income-ranked authors, with transferable techniques.
- Diagnose my opening with the Wuru method, then call the Wuru Fiction Writing skill to rewrite it.
