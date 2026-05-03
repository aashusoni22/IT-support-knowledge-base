# Ticket documentation standards

A ticket isn't a chat log — it's a record. Treat every entry as if a stranger will read it tomorrow to pick up where you left off, because that's exactly what happens.

## The rule of three

Every ticket should answer three questions for the next person:

1. **What was the problem?**
2. **What was tried?**
3. **What was the outcome?**

If any of these are unclear, the ticket is incomplete.

## What good documentation looks like

### Bad

> "User couldn't log in. Reset password. Resolved."

What's wrong:
- Doesn't say which account, which system, or what error
- "Reset password" — by whom, where?
- "Resolved" — confirmed working by user, or just assumed?

### Good

> Issue: User unable to log in to corporate VPN (Cisco AnyConnect). Receiving "Authentication failed" after entering credentials. Started today around 10am after returning from PTO.
>
> Diagnosis: Confirmed user can log in to other corporate services (Outlook, SharePoint), so AD password is valid. Checked AnyConnect logs — user's account had been disabled in the VPN-Users security group during a quarterly access review while user was on PTO.
>
> Resolution: Re-added user (jdoe) to VPN-Users security group via AD Users and Computers. Asked user to wait 5 minutes for replication and retry. User confirmed VPN connected successfully at 10:42am.
>
> Preventive note: Added jdoe to the PTO-exempt review list to prevent recurrence.

What's good:
- Specific systems, error messages, timestamps
- Diagnostic reasoning visible
- Concrete actions taken
- Confirmation of resolution
- Forward-looking note for prevention

## Standard ticket structure

Use a consistent template for the resolution summary:

```
ISSUE:
[1–2 sentence description of what was reported]

DIAGNOSIS:
[What was investigated and what you found]

RESOLUTION:
[What was done, by whom, and where]

VERIFICATION:
[How you confirmed the fix worked — user confirmed at [time], or test result]

FOLLOW-UP / NOTES:
[Anything to watch for, related tickets, or KB updates needed]
```

## Updating a ticket during active work

For long-running tickets, log progress as you go. Each update should include:

- Timestamp (most systems do this automatically)
- What you tried
- What happened (success, failure, error message)
- What you'll try next
- Estimated next update time

Example interim update:

> 2024-03-15 14:30 — Reset user's local profile per [User Profile Corruption runbook](../windows/user-profile-corruption.md). Old profile renamed to `.old`, new profile created on next login. Currently waiting for user to test sign-in.
>
> Will follow up at 15:30 if no response.

## What to NEVER include in a ticket

- **Passwords** (even temporary ones)
- **Recovery keys** (BitLocker, FileVault, MFA seed phrases)
- **Credit card numbers** or other PII beyond what's necessary
- **Personal opinions about the user** ("user was difficult", "obvious user error")
- **Speculation as fact** — write "appears to be" or "suspected" if uncertain
- **Anything you wouldn't want shown in a security audit**

For sensitive data, reference an encrypted password manager or secure note system. Never paste secrets into a ticket body.

## Linking and references

Make tickets searchable later:

- **Reference KB articles** by URL or article number
- **Link related tickets** when an issue is recurring or part of a larger problem
- **Tag with relevant keywords** — error codes, software names, hardware models
- **Reference vendor case numbers** when escalated externally

If you build a workaround, link to the KB article (or create one) so the next agent doesn't reinvent it.

## Closure standards

A ticket is ready to close when:

- [ ] User has confirmed the issue is resolved (not just assumed)
- [ ] Resolution is documented with what was done
- [ ] Time tracked (if your system requires it)
- [ ] Categorized correctly for reporting
- [ ] KB article created or updated if this was a new pattern
- [ ] Asset records updated if hardware changed
- [ ] Any follow-up tickets created (e.g., for preventive work)

## Closing language

Use neutral, professional closing language:

> "Issue resolved. User confirmed [specific functionality] is working as expected. Closing this ticket. Please reopen or create a new ticket if the issue recurs."

Avoid:

- "Hopefully this works"
- "Let me know if you need anything else" (too open-ended for a closure)
- "Closing as no response" without showing you attempted contact

## When the user goes quiet

If you can't reach the user for confirmation:

- Document attempted contacts (date, method, response)
- Wait the standard period (typically 3–5 business days)
- Send a final notice: "I'll close this ticket on [date] if I don't hear back. Reply to keep it open, or create a new ticket anytime."
- Close with status "No response from user" — not "resolved"

This distinction matters for reporting accuracy.

## The audit lens

Imagine an auditor or your manager reading the ticket six months from now. They should be able to:

- Reconstruct what happened without contacting you
- Understand why specific actions were taken
- See that proper authorization was obtained for sensitive changes
- Verify that policies were followed

If your documentation passes this lens, it's good.

## Macros and saved replies

For common situations, build macros to ensure consistency:

- "Awaiting user confirmation" — sets the right status and sends a standard message
- "Escalating to Tier 2" — applies the right tags, fills in the standard escalation block
- "Resolved — please confirm" — standard resolution language

Macros reduce typing and ensure consistent quality. Keep them updated as standards evolve.

## Related guides

- [Incident intake checklist](./incident-intake.md)
- [Escalation criteria and matrix](./escalation.md)
- [SLA tracking standards](./sla-tracking.md)
