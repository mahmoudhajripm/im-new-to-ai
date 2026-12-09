# Sources and verification

## Source priority

1. Official documentation and help centers of the product being discussed.
2. The official repository of a community tool (README, license, recent activity).
3. Reputable independent coverage, only to corroborate, never as the only source for a price or feature.

Skip forums and SEO listicles unless a user asks what people say.

## Starting points for Claude

These pages were reviewed when the skill was written (2026-12-09). Open them again before relying on them: details change.

- Connectors overview and how to connect: https://support.claude.com/en/articles/11176164
- Connectors directory (verified vs community connectors): https://claude.com/docs/connectors/directory
- Agent Skills authoring best practices: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
- Agent Skills open format: https://agentskills.io/

Facts taken from those pages that shape this skill:

- The directory has verified and community connectors, and verification is not a security audit.
- Custom connectors reach services Anthropic has not verified, so only trusted organizations should be connected.
- Free users are limited to one custom connector (confirm current limits before quoting).
- On Team and Enterprise plans an owner enables connectors for the organization first.

For other assistants (ChatGPT, Gemini, Copilot, Perplexity, etc.), search for that vendor's official help center in the current conversation. Never guess a URL.

## Verification protocol

1. List the claims that can go stale: feature exists, who gets it (free or paid plan), price, limits, region, setup steps.
2. Search each distinct claim separately, official source first.
3. Record for each: claim, source URL, date checked. Use the format `Last verified: YYYY-MM-DD`.
4. If sources disagree, say so and prefer the most recent official page.
5. If nothing confirms it, write "Needs verification" next to it.

Availability labels to use when relevant: available to everyone, free plan, paid plan, limited rollout, region-dependent, experimental, discontinued.

## Final check

Before sending a recommendation, confirm each line:

- [ ] The goal is restated in the user's own terms.
- [ ] Every skill and connector named exists (seen in the session list or on an official page).
- [ ] Every price, plan or limit claim has a source and a date, or is marked "Needs verification".
- [ ] Community-made items are labelled; nothing is called safe or reliable without evidence.
- [ ] Option A is genuinely beginner-friendly and needs no programming.
- [ ] The data access of each connector is stated in plain words.
- [ ] The example prompt works if pasted as is.
- [ ] Only one next step is proposed.
