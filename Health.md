*The panel checks every profile as a real client, the agent of each node checks its own host, and alerts are built from both and from the state of the nodes.*

[![Health: the folded alerts, the doctor's one-click fix and the check turning green](https://raw.githubusercontent.com/Mistgate/mistgate/main/docs/images/video/health-poster-en.webp)](https://mistgate.app/video/health-en.mp4)

- [Client-eye checks](Client-eye-checks): The panel opens a tunnel to every profile on every node with a built-in client and asks two pages through it. Every 5 minutes, from the panel server.
- [Node doctor](Node-doctor): The agent of each node runs 26 checks of its own host. They only read; any change is a separate confirmed step. 30 seconds after connecting, then every 10 minutes.
- [Alerts](Alerts): An alert is a function of the current state: it opens for a new condition and closes when the condition is gone. Evaluated every 10 seconds.

*From the country*

## Country check

Whether the nodes open from inside a country (Russia by default) is checked by Globalping, the block lists, the TSPU probe, cheburcheck and bsbord, and has a section of its own in the admin, **Reachability**: see [Reachability](Reachability). Here, **Health → Checks** shows the verdict as its last column, *From Russia*, and the node page as a row.

![Two points of view on a node](https://raw.githubusercontent.com/Mistgate/mistgate/main/docs/en/diagrams/two-views.svg?sanitize=true)

*Roles*

## Who can do what

| Action | Owner | Helper | Read-only |
|---|---|---|---|
| See alerts, checks and doctor reports | yes | yes | yes |
| Mute or close an alert, Check now, Run again | yes | yes | no |
| This is normal for this node, Count it again | yes | yes | no |
| Apply a doctor fix | yes | no | no |

An API token with the operator profile can mute and close alerts, start checks and run the doctor. A doctor fix through a token is possible only via MCP, as a plan the owner approves (see [MCP](MCP-server)).

*Next*

## Next steps

- [Troubleshooting](Troubleshooting): Find the cause by the symptom: what you see and what to do.
- [Reachability](Reachability): How the nodes look from inside a person's country.
- [Telegram alerts](Telegram-alerts): Messages about new alerts in a chat.

---

<sub>[Edit this page](https://github.com/Mistgate/mistgate/edit/main/docs/en/operations/health.md) · [View on mistgate.app](https://mistgate.app/operations/health/)</sub>
