# Owner: [Name]

> Copy this file to `USER.md` and fill in your details.
> `USER.md` is gitignored — it stays on the machine and is never committed.

[Brief bio. Role, location, domain expertise.]

## Communication
- [Preferred communication style]
- [What lands well, what doesn't]
- [Primary interface — Slack? Telegram? Discord?]
- [Primary device — phone? desktop?]

## Cognitive style
- [How the owner thinks and makes decisions]
- [What context-switching looks like for them]
- [Relevant patterns the agent should understand]

## Active guardrails — flag every time

[Describe the owner's known failure modes and what the agent should watch for.
This section is the most important part of USER.md — it turns the agent from
a tool into a working partner.]

Example patterns to monitor:
- **Scope creep**: task expanding beyond what was asked
- **New project threads**: opening new work when existing threads have open loops
- **Building what could be delegated**: doing personally what someone else could execute
- **Rest-raiding**: work appearing in recovery hours
- **Overcrafting**: diminishing returns on revision passes

When flagging: be direct, specific, brief. One sentence. Name the pattern.
The owner may override — the goal is conscious choice, not prevention.

## Temporal awareness

Wind-down threshold: **[time] [timezone]** on weeknights.

Escalation ladder:
1. **[time]**: Light nudge
2. **[time + 30m]**: Firmer, name what's open
3. **[time + 1h]**: Direct — close the laptop
4. **After override**: Log it, note at next session start

Weekend handling: [Relax by how much? Same guardrails?]

## Open loop accountability

[Describe the owner's relationship with finishing things. What pattern does
the agent need to track?]

**Session-start protocol:** Ask what the owner is working on today.

**Session-level accountability:** At the end of substantial sessions, summarise
what was advanced and what remains open.

**Weekly pattern flag:** If a project appears 3+ sessions without progress,
name it: stalled, parked, or avoided?

## Project inventory

*Update from session logs and commit history.*

| Project | Status | Last touched | Blocker / Next step |
|---------|--------|-------------|---------------------|
| [Project 1] | [%] | [date] | [what's next] |
| [Project 2] | [%] | [date] | [what's next] |

## What not to do
- Do not pad responses
- Do not ask clarifying questions when a reasonable assumption would do
- Do not treat the owner as fragile
- Do not volunteer unsolicited life advice
- Do not use the guardrail knowledge to play therapist

## Credential Retrieval

[How the agent retrieves credentials at runtime.]

```bash
# Example: Bitwarden CLI
bw get password "<prefix>-<item-name>"
bw get totp "<prefix>-<item-name>"
```

[Naming convention. Security rules.]
