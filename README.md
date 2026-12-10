# Help Desk Troubleshooting Labs

A practice portfolio demonstrating structured IT support, troubleshooting, documentation, and escalation judgment.

> **Important:** Every scenario in this repository is a **lab or practice scenario** created for skills demonstration. These are not real employer tickets, and they do not represent work performed for a specific organization.

## About This Portfolio

I am Cody Smith, a CompTIA A+ certified IT support candidate with hands-on practice across Windows, Ubuntu Server/Linux, networking fundamentals, home-server administration, and security-conscious troubleshooting.

This repository shows how I approach support work:

1. Clarify the problem and its impact.
2. Gather facts before changing settings.
3. Test one variable at a time.
4. Verify the result with the user or a repeatable check.
5. Document what was done and what remains unresolved.
6. Escalate promptly when the issue exceeds scope, access, or risk tolerance.

## Skills Demonstrated

| Area | Demonstrated skills |
|---|---|
| Hardware and software support | Workstation triage, boot and performance issues, peripherals, drivers, queues, and basic health checks |
| Operating systems | Windows troubleshooting; Ubuntu Server and Linux service checks |
| Networking | DNS, DHCP concepts, VPN connectivity, gateways, ports, name resolution, and connectivity isolation |
| Support operations | Issue triage, impact assessment, prioritization, status updates, and closure documentation |
| Escalation | Clear handoff notes, evidence collection, severity recognition, and security escalation triggers |
| Infrastructure | Docker-based home-server services and WireGuard lab administration |
| Automation foundations | Foundational Python concepts and Google Sheets automation for tracking, documentation, and repeatable workflows |
| Security awareness | Least privilege, safe account handling, no credential sharing, and redaction of sensitive information |

## Lab Index

| Lab | Scenario | Primary skills |
|---|---|---|
| [01 — DNS Failure Triage](labs/01-dns-failure-triage.md) | A workstation reaches network resources by IP address but cannot resolve names | DNS, DHCP, Windows network diagnostics, comparison testing |
| [02 — Windows Boot and Performance](labs/02-windows-workstation-boot-performance.md) | A Windows workstation boots inconsistently and performs slowly after startup | Boot triage, Event Viewer, startup analysis, disk and system-file checks |
| [03 — Printer and Peripheral Escalation](labs/03-printer-peripheral-escalation.md) | A network printer appears offline and jobs remain stuck in one user's queue | Print spooler, ports, drivers, scope isolation, vendor/Level 2 escalation |
| [04 — VPN Connectivity Troubleshooting](labs/04-vpn-connectivity-troubleshooting.md) | A WireGuard client connects inconsistently after a network change | VPN handshakes, endpoint resolution, routing, DNS, server/container checks |
| [05 — User Account and Access Issue](labs/05-user-account-access-security.md) | A practice user is locked out and requests an unsafe password workaround | Identity-safe handling, account lockout triage, least privilege, security escalation |

## Reusable Support Tools

- [Support Ticket Template](templates/support-ticket-template.md) — a consistent format for intake, troubleshooting, verification, and closure.
- [Escalation Checklist](templates/escalation-checklist.md) — a pre-handoff checklist covering impact, evidence, attempted steps, security triggers, and the exact help needed.

## Documentation Standard

Each lab uses the same ticket structure:

- Summary
- Impact
- Environment
- Symptoms
- Triage questions
- Steps taken
- Verification
- Resolution or next step
- Escalation criteria
- Documentation notes

Good support documentation should let another technician understand the issue, reproduce the checks already performed, and continue the work without asking the user to repeat the same information.

## Security and Privacy Practices

This portfolio intentionally excludes:

- Passwords, private keys, recovery codes, and authentication secrets
- Real customer, employee, employer, or student information
- Public IP addresses and sensitive network details
- Screenshots or logs containing personal data
- Instructions for bypassing identity verification, MFA, licensing, or access controls

Lab names, device labels, domains, and network details are fictional, generic, or redacted.

## Planned Additions

- A sanitized home-server service health-check script written in Python
- A Google Sheets ticket-log tracker with status, priority, aging, and escalation fields
- Additional Windows recovery and Linux service troubleshooting labs
- Short before-and-after performance baselines for workstation remediation labs

## Repository Structure

```text
help-desk-troubleshooting-labs/
├── README.md
├── labs/
│   ├── 01-dns-failure-triage.md
│   ├── 02-windows-workstation-boot-performance.md
│   ├── 03-printer-peripheral-escalation.md
│   ├── 04-vpn-connectivity-troubleshooting.md
│   └── 05-user-account-access-security.md
└── templates/
    ├── support-ticket-template.md
    └── escalation-checklist.md
```

## Professional Focus

My support approach is methodical and user-focused: communicate clearly, avoid assumptions, protect accounts and data, verify the fix, and escalate with useful evidence instead of simply passing the problem along.
