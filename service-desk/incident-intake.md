# Incident intake checklist

The first 60 seconds of a ticket determine whether the next 30 minutes are spent solving the problem or chasing missing information. This checklist standardizes intake.

## The five questions to answer before troubleshooting

Before touching anything technical, every ticket needs:

1. **Who** is affected — one user, a team, a site, everyone?
2. **What** is the impact — can't work at all, slow, intermittent, cosmetic?
3. **When** did it start — and what changed around that time?
4. **Where** is it happening — which device, which network, which app?
5. **How** is it reproducible — every time, sometimes, only after X?

If any of these are missing, ask before diving in.

## Standard intake template

Copy this into every ticket. Fill in what's known, ask for what's missing.

```
INCIDENT INTAKE
---
User name:
User email/contact:
Best contact method (and time):
User location/site:

Device type and model:
Operating system and version:
Asset tag (if applicable):

Issue description (in user's words):

Error messages (exact text or screenshot):

When did it start:
What was the user doing when it started:
Anything change recently (updates, software, hardware, role/team change):

Has it ever worked before? When was last known good:

Reproducible? (always / sometimes / once):
Steps to reproduce:

Impact (low / medium / high / critical):
Scope (one user / team / site / org-wide):
Workaround available? (yes/no — describe):

What user has already tried:
```

## Severity / priority quick guide

| Level | Description | Examples | Target response |
|-------|------------|---------|-----------------|
| Critical (P1) | Business-stopping, multiple users or revenue-impacting | Site-wide outage, payment system down, email down for all | 15 min |
| High (P2) | Major impact to one user or workgroup | VIP user can't access primary tools, single team unable to work | 1 hour |
| Medium (P3) | Single user, has workaround | Printer issue, slow performance with workaround | 4 hours |
| Low (P4) | Cosmetic or convenience | UI annoyance, "nice to have" requests, password complexity questions | 1 business day |

Adjust to match your organization's actual SLA matrix.

## Pre-resolution sanity checks

Before going deep, run through this list — it catches the simple stuff:

- [ ] Has the user restarted the device? (Yes, really.)
- [ ] Is the device on a network? (Cable plugged in, Wi-Fi connected.)
- [ ] Is the user logged in with the correct account?
- [ ] Is the affected service actually up? (Check status pages.)
- [ ] Is the user in the right physical location? (Some apps geo-restrict.)
- [ ] Is the user's account active and not locked?
- [ ] Are there any known incidents already affecting this service?

## What to capture during the call

While the user describes the issue, take notes on:

- **Verbatim error messages** — even small word changes change the diagnosis
- **Sequence** — exactly what happened in what order
- **User's emotional state** — informs how to communicate, doesn't change the technical work but affects priority
- **Workarounds being used** — sometimes a workaround tells you more than the problem description

## Setting expectations

After intake, summarize back to the user:

- What you understand the issue to be
- What you're going to try first
- How long it should take or when you'll update them
- How they'll know if you need more info

Example:

> "So I'm hearing your laptop is showing 'no network' since this morning, and you've already restarted. I'll start by checking your account permissions and the network status from my side. I'll have an update for you within 30 minutes. If I need anything else, I'll reach out by [Slack/email/phone]."

## Tickets that need a different intake path

Route these immediately rather than working them in normal queue:

- **Security incident** (suspected phishing, malware, credential compromise) → security team
- **Hardware damage** (broken laptop, stolen device) → asset management + manager notification
- **Account compromise** (suspicious login, unauthorized access) → security + immediate password reset
- **Data loss** (deleted files, drive corruption) → escalate before further action that could overwrite recovery data
- **Onboarding/offboarding** → standard provisioning workflow
- **VIP/executive user** → flagged queue with priority response

## Related guides

- [Escalation criteria and matrix](./escalation.md)
- [SLA tracking standards](./sla-tracking.md)
- [Ticket documentation standards](./ticket-documentation.md)
