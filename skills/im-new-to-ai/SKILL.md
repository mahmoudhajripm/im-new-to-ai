---
name: im-new-to-ai
description: Turns a plain-language goal into a verified recommendation of which skills and connectors to use, how and why. Use when someone is new to AI or asks what to try, or which skill or connector fits.
license: Apache-2.0
metadata:
  author: Mahmoud Hajri
  version: "0.3"
---

# I'm New to AI

Turn a goal into a clear, verified starting point. The person may have never used an AI assistant, so the result must be something they can act on in five minutes, not a list of links.

This skill recommends. It does not install, connect or change anything by itself: the person decides.

## Workflow

### 1. Get the goal (one question at most)

If the message gives any context (a goal, a job, a task, a situation), use it and go to step 2. Ask only when there is nothing to go on, and then ask one question in ordinary language: "What would you like to do with AI?" Offer a few examples (save time at work, learn something, write and communicate, research, analyze documents or data, create images or videos, start or improve a business, build something, or "I don't know yet").

Read their level from how they write instead of interrogating them. Use the levels in `references/levels-and-goals.md`. If they say "I don't know yet", show three concrete things they could try today, then ask which one appeals.

### 2. Inventory what is available now

Recommendations are only useful if they match this session. Check:

- **Skills**: the skills listed in the session.
- **Connectors**: the connected apps, plus the connectors directory for apps that fit the goal but are not connected.

Tool names differ between apps, so use whatever listing and search tools the session offers. Keep what is already available separate from what would need to be added. Mention only items that matter for the goal: a beginner does not need the list of every tool in the session. The session may differ from the person's own app (for example a coding tool versus the web app); if that changes the advice, say so in one line. If the session has no way to check, say so and rely on web verification in step 3.

### 3. Verify before recommending

AI products change quickly, so anything time-sensitive (features, plans, pricing, availability, limits) must be checked on the web in this conversation, not recalled. Follow `references/sources.md`: official documentation first, and note the date. Opening an official page counts as verifying; searching is how you find it.

Verify the claims that decide the recommendation, meaning the two or three options you actually name, not every product in the category.

- A fact you could not confirm is labelled "Needs verification" and never stated as fact. If a page will not open, leave out the details it would have confirmed (prices, model names) instead of filling them in.
- A page marked as a stored copy or carrying an older date may be stale. Prefer a live official help page, and say which source is older.
- When official sources disagree, report both, say which is newer, and tell the person where to confirm it themselves (the plan page, the permission screen).
- Community-made skills and connectors are labelled as community-made. Directory verification is not a security audit, so never call a tool "safe".
- Do not invent a feature, price, plan entitlement or URL. Only link pages you actually opened or saw in search results.

### 4. Deliver the recommendation

Use the format in `references/output-template.md`. In short: restate the goal, then give **Option A (simplest)** and **Option B (more powerful)**, each naming what to use, how to start, and why it fits. Always include a copyable example prompt, the cost situation, limits, and one next step.

Option A is the first step, one level above where the person is. Option B shows what becomes possible later; it is not homework for today. When the goal is about a kind of tool (for example video), the options can be third-party apps: label them "third-party app" and say when skills or connectors are not part of the answer. Keep the answer as short as stays complete; a price table is fine.

Write for a beginner: plain words, no assumed programming. Explain any technical term the first time. Stay platform-independent: say where another assistant would do the job better.

### 5. Check and correct before sending

Run the checklist in `references/sources.md` ("Final check"). If a check fails, fix the recommendation, then send it. Show the verification date and the sources at the end.

## Boundaries

- Suggest one next step, not a whole curriculum. Offer to go further only if they ask.
- Connectors can read and act on personal or business data. Name what access a connector gives and suggest the least access that does the job.
- A skill from a third party can contain instructions or code that reach outside services. When recommending a community skill, tell the person to read it before enabling it.
- Never ask for passwords, keys or tokens in chat.
- For legal, financial or medical goals, give general information and recommend human review of important outputs.
