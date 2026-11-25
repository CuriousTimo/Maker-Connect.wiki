The Maker Connect hub in its own container (LXC) on a Proxmox VE server, set up with one line, the way the [community-scripts](https://community-scripts.org) do it. The script comes from this project's own GitHub, and nothing is reported anywhere.

## Install

In the **Proxmox shell** (the node's **Shell** in the web interface, as root), paste:

```sh
bash -c "$(curl -fsSL https://raw.githubusercontent.com/CuriousTimo/Maker-Connect/main/scripts/proxmox-hub.sh)"
```

It asks a few questions. Press Enter to keep a default:

| Question | Default |
|---|---|
| Container ID | the next free one |
| Host name | `maker-connect-hub` |
| CPU cores | 2 |
| Memory | 2048 MiB |
| Disk | 16 GB |
| Network bridge | `vmbr0` |
| Address | DHCP, or a static address with gateway and DNS server (default: the Proxmox host's) |
| Root password | none: the container's console then logs in as root by itself |
| Storage | for the container's disk, and for the Debian template |

Then it does the rest by itself, in a few minutes:

1. It fetches Proxmox's Debian 13 template, if it is not there yet.
2. It makes an **unprivileged** container, which starts when Proxmox starts.
3. Inside it, it installs:
   - **PostgreSQL 17** with **TimescaleDB 2.32.0**. The database only listens inside the container.
   - The database's roles and the database itself.
   - The **hub**, from the newest `hub-v…` [release](https://github.com/CuriousTimo/Maker-Connect/releases). It is used only when the release's signature holds; see [Updates](Updates#signed-releases).
   - A system service `maker-connect-hub`, which starts at boot.

At the end it shows the address, such as `http://192.168.1.50:8460`, and the **setup code**.

## First start

Open the address in a browser. Make the first account with the setup code. That account runs the server and owns the first space. Then add your machines: see [Getting Started](Getting-Started#2-add-a-machine).

Lost the code? In the container's console:

```sh
journalctl -u maker-connect-hub | grep "setup code"
```

## Update

In the **container's console** (the container's **Console** in Proxmox), type:

```sh
update
```

That runs the same line as the install. Inside the container it updates instead:

- Debian's packages. PostgreSQL and TimescaleDB stay at their versions.
- The hub, to the newest signed release. Before it replaces the hub, it dumps the database to `/var/backups/maker-connect/`; the last 3 dumps are kept.

The hub can also update itself from its **About** page ([Updates](Updates)). `update` covers the rest of the container as well.

## Where things are

Inside the container:

| What | Where |
|---|---|
| The hub, its files and its nightly dumps | `/var/lib/maker-connect/` |
| The database's address and password | `/etc/maker-connect/hub.env` (root only) |
| The service | `systemctl status maker-connect-hub`, its log `journalctl -u maker-connect-hub` |
| Dumps made by `update` | `/var/backups/maker-connect/` |

## Agents

Machines on USB stay on the computer they are plugged into, with the [agent](The-Agent) there. On the agent's page, set the hub's address to the container's new address.
