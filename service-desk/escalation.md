# Escalation criteria and matrix

Escalation is not a sign of failure — it's a sign of good judgment. The goal is the right resolution at the right speed, not the cheapest resolution.

## When to escalate

Escalate when **any** of these are true:

- The issue exceeds your tier's authority (e.g., Tier 1 can't approve a license purchase)
- You've spent your time budget on the issue without progress (typical: 30 min for T1)
- The issue requires elevated access you don't have
- The issue affects multiple users or systems
- You suspect a security incident
- The user is a VIP and SLA pressure requires immediate senior attention
- You're outside your knowledge area and a specialist will solve it faster

## When NOT to escalate

Don't escalate just because:

- The user is frustrated (work the problem; manage the relationship)
- You're unsure of one specific step (look it up first)
- Someone else has solved this kind of thing before (if it's a documented runbook, work it)
- It feels complicated (try the standard troubleshooting first)

Premature escalation costs Tier 2 time and trains agents to bounce work upward.

## Tier definitions

| Tier | Scope | Typical resolution time |
|------|-------|------------------------|
| Tier 1 | First contact, scripted/documented issues, password resets, basic troubleshooting | 15–30 minutes |
| Tier 2 | Configuration changes, deeper troubleshooting, software/hardware diagnosis | 30 min – 4 hours |
| Tier 3 (Engineering) | System-level changes, infrastructure, vendor liaison, custom code | Variable, often >1 day |
| Vendor | Issues requiring vendor support contracts (Microsoft, Apple, Cisco, etc.) | Per vendor SLA |

## Escalation matrix

### Hardware

| Issue | Escalate to |
|-------|-------------|
| User-replaceable parts (mouse, keyboard, headset) | Resolve at T1 — issue replacement |
| Laptop hardware failure under warranty | T2 → vendor RMA |
| Server / infrastructure hardware | T3 (infra team) |
| Stolen / lost device | Security + asset management |

### Software

| Issue | Escalate to |
|-------|-------------|
| Standard app issue with documented runbook | Resolve at T1 |
| App requires admin install or licensing | T2 |
| App vendor support needed | T2 → open vendor ticket |
| Custom internal app bug | T2 → development team |

### Networking

| Issue | Escalate to |
|-------|-------------|
| Single user connectivity (Wi-Fi, VPN) | Resolve at T1/T2 |
| Multiple users on same network/site | T2 → network team |
| Suspected DNS server, switch, or firewall issue | T3 (network engineering) |
| ISP / WAN issue | T3 → ISP support |

### Identity & Access

| Issue | Escalate to |
|-------|-------------|
| Password reset (self-service available) | Direct user to self-service |
| Account unlock | T1 |
| Group membership change (standard) | T1 with manager approval |
| Sensitive group / admin access | T2 + change approval |
| Suspected account compromise | Security team — immediate |

### Security

| Issue | Escalate to |
|-------|-------------|
| Suspected phishing email | Security team |
| Malware detected | Security team — isolate device first |
| Suspected data breach | Security team + leadership |
| Unauthorized access | Security team — immediate |

## How to escalate well

A good escalation saves the next person 15 minutes. A bad one wastes 30.

### Include in every escalation

```
SUMMARY:
[One sentence: what's broken, who's affected, what's needed]

USER:
[Name, role, contact, location]

DEVICE/SYSTEM:
[Make, model, OS, hostname, IP if relevant]

ISSUE:
[Detailed description]

ERROR MESSAGES:
[Exact text or screenshots]

WHAT I'VE TRIED:
[Numbered list with results]
1. ...
2. ...
3. ...

CURRENT STATE:
[Is the user blocked? Working with workaround? Logged off?]

WHY ESCALATING:
[Specific reason — exceeds my access, scope, or expertise]

URGENCY:
[Per SLA / business impact]
```

### What NOT to write

- "User says it's not working" (too vague)
- "Tried everything, nothing works" (means you tried nothing in particular)
- "Please help" (escalations need direction, not pleas)

## Communicating escalation to the user

Be transparent without being apologetic.

> "This needs deeper investigation than I can do from my side, so I'm escalating it to our [team name]. They'll typically reach out within [timeframe]. I've documented everything we've discussed and tried so they can pick up immediately. You'll get an update from them or from me by [time]."

What this does:

- Sets expectation about time
- Tells the user the work continues, just with someone else
- Signals that progress was made (you didn't waste their time)
- Establishes when they should follow up

## After escalation

Your job isn't done when you escalate. Track:

- Did the next tier acknowledge?
- Did the user get an update by the promised time?
- What was the eventual resolution?

If the resolution was something T1 should have caught, capture it for next time. Knowledge base updates come from these moments.

## Related guides

- [Incident intake checklist](./incident-intake.md)
- [SLA tracking standards](./sla-tracking.md)
- [Ticket documentation standards](./ticket-documentation.md)
