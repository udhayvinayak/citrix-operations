# Citrix Operations & Infrastructure Runbooks

Sanitized operational checklists, troubleshooting SOPs, and incident-handoff templates for managing **enterprise Citrix environments** (XenApp / XenDesktop, Citrix Virtual Apps and Desktops, StoreFront, Web Interface, Citrix Director, and modern Citrix Cloud / DaaS) alongside their underlying **VMware, Windows Server, Active Directory, and Group Policy** dependencies.

Built from patterns used to operate **350+ multi-session server farms across Production and Backup environments**, aligned with **ITIL service management** and SLA-governed major incident response.

> **Disclaimer:** All hostnames (`dc-01.corp.example`), delivery group names, ticket IDs, and URLs are fictitious placeholders. No employer, customer, IP, or proprietary data is included. Validate all steps and PowerShell commands in a non-production environment before using them operationally.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| [docs/daily-farm-health-check-checklist.md](docs/daily-farm-health-check-checklist.md) | Daily/shift health-check checklist covering Production & Backup farms, Delivery Controllers, VDAs, Citrix Director, StoreFront, licensing, and core infrastructure. |
| [docs/citrix-director-triage-and-incident-sop.md](docs/citrix-director-triage-and-incident-sop.md) | Step-by-step troubleshooting playbook using Citrix Director for unregistered VDAs, launch failures, slow logons, and poor session performance. |
| [docs/production-vs-backup-farm-failover-guide.md](docs/production-vs-backup-farm-failover-guide.md) | Operational readiness, controlled failover, and failback checklist for Production and Backup Citrix farms. |
| [docs/vmware-windows-ad-gpo-dependency-checklist.md](docs/vmware-windows-ad-gpo-dependency-checklist.md) | Dependency checks across VMware ESXi/vCenter, Windows Server, Active Directory, and Group Policy that commonly drive Citrix incidents. |
| [templates/citrix-major-incident-template.md](templates/citrix-major-incident-template.md) | ITIL-aligned major incident handoff and stakeholder communication template for Citrix outages. |

---

## Modern Workplace Context

While many legacy enterprise environments still reference **XenApp / XenDesktop** and **Web Interface**, the operational principles here map directly to modern **Citrix Virtual Apps and Desktops (CVAD)**, **Citrix Cloud / DaaS**, and **Azure Virtual Desktop (AVD)**:

- Control plane availability & registration monitoring
- Image/VDA stability & session density governance
- Fast, predictable logon pipelines (identity, profile, and Group Policy hygiene)
- Clear Production vs. DR/Backup capacity and failover validation
- Structured ITIL escalation and SLA communication

---

## Author

**G D Udhayvinayak** — Microsoft 365 Lead | Cloud & Infrastructure Operations | Citrix | Azure Certified (AZ-104) | ITIL Certified | Preparing for **SC-300**

## License

MIT License — see [LICENSE](LICENSE).
