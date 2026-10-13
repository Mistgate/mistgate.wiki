*What Mistgate releases already do, what is being tested now, what comes next and what 1.0 needs, and the known limits of the current release.*

Mistgate is in **beta**; the current release is `v0.1.36`. It runs in production, but the API, the stored settings and the node protocol may still change before 1.0. The rest of these docs describe only what the code does today; the plans are on this page. The plans have no dates: "Next" and "Later" give the order, not a schedule.

## Released

*v0.1.0 – v0.1.36*

Everything below is in a release and in the docs. First what the current release brought, then the rest by admin section.

### New in the current release

`v0.1.36`

- **VLESS over TLS**, direct or behind a CDN: XHTTP and WebSocket over TLS next to REALITY. See [VLESS behind a CDN](VLESS-REALITY#vless-behind-a-cdn).
- **A decoy site per node**: the built-in one, the panel's site or an archive of its own, for one node or several at once. See [Your own decoy site](Your-own-decoy-site#nodes-three-options).
- **The Cloudflare edition in a release for the first time**, as a preview: the signed `mistgate-edge.tar.gz` bundle, installed with `mistgate edge deploy`, and SSH installation of nodes from the edition itself. It has not run on a real Cloudflare account yet. See [Install the Cloudflare edition](Install-the-Cloudflare-edition).

### Profiles

- [Hysteria2](Hysteria2) on the official core with Salamander.
- [AmneziaWG](AmneziaWG) 2.0 and 3.1 in userspace or as a kernel module, several profiles per node.
- [VLESS](VLESS-REALITY) on xray-core: REALITY over XHTTP or TCP (RAW + Vision), with the node's own site or another site as the target; TLS over XHTTP or WebSocket, direct or behind a CDN.
- [VLESS and Hysteria2 on one node](VLESS-and-Hysteria2-on-one-node), TCP 443 included.

### Nodes

- [SSH installation](Install-a-node-over-SSH) from the admin, and through MCP with the owner's approval: a pinned host key, checks before any change, jobs that can be cancelled, retried and resumed after an interruption.
- Saved SSH access, encrypted, with a verified password change.
- [WARP egress](WARP) that fails closed when the WARP link drops, and [torrent protection](Torrent-protection) on every node.
- [Check ports](Nodes#ports): UDP delivery and a TCP connection to every port of the node from another node of the fleet.
- [Measuring the network capacity](Nodes#measuring-the-network-capacity) of a node's link.

### Users

- [Users and groups](Users-and-groups): traffic quotas with periods, terms, device limits.
- The People tab and bulk actions on several users at once.

### Subscriptions

- One [subscription link](Subscriptions) per person: a link list for Happ and similar apps, Mihomo YAML for apps on the mihomo core.
- The [user page](User-page): per-platform instructions, QR codes, the person's own devices, `vpn://` keys for AmneziaVPN.
- [DNS presets](DNS) and a DNS choice per server on the user page.

### Health

- [Client-eye checks](Health#client-eye-checks): every 5 minutes the panel connects to the servers the way an app does.
- The [node doctor](Health#node-doctor): host checks and safe fixes.
- [Alerts](Health#alerts) in the admin and in Telegram.
- The [panel watcher](Panel-watcher): a Cloudflare Worker checks the panel every minute and writes to Telegram when it does not answer.

### Updates

- [Signed node agent updates](Updates), one node at a time, now or on a schedule, with a health gate and automatic rollback.
- Panel self-update from signed GitHub releases, with a rollback when the new panel does not stay up.
- [A one-line panel install](Install-the-panel#one-line-install) that verifies the release signature.
- [Reproducible releases](Releases-and-signing) signed offline from the tag.

### Integrations

- [API tokens](Admin-API) with the readonly, operator and admin profiles.
- The [MCP server](MCP-server) with plan / apply and owner approvals; ready prompts in the [AI agent guide](AI-agent-guide).
- [Telegram alerts](Telegram-alerts) to the admins who link their chat: health, releases, failed backups, plans waiting for approval, sign-in security.

### Settings

- The admin in English and Russian; sign-in with a passkey or a password with an authenticator code, optional Cloudflare Turnstile, an audit log. See [Security](Security).
- A [decoy site](Your-own-decoy-site) at the panel's address hides the admin from strangers.
- [Encrypted backups](Encrypted-panel-backups) to Cloudflare R2 on a schedule, with retention, and an offline restore.

## Now

*v0.1.34 – v0.1.36*

What the latest releases added is being tested in production; fixes and corrections to the docs come out of it.

### VLESS in production

REALITY since v0.1.34, the node's own site as the target since v0.1.35, TLS and a CDN since v0.1.36. VLESS has not been tried behind a real CDN yet: in the end-to-end test the node itself stands in for the CDN. See [VLESS behind a CDN](VLESS-REALITY#vless-behind-a-cdn).

### A decoy site on every node

The built-in site, the panel's site or an archive of its own for each node. Nodes created before v0.1.36 stay on the built-in page until you pick another option. See [Your own decoy site](Your-own-decoy-site#nodes-three-options).

## Next

The next items in the queue.

### The Cloudflare edition on a real account

*Preview*

The first run of `mistgate edge deploy` on a real Cloudflare account. So far the command and the panel have been tested against a simulated Cloudflare only. See [Install the Cloudflare edition](Install-the-Cloudflare-edition).

### The Cloudflare edition on par with the VPS

Bring over what it does not have yet:

- encrypted backups and restore;
- Telegram alerts;
- MCP and new API tokens;
- client-eye tunnel checks;
- node and panel updates from the admin;
- live node logs, an Own site decoy for a node, and WARP registration.

### Xray JSON and sing-box subscriptions

Ready configs for apps on the Xray and sing-box cores, next to the link list and Mihomo YAML. See [Subscriptions](Subscriptions#formats).

## Later

Planned, but not next in the queue.

### A Telegram bot beyond alerts

Today the bot only sends alerts and links an admin's chat. Later: running the fleet from Telegram, and a bot for users. See [Telegram alerts](Telegram-alerts).

### Subscription mirrors

Copies of the subscription at other addresses, so that apps still get it when the panel's address is unreachable.

### Moving between the VPS and the Cloudflare edition

Moving users, nodes and subscription links either way, with the links still working. Today a fleet is set up again for the other edition. See [Moving](Install-the-Cloudflare-edition#moving-between-a-vps-panel-and-the-edge).

## Road to 1.0

The conditions for 1.0. Until then, breaking changes are possible.

### The node protocol and the stored settings are fixed

A panel and agents of different 1.x versions understand each other, and the panel's data moves from version to version without manual steps.

### Upgrades from older versions are tested

Every release passes an automated upgrade test from earlier versions: a panel with its data and the nodes connected to it.

### A stable API

The API, API tokens and MCP tools without breaking changes within 1.x. See [API](Admin-API) and [MCP](MCP-server).

## Known limits

- The client-eye check probes Hysteria2 and AmneziaWG only, not VLESS. So a node with only VLESS never raises **Alive, but no traffic**, and a node whose Hysteria2 and AmneziaWG servers all fail raises it even when VLESS works. See [VLESS limits](VLESS-REALITY#limits-today).
- **Check ports** looks from one vantage point: another node of the fleet or the panel host. On VLESS ports it runs a TLS handshake with the expected name, not a REALITY handshake.
- The SSH installation logs in with a password only (keyboard-interactive included); key login is not supported. Use the [manual install](Add-a-node) for such servers.
- API tokens and MCP cannot create profiles or groups, or put a profile on a node: the owner does that in the admin.
- Backups go to Cloudflare R2 only, and a restore is the offline `mistgate backup restore` command into a new data directory.
- The panel does not create a Cloudflare account, a bucket or a token: you supply a bucket-scoped token with read, write and delete access.
- The Cloudflare edition is a preview: some features are not available in it yet (see [the list](Install-the-Cloudflare-edition#not-available-in-this-edition-yet)), and a fleet cannot be moved between it and a VPS panel.
- Some defaults lean towards users in Russia (Yandex DNS for nodes in Russia, the doctor's control domains, split-DNS presets); all of them are settings.

---

<sub>[Edit this page](https://github.com/Mistgate/mistgate/edit/main/docs/en/roadmap/status.md) · [View on mistgate.app](https://mistgate.app/roadmap/status/)</sub>
