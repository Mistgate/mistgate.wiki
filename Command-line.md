*Every command of mistgate and mistgate-node with its flags, environment variables, defaults and examples.*

- **Two binaries.** `mistgate` is the panel, `mistgate-node` is the node agent. Both take a command, then flags.
- **A flag beats a variable.** Many flags fall back to an environment variable; the flag on the command line wins.
- **Help for a command.** `<command> -h` prints the flags of a command.

Mistgate has two binaries: `mistgate` is the panel, `mistgate-node` is the node agent. Both take a command and then flags. Flags can be written with one dash or two (`-data-dir` or `--data-dir`); this page uses two. `<command> -h` prints the flags of a command.

Many flags fall back to an environment variable. A flag given on the command line wins over the variable. Every flag and variable of `serve` and `setup` is also described, with the layout of the data directory, in [Configuration](Configuration).

*Where to go*

## Parts of the page

- [Panel commands](Panel-commands): the commands of `mistgate`: serve, setup, backup, auth, admin-address, mcp, release, edge and version
- [Node agent commands](Node-agent-commands): the commands of `mistgate-node` with their flags and environment variables

## Next

- [Configuration](Configuration): the flags of serve and setup, the data directories
- [Install the panel](Install-the-panel): the commands at work
- [Admin API](Admin-API): the same from scripts

---

<sub>[Edit this page](https://github.com/Mistgate/mistgate/edit/main/docs/en/reference/cli.md) · [View on mistgate.app](https://mistgate.app/reference/cli/)</sub>
