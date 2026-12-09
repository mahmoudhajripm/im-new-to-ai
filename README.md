# I'm New to AI

A Claude skill that turns a plain-language goal into a verified starting point: **which skills and connectors to use, how to use them, and why**, with a simple option and a more powerful one.

It is for people who are new to AI, and for people who use AI but don't know what else it can do. No programming required.

## What it does

1. Asks what you want to do (one question, ordinary language).
2. Checks which skills and connectors are available in your session.
3. Verifies time-sensitive facts (features, plans, pricing) on official sources, with a `Last verified` date.
4. Gives you Option A (simple) and Option B (more powerful), a copyable prompt, costs, limits and one next step.
5. Runs a final checklist so nothing unverified is presented as fact.

It recommends only. It never installs or connects anything for you.

## Repository structure

```
skills/im-new-to-ai/
├── SKILL.md                      # the skill
└── references/
    ├── levels-and-goals.md       # 5 levels, goal-to-capability map
    ├── sources.md                # source priority, verification protocol, final check
    └── output-template.md        # format of the recommendation
```

## Install

**Claude (web and desktop):** zip the `im-new-to-ai` folder (the folder itself at the top of the ZIP), then go to Customize > Skills > "+" > Create skill > Upload a skill. Skills need code execution enabled. Official steps: https://support.claude.com/en/articles/12512180-use-skills-in-claude

**Claude Code:** copy the `im-new-to-ai` folder to `~/.claude/skills/`. Official docs: https://code.claude.com/docs/en/skills

Steps were checked on 2026-12-09; the apps change, so the official pages win if they differ.

## Contribute

Corrections and improvements are welcome through issues and pull requests. When you change a factual claim, include the official source and the date you checked it. Keep the `description` in `SKILL.md` at 200 characters or fewer, the limit for skills uploaded to Claude.ai.

## Author

**Mahmoud Hajri**, Senior Digital & AI Transformation Advisor (strategic communications, media innovation, AI adoption).

- LinkedIn: https://www.linkedin.com/in/mahmoud-hajri/
- GitHub: https://github.com/mahmoudhajripm
- Website: https://mahmoudhajripm.github.io

Questions, ideas or collaboration: open an issue on this repository or reach out through the links above.

## License

Apache License 2.0, see [LICENSE](LICENSE).
