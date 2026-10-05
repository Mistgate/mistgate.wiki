*What is in the documentation, where to find it, and the order to read it in.*

Mistgate is a self-hosted panel for your own VPN fleet: one binary for the panel, one for the node agent, Hysteria2 and AmneziaWG in one subscription. This documentation describes what the code does today; features that are still being built are marked **Planned**.

## What is where

| Section | For |
|:--|:--|
| Getting started | The concepts, what you need, and the path from an empty server to the first user with a working subscription. |
| Guide | Day-to-day work in the admin: nodes, profiles, protocols, WARP, users, subscriptions, the user page, DNS. |
| Operations | Keeping the fleet healthy, updated and safe, and what to do when something breaks. |
| Roadmap | Planned milestones and their acceptance criteria. |
| Reference | Exact commands, flags, environment variables, the API, the MCP server and how the parts fit together. |

## Reading order for a new admin

1. [Overview](Overview) and [Requirements](Requirements): what a panel, a node and a profile are, and what servers you need.
2. [Install the panel](Install-the-panel), then [Add a node](Add-a-node) manually or with the [AI agent guide](Install-Mistgate-with-an-AI-agent).
3. [First users](First-users): a profile on the node, a group, a user, a subscription link.
4. [Health](Health), [Security](Security) and [encrypted backups](Encrypted-panel-backups) before you give links to other people.
5. The Guide pages as you need them; the Reference when you script or automate.

## All pages

### Getting started

- [Overview](Overview): what Mistgate is and its concepts: panel, node, profile, server on a node, user, group, device, subscription, user page.
- [Requirements](Requirements): what the panel and the nodes need, and what you need to build from source.
- [Install the panel](Install-the-panel): from a fresh Linux server to the owner account in the admin.
- [Add a node](Add-a-node): enroll a server with the agent and see it come online.
- [AI agent guide](Install-Mistgate-with-an-AI-agent): install nodes and rotate SSH passwords through the owner-approved MCP tools.
- [First users](First-users): put a profile on a node, give it to a group, create a user and send the link.

### Guide

- [Nodes](Nodes): node settings, status and what the agent does on the host.
- [Profiles](Profiles): what a profile is and how it becomes a server on a node.
- [Hysteria2](Hysteria2): Hysteria2 profile settings, certificates and obfuscation.
- [AmneziaWG](AmneziaWG): AmneziaWG 2.0 and 3.1 profiles, userspace or the kernel module, devices and keys.
- [WARP](WARP): sending a profile's traffic out through Cloudflare WARP.
- [Users and groups](Users-and-groups): users, groups, devices, traffic limits and terms.
- [Subscriptions](Subscriptions): one link per person and which format each app gets.
- [User page](User-page): the person's own page with instructions, a QR code and traffic.
- [DNS](DNS): DNS presets for users and groups, and the DNS of the nodes.

### Operations

- [Health](Health): client-eye checks, the node doctor and alerts.
- [Updates](Updates): node self-update, release keys, rollouts, and updating the panel.
- [Encrypted backups](Encrypted-panel-backups): configure R2, protect the offline recovery identity and restore a panel.
- [Security](Security): admin sign-in, roles, step-up, sessions, audit, the decoy site and the hidden admin, the data directory and backups, recovering access.
- [Troubleshooting](Troubleshooting): common problems and how to find their cause.

### Roadmap

- [M2: SSH provisioning and recovery](M2-SSH-installation-and-recovery): SSH installation, encrypted access, password rotation, cancellation and encrypted backup/restore.

### Reference

- [CLI](Command-line): every `mistgate` and `mistgate-node` command and flag.
- [Configuration](Configuration): every `serve` and `setup` flag, every `MISTGATE_*` environment variable, and the data directory layout.
- [API](Admin-API): the Connect API, API tokens and their profiles.
- [MCP](MCP-server): the MCP server, the stdio proxy, the tools, plan / apply and approvals.
- [Architecture](Architecture): how the panel, the agents and the clients talk to each other.
- [FAQ](FAQ): short answers to common questions.

---

<sub>[Edit this page](https://github.com/Mistgate/mistgate/edit/main/docs/en/index.md) · [View on mistgate.app](https://mistgate.app/)</sub>
