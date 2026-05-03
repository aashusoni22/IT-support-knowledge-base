# IT Support Knowledge Base

A structured, internal-style knowledge base covering the most common issues encountered in IT support and service desk environments. Each guide is written for fast lookup during live incidents — designed to minimize resolution time and produce consistent outcomes across support agents.

## Why this exists

Good documentation is the highest-leverage tool in any service desk. A well-written runbook turns a 30-minute escalation into a 5-minute first-contact resolution. This knowledge base is structured the way I'd want it on my second monitor while I'm on a live call: searchable, scannable, and step-by-step.

## How it's organized

Each section follows the same format:

- **Symptom** — what the user is reporting
- **Likely causes** — ranked from most to least common
- **Resolution steps** — numbered, copy-pasteable where useful
- **Escalation criteria** — when to hand off to Tier 2

## Sections

### [Windows Support](./windows/)
- [Boot failures](./windows/boot-failures.md)
- [Driver issues](./windows/driver-issues.md)
- [Windows Update errors](./windows/update-errors.md)
- [User profile corruption](./windows/user-profile-corruption.md)
- [Permission and access problems](./windows/permissions.md)

### [macOS Support](./macos/)
- [System preferences and settings issues](./macos/system-preferences.md)
- [Connectivity issues](./macos/connectivity.md)
- [Apple ID and iCloud problems](./macos/apple-id-icloud.md)
- [Software conflicts and app crashes](./macos/software-conflicts.md)

### [Networking](./networking/)
- [DNS resolution issues](./networking/dns.md)
- [DHCP troubleshooting](./networking/dhcp.md)
- [VPN configuration and issues](./networking/vpn.md)
- [Wi-Fi diagnostics](./networking/wifi.md)
- [TCP/IP fundamentals reference](./networking/tcpip-reference.md)

### [Service Desk Workflows](./service-desk/)
- [Incident intake checklist](./service-desk/incident-intake.md)
- [Escalation criteria and matrix](./service-desk/escalation.md)
- [SLA tracking standards](./service-desk/sla-tracking.md)
- [Ticket documentation standards](./service-desk/ticket-documentation.md)

### [Hardware Diagnostics](./hardware/)
- [Desktop and laptop hardware diagnostics](./hardware/desktop-diagnostics.md)
- [Peripheral troubleshooting](./hardware/peripherals.md)

## Conventions used

- **[T1]** — issues a Tier 1 agent should resolve
- **[T2]** — escalate to Tier 2
- **[ENG]** — engineering or vendor escalation required
- Commands shown in `code blocks` are safe to run as-is unless otherwise noted

## Author

Aashutosh Soni — Technical Support Specialist, Toronto, ON
[LinkedIn](https://linkedin.com/in/aashusoni) · [GitHub](https://github.com/aashusoni22)
