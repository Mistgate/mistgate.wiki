*What is in the documentation, where to find it, and the order to read it in.*

Mistgate is a self-hosted panel for your own VPN fleet: one binary for the panel, one for the node agent, Hysteria2, VLESS REALITY and AmneziaWG in one subscription. This documentation describes what the code does today; features that are still being built are marked **Planned**.

## What is where

| Section | For |
|:--|:--|
| [Getting started](Overview) | The concepts, what you need, and the path from an empty server to the first user with a working subscription. |
| [Guide](Nodes) | Day-to-day work in the admin: nodes, profiles, protocols, WARP, users, subscriptions, client apps, the user page, DNS. |
| [Operations](Health) | Keeping the fleet healthy, updated and safe, and what to do when something breaks. |
| [Roadmap](Status-and-roadmap) | What is done, what is being tested, what comes next, and the known limits. |
| [Reference](Command-line) | Exact commands, flags, environment variables, the API, the MCP server and how the parts fit together. |

*Where to start*

## From an empty server to the first person

Four steps: the panel, a node, a profile with a user, and a link. The sections below say what to do at each step; the pages they link to have the rest. In reading order:

1. [Overview](Overview) and [Requirements](Requirements): what a panel, a node and a profile are, and what servers you need.
2. [Install the panel](Install-the-panel) from the official release, by hand or with the install prompt of the [AI agent guide](AI-agent-guide). Or, as a preview, [on Cloudflare Workers](Install-the-Cloudflare-edition) with no server of your own.
3. [Install a node over SSH](Install-a-node-over-SSH), or [add a node](Add-a-node) with a command you run yourself.
4. [First users](First-users): a profile on the node, a group, a user, a subscription link.
5. [Health](Health), [Security](Security) and [encrypted backups](Encrypted-panel-backups) before you give links to other people.
6. The Guide pages as you need them; the Reference when you script or automate.

*Before you start*

## What you need

One Linux server for the panel, one or more for the nodes, and a domain name. The full list is in [Requirements](Requirements).

- **The panel server.** Linux on amd64 or arm64 with systemd and root access. The domain's A record points straight at it, and TCP 80 and 443 are free. Keep the panel on a server of its own: a node on the same host would compete with it for those ports.
- **A node server.** Ubuntu 22.04 or newer, or Debian 12 or newer, on amd64 or arm64 with systemd, at least 256 MiB of memory and a public IPv4 address. The SSH installer logs in from the panel's server as root, or as a user with passwordless `sudo -n`.
- **Ports on a node.** Inbound: UDP 443 for Hysteria2, a random UDP port between 10000 and 60000 for each AmneziaWG profile, TCP 443 for VLESS and for the HTTPS site that Hysteria2 shows to everyone who is not a client, TCP 80 for Let's Encrypt when the port is free. Outbound: TCP 443 to the panel. There is no management port: the agent dials the panel.
- **The `nft` command.** Debian 13 cloud images do not have it. The SSH install adds the `nftables` package itself; for a manual install run `apt-get install -y nftables` as root.

*The scheme*

## How it fits together

The app talks to the panel only when it fetches its link. VPN traffic goes straight from the app to the node and out to the internet; it never passes through the panel.

![How Mistgate fits together: you use the admin, a person's app fetches its link from the panel, VPN traffic goes from the app to the node and out to the internet, and the node keeps one connection to the panel](https://raw.githubusercontent.com/Mistgate/mistgate/main/docs/en/diagrams/how-it-fits.svg?sanitize=true)

- **Panel.** One per installation. It holds the people, the protocol settings and the servers, and serves the admin, the subscriptions and the user pages.
- **Node and agent.** A Linux server that carries the traffic, and the `mistgate-node` service on it.
- **Profile.** A ready set of settings of a protocol. It does nothing until it is put on a node.
- **Group.** A set of profiles. A user is in one or several groups and gets their profiles.
- **User.** A person with access: a group, a traffic quota, a term and a device limit.
- **Subscription link.** One secret link per person: an app gets its servers, a browser gets the person's page.

Every concept is explained in the [Overview](Overview).

*Step one*

## Install the panel

On a clean Linux server (amd64 or arm64, systemd) with the domain pointing straight at it and TCP 80 and 443 free, run this as root:

```domain
Your panel domain: panel.example.com
```

```sh
curl -fsSL https://mistgate.app/install.sh | sudo bash -s -- --public-url https://panel.example.com
```

The installer downloads the latest release, checks its signature, runs `mistgate setup` and installs the systemd service. At the end it prints a one-time link that works for 30 minutes: open it and create the owner (a passkey is recommended; or a password with an authenticator code). The first admin is the owner, and the wizard creates an empty group "Everyone" for your first users.

How the admin is reached is chosen once, at install: by default a secret path on the panel's address; a secret host and a separate local port are the other two. It cannot be changed later: starting over means a new data directory and enrolling every node again. Make a copy of the data directory (`/var/lib/mistgate`) right away: the master key is in it, and without it every node has to be enrolled again. All of it is on [Install the panel](Install-the-panel); the Cloudflare edition (a preview) has [its own page](Install-the-Cloudflare-edition).

*Step two*

## Add a node

The usual way is the automatic install over SSH: **Nodes → Add node**, the **Over SSH** way. The panel connects to the server, checks it, installs the agent and waits until it reports in. Before you confirm the host key, compare its SHA-256 fingerprint with the one your hoster's console shows. The server needs Ubuntu 22.04 or newer, or Debian 12 or newer, at least 256 MiB of memory, an SSH login as root or as a user with `sudo -n`, and a public address. When the panel cannot reach the server over SSH, or you want to run the commands yourself, [add the node by hand](Add-a-node): a one-time command run as root. The details are on [Install a node over SSH](Install-a-node-over-SSH).

```tour
Add node
[Server]* (1) [Login] (2) [Check] (3) [Install] (4)

SSH server address {203.0.113.10} | SSH port {22}
[Check server]*
```

1. **Server.** The SSH address and port. The panel reads the server's host key; no login or password is sent yet.
2. **Login.** Compare the key's fingerprint with your hoster's console, fill in the node and choose how to log in.
3. **Check.** System, memory, nftables and the link to the panel. Nothing on the server changes before you start.
4. **Install.** The job runs phase by phase. You can close the window; the install goes on in the background.

*Step three*

## Profile, group, user

A person gets a working connection when four things exist: a connected node, a profile on it, a group that has the profile and a user in the group. The Overview shows a **First run** card with the same steps and ticks each one itself.

- **Profile.** **Profiles → New profile**. Hysteria2 is for the subscription apps (Happ, or apps on the mihomo core such as kl!ck, Clash Verge and FlClash): one link carries every server. AmneziaWG is for AmneziaVPN: every device gets a key of its own. The defaults work for a start. For Hysteria2 look at one field, the certificate: Let's Encrypt needs a domain whose A record points at the node, with TCP 80 and 443 open on it; a self-signed (pinned) certificate works with a bare IP.
- **Group.** The setup wizard created the group "Everyone". The **Right after it is created** block at the bottom of the profile form puts the profile on your node and into that group in one pass. A group without profiles gives no access.
- **User.** **Users → New user**: a name and a group. The defaults are a 100 GB quota, a monthly reset, 30 days, 5 devices and all nodes. The subscription link is copied to your clipboard at once.

The details are on [First users](First-users).

```tour
Users [New user]* (1)

Name {Alice} (2) | Group {Everyone} (2)
Quota {100} (3) | Term {30} (3) | Devices {5} (3)
[Create]* (4)
```

1. **New user.** Users → New user.
2. **Name and group.** The group decides which profiles the person gets.
3. **Limits.** Quota, term and the number of devices. The defaults work for a start.
4. **Create.** The subscription link is copied to your clipboard at once.

*Step four*

## Send the link

On the user's page, the **Subscription link** button shows the link, its QR code and **Copy to send**. Send the link in a private message: it opens a page with instructions for the person's platform, the apps to install and a button that adds the subscription. A person with AmneziaVPN makes a key for the device on the same page when **Devices on the page** is on in **Subscriptions → User page**. If page passwords are on, **Copy to send** puts the link and the password into one message. **New link** replaces the old link at once: use it when a link went further than you wanted, and delete the devices you do not recognise.

You know it works when a device appears in the user's **Devices** list, the person shows online on the node's page and the Overview, and traffic starts to count. More on [User page](User-page).

*Next*

## Before you hand out links

- [Health](Health): client-eye checks, the node doctor and alerts.
- [Security](Security): admin sign-in, roles, sessions, the decoy site and the hidden admin.
- [Encrypted backups](Encrypted-panel-backups): set up R2, keep the offline recovery key and restore a panel.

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
  - [List and bulk actions](List-and-bulk-actions): the columns and filters of the list, who gets a node, actions on several nodes at once, the Load view.
  - [A node's page](A-node's-page): the header and banner, Overview, Profiles, Exit, History and Doctor.
  - [Ways in](Ways-in): how people reach a node, the port check, the IPv6 entry.
  - [Server and measuring](Server-and-measuring): the node's fields, measuring the capacity and the channel, retiring a node.
  - [Agent version and drift](Agent-version-and-drift): an outdated agent, capabilities, state drift, the clock.
- [Profiles](Profiles): what a profile is and how it becomes a server on a node.

**Protocols**

- [Hysteria2](Hysteria2): Hysteria2 profile settings, certificates and obfuscation.
- [VLESS REALITY](VLESS-REALITY): VLESS profiles over TCP and XHTTP, when to choose them over Hysteria2, how to pick a REALITY target, ports and apps.
- [VLESS and Hysteria2 on one node](VLESS-and-Hysteria2-on-one-node): who listens where, what happens to the Hysteria2 site and to Let's Encrypt when VLESS takes TCP 443, and how to try VLESS with a few people.
- [One 443 for everyone](One-443-for-everyone): how VLESS, TrustTunnel and MTProto share TCP 443 of one node by name, what cannot be shared, what a stranger sees, the DNS records, setting it up in the admin and through MCP, the card of the port and its limits.
- [MTProto (Telegram proxy)](MTProto-%28Telegram-proxy%29): a proxy for the Telegram app only (experimental): the two choices of the name in the handshake, the person's key and link, relays, and its limits.
- [TrustTunnel](TrustTunnel): a VPN over ordinary HTTPS with official apps on every platform (experimental): what it needs, the settings, the person's `tt://` key, and its limits.
- [DNS tunnel](DNS-tunnel): an emergency channel inside DNS queries for networks where only DNS gets out (experimental): the domain it needs, the two records at the registrar and their check, the settings, and who receives it.
- [AmneziaWG](AmneziaWG): AmneziaWG 2.0 and 3.1 profiles, userspace or the kernel module, devices and keys.
- [WARP](WARP): sending a profile's traffic out through Cloudflare WARP.
- [Relays through an entry node](Relays-through-an-entry-node): when a relay helps people whose network blocks a node, what it cannot solve, what the entry sees, and how to add one.

**People and subscriptions**

- [Users and groups](Users-and-groups): users, groups, devices, traffic limits and terms.
- [Subscriptions](Subscriptions): one link per person and which format each app gets.
  - [The link and formats](The-link-and-formats): the link, the six formats, which profile works where, the rules by User-Agent, the protection of links.
  - [What the apps receive](What-the-apps-receive): headers, server names, the device limit, app versions, what a refused device sees.
  - [Templates and headers](Templates-and-headers): your own response headers, Mihomo templates, routing for Happ and INCY.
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
  - [Client-eye checks](Client-eye-checks): how the panel tests every profile as a real client: the matrix, the numbers, MTProto and the UDP notice.
  - [Node doctor](Node-doctor): the 26 checks of the host, the eleven one-click fixes and accepting a warning.
  - [Alerts](Alerts): how alerts open and close, their kinds, badges, buttons and muting.
- [Reachability](Reachability): whether the nodes open from inside a country: Globalping, the block lists, the TSPU probe, each node's week and the alert.
- [Own probes](Own-probes): a router or a server of yours inside a country checks the nodes from its own network; Keenetic, install, update, remove, what it does and what the provider sees.
- [Telegram alerts](Telegram-alerts): the bot, linking your chat, what is sent and to whom, and the panel watcher.
- [Panel watcher](Panel-watcher): Cloudflare checks the panel once a minute and reports outages in Telegram.

**Updates**

- [Updates](Updates): node self-update, updating a node now or on a schedule, rollbacks, and updating the panel.
  - [Trust and the bundle](Trust-and-the-bundle): the release key, the signed manifests, where the node bundle comes from and the download sources.
  - [Updating nodes](Updating-nodes): a rollout with a canary, one node now or later, the safety net, pause, cancel and rollback.
  - [Updating the panel](Updating-the-panel): the Update panel button, the backup, the self-return, a non-root service and manual updates.
  - [Channels and old agents](Channels-and-old-agents): Stable, Testing and Development, and the agents that are updated by hand once.
  - [Server operating system](Server-operating-system): kernels, security updates and reboots of the servers from the panel, and the job codes.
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
  - [Panel commands](Panel-commands): the commands of `mistgate`: serve, setup, backup, auth, admin-address, mcp, release, edge and version.
  - [Node agent commands](Node-agent-commands): the commands of `mistgate-node` with their flags and environment variables.
- [Configuration](Configuration): every `serve` and `setup` flag, every `MISTGATE_*` environment variable, and the data directory layout.

**Automation**

- [API](Admin-API): the Connect API, API tokens and their profiles.
- [MCP](MCP-server): the MCP server, the stdio proxy, the tools, plan / apply and approvals.
  - [Read tools](Read-tools): the tools that change nothing, what each returns and which profile sees it.
  - [Change tools](Change-tools): the plan and apply pairs, the arguments of each tool and where the owner is needed.
  - [Plan and apply](Plan-and-apply): how plan, then apply works and which changes wait for the owner.
  - [Node check tools](Node-check-tools): the tools that read the node checks and the integrations status.

**How it works**

- [Architecture](Architecture): how the panel, the agents and the clients talk to each other.
- [FAQ](FAQ): short answers to common questions.

**Comparisons**

- [Comparison with other panels](Comparison-with-other-panels): Mistgate next to 3x-ui, Marzban, PasarGuard, Remnawave, Hiddify Manager and s-ui, with sources.
- [Benchmarks](Benchmarks): memory, CPU, start time and load of Mistgate next to 3x-ui, Remnawave and PasarGuard on the same small server, with the method and the limits.
  - [Results](Results): what changed since October, the tables for one panel and for one server with Hysteria2.
  - [Method and profiling](Method-and-profiling): the profiling of Mistgate, the method of the measurements and the engine benchmark suite.

---

<sub>[Edit this page](https://github.com/Mistgate/mistgate/edit/main/docs/en/index.md) · [View on mistgate.app](https://mistgate.app/docs/)</sub>
