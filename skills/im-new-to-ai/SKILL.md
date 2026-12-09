---
name: im-new-to-ai
description: Guides someone from a plain-language goal ("I want to save time at work", "I want to make videos", "I'm new to AI") to a verified recommendation of which Claude skills and connectors to use, how to use them, and why, with a simple option and a more powerful option. Use this whenever the user says they are new to AI, asks what they can do with AI, what to try, which skill, connector or tool fits a goal, or how to get started, even if they never say "skill" or "connector".
---

# I'm New to AI

Turn a goal into a clear, verified starting point. The person may have never used an AI assistant, so the result must be something they can act on in five minutes, not a list of links.

This skill recommends. It does not install, connect or change anything by itself: the person decides.

## Workflow

### 1. Get the goal (one question at most)

If the user already stated a goal, skip to step 2. Otherwise ask one question in ordinary language: "What would you like to do with AI?" Offer a few examples (save time at work, learn something, write and communicate, research, analyze documents or data, create images or videos, start or improve a business, build something, or "I don't know yet").

Read their level from how they write instead of interrogating them. Use the levels in `references/levels-and-goals.md`. If they say "I don't know yet", show three concrete things they could try today, then ask which one appeals.

### 2. Inventory what is available now

Recommendations are only useful if they match this session. Check:

- **Skills**: the skills listed in the session; use ListSkills or SearchSkills when available.
- **Connectors**: the connected apps; use ListConnectors when available, and SearchMcpRegistry for apps that fit the goal but are not connected.

Keep what is already available separate from what would need to be added. If a tool for this check does not exist in the session, say so and rely on web verification in step 3.

### 3. Verify before recommending

AI products change quickly, so anything time-sensitive (features, plans, pricing, availability, limits) must be checked on the web in this conversation, not recalled. Follow `references/sources.md`: official documentation first, one search per distinct claim, and note the date.

- A fact you could not confirm is labelled "Needs verification" and never stated as fact.
- Community-made skills and connectors are labelled as community-made. Directory verification is not a security audit, so never call a tool "safe".
- Do not invent a feature, price, plan entitlement or URL. Only link pages you actually opened or saw in search results.

### 4. Deliver the recommendation

Use the format in `references/output-template.md`. In short: restate the goal, then give **Option A (simplest)** and **Option B (more powerful)**, each naming the skills and connectors to use, how to start, and why it fits. Always include a copyable example prompt, the cost situation, limits, and one next step.

Write for a beginner: plain words, no assumed programming. Explain any technical term the first time. Stay platform-independent: say where another assistant would do the job better.

### 5. Check and correct before sending

Run the checklist in `references/sources.md` ("Final check"). If a check fails, fix the recommendation, then send it. Show the verification date and the sources at the end.

## Boundaries

- Suggest one next step, not a whole curriculum. Offer to go further only if they ask.
- Connectors can read and act on personal or business data. Name what access a connector gives and suggest the least access that does the job.
- Never ask for passwords, keys or tokens in chat.
- For legal, financial or medical goals, give general information and recommend human review of important outputs.
