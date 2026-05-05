# frpSetter

A small, opinionated, **container-based** installer and manager for
[frp](https://github.com/fatedier/frp) (the `frps` server and `frpc`
client). It runs frp in Docker, keeps configuration and runtime cleanly
separated, and only opens the ports you explicitly approve.

It is intentionally written in plain bash, split into short modules, so
it is easy to read, audit and extend.

## Highlights

- **Interactive setup** — guides you through configuring either an
  `frps` server or an `frpc` client.
- **Pinned or latest versions** — pick any tag of
  [`snowdreamtech/frps`](https://hub.docker.com/r/snowdreamtech/frps) /
  [`snowdreamtech/frpc`](https://hub.docker.com/r/snowdreamtech/frpc),
  default `latest`.
- **`install` / `update` / `uninstall`** lifecycle.
- **Crash-safe** — containers run with `--restart unless-stopped`, so a
  segfault or an OS reboot brings the service straight back.
- **Data ≠ runtime** — config and state live in `/opt/frpSetter/`,
  outside any container, so the container is fully disposable.
- **Cross-distro** — auto-installs Docker via `apt` (Ubuntu / Debian) or
  `dnf` / `yum` (RHEL / Rocky / Alma / CentOS / Fedora).
- **Safe by default** — only the ports you list are published; the
  container is read-only, drops all Linux capabilities, denies privilege
  escalation, and only mounts the single config file (read-only).

## Layout

```
/root/utilities/frpSetter/        # source tree (read-only at runtime)
├── frpSetter                     # the entire tool — one self-contained script
└── README.md
```

The script is a single file divided into clearly labelled sections
(constants, logging, prompts, state, install/update/uninstall, setup
wizard, service lifecycle, CLI dispatcher) so it stays easy to audit
and edit.

`install` creates the runtime tree:

```
/opt/frpSetter/
├── data/
│   ├── frps/frps.toml            # generated server config (chmod 600)
│   └── frpc/frpc.toml            # generated client config (chmod 600)
├── state/settings.env            # role, version, ports, token (chmod 600)
└── logs/
```

The CLI is installed as a symlink: `/usr/local/bin/frpSetter`.

## Usage

```bash
# 1. one-time install (registers the CLI, ensures Docker is present)
sudo /root/utilities/frpSetter/frpSetter install

# 2. configure a server or client (interactive wizard)
sudo frpSetter setup

# 3. day-to-day
sudo frpSetter status
sudo frpSetter logs
sudo frpSetter restart
sudo frpSetter config

# 4. upgrade / downgrade frp
sudo frpSetter update         # prompts for a tag, e.g. 0.58.1 or latest

# 5. remove everything (with confirmation)
sudo frpSetter uninstall
```

## Server example

```
$ sudo frpSetter setup
Select role [1]: 1
frp version [latest]:
frps bind port [7000]:
Enable web dashboard? [Y/n] y
Dashboard port [7500]:
Dashboard user [admin]:
Dashboard password (empty = auto-generate):
Auth token shared with clients (empty = auto-generate):
Extra ports to expose (space separated, empty = none): 6000 6001
```

After the wizard finishes, only `7000/tcp+udp`, `7500/tcp`, `6000/tcp+udp`
and `6001/tcp+udp` are published from the container — nothing else.

## Client example

```
$ sudo frpSetter setup
Select role [1]: 2
frp version [latest]:
Server address (frps host): tunnel.example.com
Server port [7000]:
Auth token (must match server): <paste token>
Use host networking? (recommended for forwarding host services) [Y/n] y
Proxy name (empty to finish): ssh
Type (tcp/udp) [tcp]:
Local target IP [127.0.0.1]:
Local target port: 22
Remote port on server: 6000
Proxy name (empty to finish):
```

## Updating to a specific frp version

```bash
sudo frpSetter update
# Target frp version (e.g. 0.58.1, or 'latest') [latest]: 0.58.1
```

## Pulling images on networks that can't reach Docker Hub

`frpSetter` pulls the image with a fallback chain so a host with no
direct connectivity to `docker.io` can still bring up frp:

1. **Direct pull** from `docker.io`. If `/etc/docker/daemon.json`
   contains `registry-mirrors`, the daemon already uses them
   transparently — this single step covers the "configure a daemon
   mirror" remediation.
2. **Mirror prefixes.** On failure, each mirror in the list is tried
   as `<mirror>/snowdreamtech/frps:<tag>`. On the first success, the
   pulled image is re-tagged back to the canonical name so the rest
   of the workflow (`run`, `update`, state) is mirror-agnostic.
3. **Local fallback.** If every pull fails but the image already
   exists locally (e.g. you sideloaded it with
   `docker save | docker load`), it is used as-is and a warning is
   printed.
4. Only if none of the above works does the command fail, with a hint
   listing what was tried.

The built-in mirror list is intentionally short and may go stale; you
can override it per-host without editing the script:

```bash
# space-separated mirror hosts; scheme/trailing slash optional
sudo FRP_IMAGE_MIRRORS="my.private.registry.example docker.m.daocloud.io" \
     frpSetter setup
```

For air-gapped hosts, sideload the image once and let step 3 handle it:

```bash
# on a connected host:
docker pull snowdreamtech/frps:latest
docker save snowdreamtech/frps:latest | gzip >frps.tar.gz

# on the target:
zcat frps.tar.gz | sudo docker load
sudo frpSetter setup    # pulls fail, local image is used automatically
```

## Uninstall

```bash
sudo frpSetter uninstall
```

You will be asked separately whether to:

1. remove the containers (always, on confirmation),
2. delete the pulled Docker images,
3. delete `/opt/frpSetter` (config + state).

## Security notes

- The container runs `--read-only`, with `--cap-drop ALL` plus only
  `SETUID` and `SETGID` added back, `--security-opt no-new-privileges`,
  and a 16 MiB tmpfs mounted at `/tmp`. The two restored capabilities
  are needed by the upstream image's `su-exec` entrypoint to drop from
  root to the unprivileged `frp` user at startup; once that drop is
  done, the running `frps`/`frpc` process holds an empty effective set
  on a non-root uid. Every other capability — `NET_ADMIN`, `NET_RAW`,
  `SYS_*`, `DAC_*`, `CHOWN`, … — stays dropped.
- Only the chosen config file is bind-mounted into the container, and
  only as read-only. The container has no view of the host filesystem.
- Auto-generated tokens / dashboard passwords are 32 / 16 characters
  drawn from `/dev/urandom`. The state file containing them is
  `chmod 600` and owned by root.
- For `frps`, only the bind port, optional dashboard port, and ports
  you explicitly listed under "Extra ports to expose" are published.
- For `frpc`, no inbound ports are opened; the container only makes
  outbound connections to your server.

## Requirements

- Linux with systemd (Ubuntu 20.04+, Debian 11+, RHEL/Rocky/Alma 8+,
  Fedora 36+).
- Bash 4+.
- Internet access to the Docker registry on first install / update.

## License

MIT.
