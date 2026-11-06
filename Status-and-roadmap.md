*What Mistgate releases already do, what is being tested now, what comes next and what 1.0 needs, and the known limits of the current release.*

Mistgate is in **beta**; the current release is `v0.1.80`. It runs in production, but the API, the stored settings and the node protocol may still change before 1.0. The rest of these docs describe only what the code does today; the plans are on this page. The plans have no dates: "Next" and "Later" give the order, not a schedule.

## Released

*v0.1.0 – v0.1.80*

Everything below is in a release and in the docs. First what the current release brought, then the rest by admin section.

### New in the current release

`v0.1.80`

- **Release channels.** Stable, Testing and Development: the chip next to the panel's version on the Updates page picks which releases the panel offers, for itself and its nodes; moving to a more stable channel never installs anything older, and the installer takes `--channel`. See [Updates](Updates#release-channels).
- **A backup before the panel updates itself.** **Update panel** first opens a window: what happens, a backup to Cloudflare R2 (or the way to set it up) and an encrypted file on this computer; **Settings → Backups** downloads one too. See [Backups](Encrypted-panel-backups#a-copy-on-this-computer).
- **Restore from a backup.** In **Settings → Backups** the panel checks a backup (a file or one in R2) and shows what is in it before anything changes, then swaps its data and keeps the previous data aside; on a new server `install.sh --restore` does it before the first start. See [Backups](Encrypted-panel-backups#restore-in-the-panel).
- **AmneziaWG out of the link apps.** A switch under **Subscriptions → Who gets what** takes AmneziaWG out of kl!ck and the other Mihomo apps when people use it in AmneziaVPN anyway. See [Subscriptions](Subscriptions#amneziawg-in-apps-on-the-link).

### Profiles

- [Hysteria2](Hysteria2) on the official core with Salamander.
- [AmneziaWG](AmneziaWG) 2.0 and 3.1 in userspace or as a kernel module, several profiles per node.
- [VLESS](VLESS-REALITY) on xray-core: REALITY over XHTTP or TCP (RAW + Vision), with the node's own site or another site as the target; TLS over XHTTP or WebSocket, direct or behind a CDN.
- [VLESS and Hysteria2 on one node](VLESS-and-Hysteria2-on-one-node), TCP 443 included.
- [MTProto](MTProto-%28Telegram-proxy%29), experimental: a proxy for the Telegram app with Fake TLS, one key per person.

### Nodes

- [SSH installation](Install-a-node-over-SSH) from the admin, and through MCP with the owner's approval: a pinned host key, checks before any change, jobs that can be cancelled, retried and resumed after an interruption.
- Saved SSH access, encrypted, with a verified password change; the panel's own SSH key, the server's `authorized_keys` from the node card, and access for nodes installed by command.
- [WARP egress](WARP) that fails closed when the WARP link drops, and [torrent protection](Torrent-protection) on every node.
- [Check ports](Nodes#ports): UDP delivery and a TCP connection to every port of the node from another node of the fleet.
- [Measuring the network capacity](Nodes#measuring-the-network-capacity) of a node's link.
- [A decoy site per node](Your-own-decoy-site#nodes-three-options): the built-in one, the panel's site or an archive of its own.
- [Relays through an entry node](Relays-through-an-entry-node): checked before they are switched on, watched every 5 minutes, a copy of the server in subscriptions.
- [IPv6 entry](Nodes#ipv6-entry): the node's servers at one of its IPv6 addresses, checked from outside before they are turned on.

### Users

- [Users and groups](Users-and-groups): traffic quotas with periods, terms, [devices by device ID](Users-and-groups#devices-and-the-device-limit) with a limit in three modes, speed per person and per device; a group also decides which nodes its people reach.
- The People tab sorted by any column, with device counts, and bulk actions on several users at once.

### Subscriptions

- One [subscription link](Subscriptions) per person: a link list for Happ and similar apps, Mihomo YAML for apps on the mihomo core, [Xray JSON and sing-box JSON](Subscriptions#xray-json-and-sing-box-json) for apps on those cores.
- The [device limit for apps on the link](Subscriptions#device-limit-for-apps-on-the-link) in the modes **Only count**, **Limit** and **Strict**.
- The [user page](User-page): per-platform instructions, QR codes, `vpn://` keys for AmneziaVPN, and the person's own devices, which they can [rename and remove](User-page#self-service-devices), with a button to copy the link.
- [DNS presets](DNS), with country lists for "direct" (China: Chinese sites direct) and [ads blocked in the apps](DNS#ads-and-trackers); on the user page, a DNS choice for the link apps and one per server for the keys.

### Health

- [Client-eye checks](Health#client-eye-checks): every 5 minutes the panel connects to the servers the way an app does, VLESS included (REALITY and TLS, directly or through the CDN).
- [Connection counters](Nodes#profiles) from the nodes: connections, drops right after connecting, refused keys, handshakes that never complete, time online and unknown keys, per device on a person's page when attribution is available and per profile on the node. Hysteria2 and AmneziaWG event counters, plus VLESS session time and, with an agent from v0.1.79, unknown keys; for Hysteria2 also how connections end (a **frozen** path, a **quiet** client, a close), RTT and loss; counts only, kept 7 days (168 hours).
- The [node journal](Nodes#journal): the warnings and errors of each node's agent and engines for 7 days, without client addresses, for every admin and in MCP.
- The [node doctor](Health#node-doctor): host checks and safe fixes, among them [**Refresh the service**](Health#fixes), which rewrites the agent's systemd unit from the admin, and **Turn on security updates** on Debian and Ubuntu.
- [Reachability](Reachability), a section of its own with each node's week: probes inside Russia through Globalping, cheburcheck's volunteer probes and bsbord's mobile SIM probes (Crimea included, with a monthly cap), the antifilter block lists, a TSPU probe from your own node in Russia and the reports of kl!ck users from their own networks, each switched on separately and off by default, with an alert when a node is unreachable from the country.
- [Response time through an open tunnel and connect time apart from it](Health#what-the-numbers-mean), and a [notice when the panel's host loses UDP](Health#when-the-panels-server-loses-udp).
- [Alerts](Health#alerts) in the admin and in Telegram.
- The [panel watcher](Panel-watcher): a Cloudflare Worker checks the panel every minute and writes to Telegram when it does not answer.

### Updates

- [What's new](Updates#whats-new): the release notes between your version and the available one, in the interface language.
- [Signed node agent updates](Updates), one node at a time, now or on a schedule, with a health gate and automatic rollback.
- Panel self-update from signed GitHub releases, with a rollback when the new panel does not stay up.
- [Release channels](Updates#release-channels) (stable, testing, development) for the panel and its nodes, and a backup offered before the panel updates itself.
- [A one-line panel install](Install-the-panel#one-line-install) that verifies the release signature.
- [Reproducible releases](Releases-and-signing) signed offline from the tag.

### Integrations

- [API tokens](Admin-API) with the readonly, operator and admin profiles.
- The [MCP server](MCP-server) with plan / apply and owner approvals; ready prompts in the [AI agent guide](AI-agent-guide).
- [Telegram alerts](Telegram-alerts) to the admins who link their chat: health, releases, failed backups, plans waiting for approval, sign-in security.

### Settings

- The admin, the user page, the node install page, Telegram messages and these docs in English, Russian and Simplified Chinese, the admin and the user page also in Persian and Turkish; sign-in with a passkey or a password with an authenticator code, optional Cloudflare Turnstile, an audit log. See [Security](Security).
- A [decoy site](Your-own-decoy-site) at the panel's address hides the admin from strangers.
- [Encrypted backups](Encrypted-panel-backups) to Cloudflare R2 on a schedule, with retention, or to a file on the owner's computer; restore in the panel or on a new server with the installer.

## Now

*v0.1.34 – v0.1.80*

What the latest releases added is being tested in production; fixes and corrections to the docs come out of it.

### VLESS in production

REALITY since v0.1.34, the node's own site as the target since v0.1.35, TLS and a CDN since v0.1.36. VLESS has not been tried behind a real CDN yet: in the end-to-end test the node itself stands in for the CDN. See [VLESS behind a CDN](VLESS-REALITY#vless-behind-a-cdn).

### Devices by device ID in production

Existing panels run in **Only count**, so you see who is over the limit before you switch to **Limit**. See [How to move from Only count to Limit](Subscriptions#how-to-move-from-only-count-to-limit).

### Xray JSON and sing-box JSON in production

No rule hands out Xray JSON by default: add one for the apps you want, or try an app first with `?format=xray-json` on its link. See [Who gets what](Subscriptions#who-gets-what).

### A decoy site on every node

The built-in site, the panel's site or an archive of its own for each node. Nodes created before v0.1.36 stay on the built-in page until you pick another option. See [Your own decoy site](Your-own-decoy-site#nodes-three-options).

### The country check in production

Every source is off by default. Switch one on and watch the *From Russia* column before you rely on its alert: the Globalping probes are not the panel's own, and `listed` is a registry mark, not a measurement. See [Reachability](Reachability).

### Relays in production

New in v0.1.65. The panel checks a relay from outside the country, so a freeze that only people inside see shows up in kl!ck reports and bsbord, not in the panel's own check. See [Relays](Relays-through-an-entry-node).

### IPv6 entry in production

New in v0.1.66, with its card in the admin since v0.1.67. Only on a node whose IPv6 works at the hoster. Whether people inside a country actually get through over it shows first in kl!ck reports. See [IPv6 entry](Nodes#ipv6-entry).

### Ads blocked on the device in production

New in v0.1.67. Happ takes the list from its own geo files, by default Loyalsoldier's, which adds about 195,000 domains: on an iPhone, check that Happ keeps running with the preset before you give it to many people. See [Ads and trackers](DNS#ads-and-trackers).

### The security updates fix in production

New in v0.1.67. It installs a package on the server: try it on one node first and read the doctor's result there before you run it on the others. See [Fixes](Health#fixes).

### Nodes per group in production

New in v0.1.68. Turning a node off for a group takes it away from everyone in it at once, even from a person who has that node ticked on their own card: a profile on it stops reaching them. See [Users and groups](Users-and-groups#the-groups-tab).

### MTProto in production

New in v0.1.69 and experimental. It has not been tried against real blocking yet: give the link to one or two people first and check that Telegram connects from their networks before you hand it out widely. See [MTProto](MTProto-%28Telegram-proxy%29).

## Next

The next items in the queue.

### IPv6 for reachability and as a way in

Reachability checks over IPv6 and the IPv6 entry with its card in the admin are in the latest releases; next a new IPv6 address in one click.

### Where your people are

A region in the first-run setup and in Settings: DNS presets, "direct" lists, recommended apps and reachability checks follow the countries you choose. China is the first: Chinese sites direct is in the latest release.

### Decoys that look like an ordinary self-hosted service

Built-in decoy sites in the style of a status page, a file share or a service's sign-in page, different on every installation, down to the 404, 429 and robots.txt answers, so that probers cannot recognise them; a sign-in there always fails and keeps nothing.

### The Cloudflare edition on a real account

*Preview*

The first run of `mistgate edge deploy` on a real Cloudflare account: the six Workers, the router with the domain, and `--rollback`. So far the command and the panel have been tested against a simulated Cloudflare only. See [Install the Cloudflare edition](Install-the-Cloudflare-edition).

### The Cloudflare edition on par with the VPS

Bring to the six-Worker edition what it does not have yet:

- encrypted backups and restore;
- Telegram alerts;
- MCP and new API tokens;
- client-eye tunnel checks;
- node and panel updates from the admin;
- live node logs, an Own site decoy for a node, and WARP registration.

### Install from cloud-init

An unattended install of the panel and of a node from a cloud server's user-data, with ready examples for common clouds.

### The doctor checks security updates

A doctor item that warns when the server's automatic security updates are off, with a fix that turns them on.

## Later

Planned, but not next in the queue.

### Community routing lists

Ready rule sets maintained by the community (for Russia: a full list of local sites for "direct", and a mode for mobile whitelists), updated by themselves.

### Any geosite or geoip category in a split rule

The split-rule editor suggests every category of the lists, not only countries.

### More protocols

Candidates: TUIC, NaiveProxy and MASQUE. Each plugs into the same subscription link through the protocol contract.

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

- Client-eye checks skip VLESS when the node agent does not report the required capability. Agents before v0.1.34 have no VLESS engine; TLS profiles also require `vless-tls/1` (v0.1.36 or later).
- **Check ports** looks from one vantage point: another node of the fleet or the panel host. On VLESS ports it runs a TLS handshake with the expected name, not a REALITY handshake.
- The SSH installation logs in with the panel's own key, a password, or once with the owner's own private key, and the node card manages `authorized_keys`. Closing password login in sshd and rotating the panel's key are not there yet. See [Install a node over SSH](Install-a-node-over-SSH).
- MCP can now create and update profiles and deploy them to nodes and groups with the owner's approval; create groups in the admin first.
- Backups go to Cloudflare R2 or to a file on the owner's computer. Restore is in the VPS edition (the panel and the installer); the Cloudflare edition keeps its data in D1 and has no restore yet.
- The panel does not create a Cloudflare account, a bucket or a token: you supply a bucket-scoped token with read, write and delete access.
- The Cloudflare edition is a preview, not yet tried on a real Cloudflare account: some features are not available in it yet (see [the list](Install-the-Cloudflare-edition#not-available-in-this-edition-yet)), and a fleet cannot be moved between it and a VPS panel.
- A device ID is what the app reports. Blocking refuses that ID; an app that reports another ID is a new device and takes a free place. To cut off a link that was passed on, issue a new link as well.
- **Speed per person** is per node, so a person on two nodes at once can get up to twice the limit. Node agents before v0.1.39 hold each device to the smaller of the two limits.
- In the Cloudflare edition the digest of what was sent to a node must fit one D1 row (2 MB), about 38,000 credentials per node. See [the limits of this edition](Install-the-Cloudflare-edition#not-available-in-this-edition-yet).
- sing-box JSON has no XHTTP and cannot pin a self-signed Hysteria2 certificate; Gecko and AmneziaWG go out only in Mihomo YAML. A server a format cannot carry is left out of that format. See [What works where](Subscriptions#what-works-where).
- The country check looks from a few probes, not from every network, and the block lists cover Russia only. `listed` means the address is in a registry, not that its traffic is cut.
- Some defaults are country-specific (Yandex DNS for Russia, AliDNS and DNSPod for China, the doctor's control domains, split-DNS presets); all of them are settings.

---

<sub>[Edit this page](https://github.com/Mistgate/mistgate/edit/main/docs/en/roadmap/status.md) · [View on mistgate.app](https://mistgate.app/roadmap/status/)</sub>
