*What is in the documentation, where to find it, and the order to read it in.*

Mistgate is a self-hosted panel for your own VPN fleet: one binary for the panel, one for the node agent, Hysteria2, VLESS REALITY and AmneziaWG in one subscription. This documentation describes what the code does today; features that are still being built are marked **Planned**.

## What is where

| Section | For |
|:--|:--|
| Getting started | The concepts, what you need, and the path from an empty server to the first user with a working subscription. |
| Guide | Day-to-day work in the admin: nodes, profiles, protocols, WARP, users, subscriptions, client apps, the user page, DNS. |
| Operations | Keeping the fleet healthy, updated and safe, and what to do when something breaks. |
| Roadmap | What is done, what is being tested, what comes next, and the known limits. |
| Reference | Exact commands, flags, environment variables, the API, the MCP server and how the parts fit together. |

## Reading order for a new admin

1. [Overview](Overview) and [Requirements](Requirements): what a panel, a node and a profile are, and what servers you need.
2. [Install the panel](Install-the-panel) from the official release, by hand or with the install prompt of the [AI agent guide](AI-agent-guide). Or, as a preview, [on Cloudflare Workers](Install-the-Cloudflare-edition) with no server of your own.
3. [Install a node over SSH](Install-a-node-over-SSH), or [add a node](Add-a-node) with a command you run yourself.
4. [First users](First-users): a profile on the node, a group, a user, a subscription link.
5. [Health](Health), [Security](Security) and [encrypted backups](Encrypted-panel-backups) before you give links to other people.
6. The Guide pages as you need them; the Reference when you script or automate.

## All pages

### Getting started

**Understand**

- [Overview](Overview): what Mistgate is and its concepts: panel, node, profile, server on a node, user, group, device, subscription, user page.
- [Requirements](Requirements): what the panel and the nodes need, and what you need to build from source.

**Panel**

- [Install the panel](Install-the-panel): from a fresh Linux server to the owner account in the admin.
- [Install the Cloudflare edition](Install-the-Cloudflare-edition): the panel on Cloudflare Workers instead of a server, with `mistgate edge deploy` (a preview).

**Nodes**

- [Add a node](Add-a-node): the two ways to add a node, the manual install command, and removing a node.
- [Install a node over SSH](Install-a-node-over-SSH): the panel installs the agent itself; install jobs and the saved SSH access.

**AI**

- [AI agent guide](AI-agent-guide): ready prompts to install the panel, run the fleet through MCP and contribute to the code.

**People**

- [First users](First-users): put a profile on a node, give it to a group, create a user and send the link.

### Guide

**Nodes and profiles**

- [Nodes](Nodes): the node page, its status and what the agent does on the host.
- [Profiles](Profiles): what a profile is and how it becomes a server on a node.

**Protocols**

- [Hysteria2](Hysteria2): Hysteria2 profile settings, certificates and obfuscation.
- [VLESS REALITY](VLESS-REALITY): VLESS profiles over TCP and XHTTP, when to choose them over Hysteria2, how to pick a REALITY target, ports and apps.
- [VLESS and Hysteria2 on one node](VLESS-and-Hysteria2-on-one-node): who listens where, what happens to the Hysteria2 site and to Let's Encrypt when VLESS takes TCP 443, and how to try VLESS with a few people.
- [One 443 for everyone](One-443-for-everyone): how VLESS, TrustTunnel and MTProto share TCP 443 of one node by name, what cannot be shared, what a stranger sees, the DNS records, setting it up in the admin and through MCP, the card of the port and its limits.
- [MTProto (Telegram proxy)](MTProto-%28Telegram-proxy%29): a proxy for the Telegram app only (experimental): the two choices of the name in the handshake, the person's key and link, relays, and its limits.
- [TrustTunnel](TrustTunnel): a VPN over ordinary HTTPS with official apps on every platform (experimental): what it needs, the settings, the person's `tt://` key, and its limits.
- [AmneziaWG](AmneziaWG): AmneziaWG 2.0 and 3.1 profiles, userspace or the kernel module, devices and keys.
- [WARP](WARP): sending a profile's traffic out through Cloudflare WARP.
- [Relays through an entry node](Relays-through-an-entry-node): when a relay helps people whose network blocks a node, what it cannot solve, what the entry sees, and how to add one.

**People and subscriptions**

- [Users and groups](Users-and-groups): users, groups, devices, traffic limits and terms.
- [Subscriptions](Subscriptions): one link per person and which format each app gets.
- [Client apps](Client-apps): which app on which platform, what each receives, one-tap add links, kl!ck, and setting the apps up in the admin and through MCP.
- [User page](User-page): the person's own page with instructions, a QR code and traffic.
- [Notifications to people](Notifications-to-people): the people's Telegram bot, the kinds of notice and their modes, drafts the owner approves, incidents when access is down, and the settings.

**Network and protection**

- [DNS](DNS): DNS presets for users and groups, and the DNS of the nodes.
- [Torrent protection](Torrent-protection): the per-node BitTorrent blocker, what it catches and what its events show.
- [Your own decoy site](Your-own-decoy-site): replace the built-in decoy page with a small site of your own, and a ready prompt for an AI agent that invents a unique one.
- [Panel at home behind NAT (subscription host)](Panel-at-home-behind-NAT-%28subscription-host%29): run the panel without a public address; one node serves the subscription address and the agents' link on a subdomain over a bridge the panel opens; requirements, readiness, moving, turning off, moving a public panel home.

**Assistant**

- [Assistant](Assistant): a cloud model in the admin that answers about nodes, people and errors and prepares changes you apply; providers, where the data goes, memory and limits.

### Operations

**Monitoring**

- [Health](Health): client-eye checks, the node doctor and alerts.
- [Reachability](Reachability): whether the nodes open from inside a country: Globalping, the block lists, the TSPU probe, each node's week and the alert.
- [Own probes](Own-probes): a router or a server of yours inside a country checks the nodes from its own network; Keenetic, install, update, remove, what it does and what the provider sees.
- [Telegram alerts](Telegram-alerts): the bot, linking your chat, what is sent and to whom, and the panel watcher.
- [Panel watcher](Panel-watcher): Cloudflare checks the panel once a minute and reports outages in Telegram.

**Updates**

- [Updates](Updates): node self-update, updating a node now or on a schedule, rollbacks, and updating the panel.
- [Releases and signing](Releases-and-signing): the release key, reproducible builds, signing and publishing, a bundle of your own.

**Protection**

- [Encrypted backups](Encrypted-panel-backups): configure R2, protect the offline recovery identity and restore a panel.
- [Security](Security): admin sign-in, roles, step-up, sessions, audit, the decoy site and the hidden admin, the data directory and backups, recovering access.

**When something breaks**

- [Troubleshooting](Troubleshooting): common problems and how to find their cause.

### Roadmap

- [Status and roadmap](Status-and-roadmap): what the current release does, what comes next, and the known limits.

### Reference

**Commands and settings**

- [CLI](Command-line): every `mistgate` and `mistgate-node` command and flag.
- [Configuration](Configuration): every `serve` and `setup` flag, every `MISTGATE_*` environment variable, and the data directory layout.

**Automation**

- [API](Admin-API): the Connect API, API tokens and their profiles.
- [MCP](MCP-server): the MCP server, the stdio proxy, the tools, plan / apply and approvals.

**How it works**

- [Architecture](Architecture): how the panel, the agents and the clients talk to each other.
- [FAQ](FAQ): short answers to common questions.

**Comparisons**

- [Comparison with other panels](Comparison-with-other-panels): Mistgate next to 3x-ui, Marzban, PasarGuard, Remnawave, Hiddify Manager and s-ui, with sources.
- [Benchmarks](Benchmarks): memory, CPU, start time and load of Mistgate next to 3x-ui, Remnawave and PasarGuard on the same small server, with the method and the limits.

---

<sub>[Edit this page](https://github.com/Mistgate/mistgate/edit/main/docs/en/index.md) · [View on mistgate.app](https://mistgate.app/docs/)</sub>
