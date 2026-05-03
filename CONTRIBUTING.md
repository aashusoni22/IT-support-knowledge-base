# Contributing to the knowledge base

This knowledge base is structured to be living documentation. As new issues come up at work, or as I learn better approaches, articles get updated.

## When to add a new article

- A new recurring issue type (3+ tickets in a month)
- A workaround that took significant effort to discover
- A vendor-specific quirk that isn't well-documented elsewhere

## When to update an existing article

- New error code or symptom variation discovered
- A resolution step that no longer works (OS update changed behavior)
- Better diagnostic approach found

## Article structure

Every article should follow the standard template:

- **Symptom** — what the user reports (in their words)
- **Likely causes** — ranked from most to least common
- **Resolution steps** — numbered, tier-tagged ([T1], [T2], [ENG])
- **Escalation criteria** — when to hand off
- **Preventive notes** — how to avoid the issue recurring
- **Related guides** — cross-references

## Style notes

- Write for the agent on call at 2 AM, not for someone studying for a cert
- Commands should be copy-pasteable and tested before being added
- Avoid vendor cheerleading — describe what works, not what marketing says
- When recommending a tool or step, say *why* it works, not just *what* to do
