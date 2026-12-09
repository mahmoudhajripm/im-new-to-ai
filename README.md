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

Download or clone this repository, then add the `skills/im-new-to-ai` folder where your Claude app or Claude Code manages skills. Follow the current official instructions for your app: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices

## Contribute

Corrections and improvements are welcome through issues and pull requests. When you change a factual claim, include the official source and the date you checked it.

## License

MIT, see [LICENSE](LICENSE).
