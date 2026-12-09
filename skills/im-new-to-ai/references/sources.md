# Sources and verification

## Contents

- Source priority
- Starting points for Claude
- Facts checked on 2026-12-09
- Conflicts between sources
- Verification protocol
- Final check

## Source priority

1. Official documentation and help centers of the product being discussed.
2. The official repository of a community tool (README, license, recent activity).
3. Reputable independent coverage, only to corroborate, never as the only source for a price or feature.

Skip forums and SEO listicles unless a user asks what people say.

## Starting points for Claude

Open these again before relying on them: details change.

- Use skills in Claude (plans, upload steps): https://support.claude.com/en/articles/12512180-use-skills-in-claude
- Skills in Claude Code (folders): https://code.claude.com/docs/en/skills
- Connectors: https://support.claude.com/en/articles/11176164-use-connectors
- Connectors directory: https://claude.com/docs/connectors/directory
- Skill authoring rules: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
- Agent Skills open format: https://agentskills.io/specification
- Prompting basics: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/be-clear-and-direct

For other assistants (ChatGPT, Gemini, Copilot, Perplexity, etc.), search for that vendor's official help center in the current conversation. Never guess a URL.

## Facts checked on 2026-12-09

Skills
- Skills are offered on Free, Pro, Max, Ultra, Team and Enterprise plans, and need code execution enabled. Users add their own in Customize > Skills.
- To add a custom skill in Claude: Customize > Skills > "+" > "Create skill" > "Upload a skill", then upload a ZIP of the skill folder. The folder name must match the skill name.
- Custom uploaded skills are private to the account until shared.
- Claude.ai limits skill descriptions to 200 characters (the open specification allows 1024).
- Claude Code reads personal skills from `~/.claude/skills/<skill-name>/SKILL.md`.
- Skill rules: name up to 64 characters, lowercase letters, numbers and hyphens; description required; body under 500 lines; references one level deep.

Connectors
- The directory has verified and community connectors. Verification is not a security audit.
- Custom connectors are available on Free, Pro, Max, Ultra, Team and Enterprise; Free is limited to one custom connector. Anthropic has not verified custom connectors, so connect only trusted servers and review permissions.
- On Team and Enterprise an Owner enables a connector first; each member still signs in individually. On Team, members without permission see a Request button.
- Connectors are added from Customize > Connectors, or from the "+" menu in a chat.
- Claude can suggest connectors during a conversation; this can be turned off with the Connector search toggle in Settings > Capabilities.

Gmail and Google Calendar connectors (help center page marked "Updated this week", no exact date)
- Gmail: search and read emails, draft, send, reply, forward, manage labels and threads. Calendar: view events, create, update and delete events, find availability, respond to invitations.
- Plans: described as available for all users on Claude and Claude Desktop; on Team and Enterprise an Owner enables them first.
- Claude acts with the connected account's own permissions. Outside Auto mode it asks for approval before each send, reply or forward; in Auto mode these can run without asking and the automated check can miss risky actions. The page does not say whether calendar changes need approval.
- Older stored copies of the claude.com connector pages (dated 2026-10-20) describe these connectors as read-only and limit them to Pro, Max, Team and Enterprise. Treat those copies as outdated and prefer the help center.

Prompting
- Official guidance: give context, be specific about what you want, and use examples. A useful test: show the prompt to a colleague with no context; if they are confused, the assistant likely will be too.

Note on freshness: the connectors directory page was served from a stored copy dated 2026-10-31. Re-check it when precision matters.

## Conflicts between sources

Rule: a live official help page beats a stored copy or a page with an older date. Say which one you preferred. If neither is clearly newer, report both and send the person to the plan page or the permission screen.

Microsoft 365 (Outlook) connector: not verified yet. Search for its official help page; do not guess the URL.

Adding connectors on phones: one help article says it is not possible to add connectors on iOS or Android, another says installing on mobile is in beta and that desktop and web remain the main path. Until clarified, tell beginners to add connectors on the web or desktop app, and label mobile as "Needs verification".

## Verification protocol

1. List the claims that can go stale and decide the recommendation: feature exists, who gets it (free or paid plan), price, limits, region, setup steps. Limit this to the options you will name.
2. Find an official source for each claim (search, then open the page). Facts listed above as checked today do not need a second look unless the person's question depends on a detail they do not cover.
3. Record for each: claim, source URL, date checked. Use the format `Last verified: YYYY-MM-DD`.
4. If sources disagree, say so and prefer the most recent official page; if it stays unclear, write "Needs verification".
5. If nothing confirms it, write "Needs verification" next to it.

Availability labels to use when relevant: available to everyone, free plan, paid plan, limited rollout, region-dependent, experimental, discontinued.

## Final check

Before sending a recommendation, confirm each line:

- [ ] The goal is restated in the user's own terms.
- [ ] Every skill and connector named exists (seen in the session list or on an official page). For community items, "exists" is all you know: say you have not reviewed them.
- [ ] Every price, plan or limit claim has a source and a date, or is marked "Needs verification".
- [ ] Community-made items are labelled; nothing is called safe or reliable without evidence.
- [ ] Option A is genuinely beginner-friendly and needs no programming.
- [ ] The data access of each connector is stated in plain words.
- [ ] The example prompt works if pasted as is.
- [ ] Only one next step is proposed.
