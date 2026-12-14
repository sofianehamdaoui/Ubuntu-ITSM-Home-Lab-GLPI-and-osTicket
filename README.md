# Ubuntu ITSM Home Lab - GLPI and osTicket

## The "Why" of this home lab

I built this Proxmox home lab to practice two sides of IT support: preparing and securing the servers that run a help desk, and using the help desk to work tickets from intake to closure. I chose osTicket to practice ticket routing, agent workflows, and service-level targets. I chose GLPI to practice those workflows alongside asset inventory, including linking a ticket to the device it affects.

I’m using one Ubuntu Server VM per application so I can upgrade, troubleshoot, and restore each one independently. The portals are intended for the private management network only, with no internet-facing port forwarding.

## Lab progress

| Lab | What it covers | Status |
|---|---|---|
| [01 - Build and baseline](/01-build-and-baseline/README.md) | Ubuntu Server setup on VM 110, SSH key access, UFW, and management and uplink checks | Documented |
| [02 - Clone and prepare](/02-clone-check-and-prepare/README.md) | Full clone to VM 111, unique guest identity, management IP, and SSH and firewall checks | Documented |
| GLPI and osTicket deployment | Application installation, initial hardening, and portal validation | Planned |
| Service desk simulation and recovery | Ticket handling, reporting, database backups, and restore tests | Planned |

## What I plan to test next

- **Deploy and secure both applications.** Confirm the stable releases and PHP requirements against the official project documentation before installing. Replace any default credentials, remove or disable installer access as directed by each project, and configure HTTPS with a self-signed certificate for the private lab.
- **Configure osTicket.** Set up departments, help topics, SLA plans, agents, canned responses, and the end-user portal. Use a test mailbox to see how incoming email becomes a ticket.
- **Configure GLPI.** Set up entities, profiles and permissions, ticket categories, SLAs, and a knowledge base. Build an inventory of computers, phones, printers, and monitors, and test automatic inventory with GLPI Agent on one Windows VM and one Linux VM.
- **Run a service desk simulation.** Create 10 realistic tickets, such as a password reset, an offline printer, a new-hire laptop setup, a VPN issue, a phishing report, and a software installation. Work them through triage, prioritization, assignment, escalation where appropriate, resolution, and closure. Link relevant GLPI tickets to inventory assets.
- **Report and test recovery.** Produce ticket-volume and SLA reports, back up both application databases, and test restoring each backup. Record what was recovered and how I checked it.

This repository documents hands-on practice in a home lab, not a production service desk.