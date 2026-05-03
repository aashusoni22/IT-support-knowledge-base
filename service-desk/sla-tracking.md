# SLA tracking standards

SLAs (Service Level Agreements) define how fast tickets must be acknowledged, updated, and resolved. They're the contract between IT and the business — and the metric most managers look at first.

## Common SLA components

| Metric | Definition |
|--------|-----------|
| Response time | Time from ticket creation to first agent response |
| Resolution time | Time from ticket creation to resolution |
| Update interval | How often the user gets a status update during active work |
| Mean Time to Repair (MTTR) | Average resolution time across all tickets |
| First Contact Resolution (FCR) | Tickets resolved during the first interaction |
| Customer Satisfaction (CSAT) | Post-resolution user-rated score |

## Sample SLA matrix

Adjust to your organization's actual contract. This is a typical structure:

| Priority | Response | Resolution | Update interval |
|----------|---------|------------|-----------------|
| Critical (P1) | 15 minutes | 4 hours | Every 30 minutes |
| High (P2) | 1 hour | 8 hours | Every 2 hours |
| Medium (P3) | 4 hours | 24 hours | Daily |
| Low (P4) | 1 business day | 5 business days | As needed |

## Business hours vs 24/7

Most SLAs operate on **business hours** unless the contract specifies 24/7. Confirm:

- Business hours definition (e.g., 8am–6pm local)
- Time zone (especially important for Canadian companies serving multiple regions)
- Holidays excluded from SLA clock
- Whether the SLA clock pauses when waiting on the user

## SLA pause / hold rules

The SLA clock typically pauses when:

- Waiting on the user for information or approval
- Waiting on a third-party vendor response
- Outside business hours (if applicable)
- The ticket is in a defined "on hold" state

The clock should NOT pause when:

- The agent is busy with other tickets
- The agent is on break or off-shift (unless coverage is documented)
- Waiting on internal team unless explicitly defined as a pause condition

## Tracking SLAs in real-time

### As an agent

Most ticketing systems (Zendesk, Jira Service Management, ServiceNow, Freshdesk) show:

- Time remaining on response SLA
- Time remaining on resolution SLA
- Visual indicator when nearing breach (often yellow/red)

Check the queue at the start of every shift, sorted by SLA risk, not by ticket age.

### Common SLA states

| State | What it means |
|-------|--------------|
| On track | Comfortable margin remaining |
| At risk | Less than 25% of SLA window remaining |
| Breaching | SLA window has been exceeded |
| Breached | SLA missed (resolved or still open) |

When a ticket hits "at risk", that's the trigger to either resolve quickly or escalate before it breaches.

## What to do when SLA is at risk

1. **Re-evaluate priority** — has the user's situation changed? Is there a workaround now?
2. **Escalate proactively** — don't wait for breach
3. **Communicate to the user** — set new expectations honestly
4. **Document why** — was it dependency, complexity, or workload?

A breached SLA with a documented explanation is better than a breached SLA with silence.

## Communicating SLA status

The user usually doesn't care about your internal SLA — they care about when their issue is fixed. Translate:

Bad: "We're at risk of breaching SLA on this ticket."

Good: "I want to be upfront — this is taking longer than I initially estimated. Realistically, I expect to have a resolution by [time]. I'll update you again at [earlier checkpoint] regardless."

## Reporting and metrics

Standard service desk reports tracked weekly/monthly:

- **Ticket volume** by category, priority, and source
- **SLA compliance rate** (% of tickets meeting SLA, by priority)
- **MTTR** trends
- **FCR rate** — tickets resolved on first interaction
- **Reopened ticket rate** — tickets marked resolved that came back
- **CSAT** trends and verbatim comments
- **Backlog** — tickets older than X days

Focus on trends, not single data points. A single bad week is noise; three bad weeks in a row is a signal.

## Common SLA pitfalls

- **Setting the wrong priority at intake** — most SLA breaches start here
- **Not pausing the clock when waiting on user** — if your tool supports it, use it
- **Resolving prematurely** to "stop the clock" — leads to reopens and worse trust
- **Working tickets in arrival order rather than SLA order** — older isn't always more urgent

## Personal habits that protect SLA

1. Check your queue at start of shift, sorted by SLA risk
2. Update tickets immediately after each touch (don't batch)
3. Set follow-up reminders before logging off, not as you leave
4. Use saved replies / macros for routine status updates
5. Don't accept a ticket if you can't realistically work it within SLA — re-route instead

## Related guides

- [Incident intake checklist](./incident-intake.md)
- [Escalation criteria and matrix](./escalation.md)
- [Ticket documentation standards](./ticket-documentation.md)
