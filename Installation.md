Packages are served from [packages.alejandro.md](https://packages.alejandro.md/index.html). One setup script detects your package manager
and adds the repository.

> **Installed from `amd989.github.io/unifi-gateway`?** On Debian, RHEL/Rocky/Fedora and FreeBSD, a normal upgrade
> brings you to the current version and switches you to the new repository. On OpenWRT, run the setup script below.

## Debian (apt)

Debian 12 (bookworm) and 13 (trixie), on amd64, arm64 and armhf:

```bash
curl -fsSL https://packages.alejandro.md/setup.sh | sudo sh
sudo apt install unifi-gateway
```

On other releases, Ubuntu included, download the `.deb` from [Releases](https://github.com/amd989/unifi-gateway/releases).

## RHEL / Rocky / Fedora (dnf)

```bash
curl -fsSL https://packages.alejandro.md/setup.sh | sudo sh
sudo dnf install unifi-gateway
```

## FreeBSD / OPNSense / pfSense (pkg)

As root:

```bash
fetch -qo - https://packages.alejandro.md/setup.sh | sh
pkg install unifi-gateway
```

The FreeBSD repository isn't signed, so `pkg` can't verify its packages.

## OpenWRT

Use 0.5.2 or newer: `opkg` and `apk` reject the packages of earlier releases. They ship pure Python source and take
`python3`, `python3-psutil` and `python3-cryptodome` from the OpenWRT feeds, which keeps the package itself tiny.

```bash
wget -qO - https://packages.alejandro.md/setup.sh | sh

# OpenWRT 25.12+ (apk)
apk add unifi-gateway

# OpenWRT pre-25.12 (opkg)
opkg install unifi-gateway
```

## Docker

```bash
docker pull ghcr.io/amd989/unifi-gateway:latest
docker compose up -d
```

See [Docker](Docker) for details. To run in Docker on a separate machine against an OPNsense
router (no install on the router), see [Deploy with Docker against OPNsense](OPNsense-with-Docker).

## Standalone Binaries

Pre-built binaries are also available from [Releases](https://github.com/amd989/unifi-gateway/releases) if you prefer manual installation.

| Platform | Binary |
|---|---|
| Linux x86_64 | `unifi-gateway-linux-amd64` |
| Linux ARM64 | `unifi-gateway-linux-arm64` |
| Linux ARMv7 | `unifi-gateway-linux-armhf` |
| FreeBSD x86_64 | `unifi-gateway-freebsd-amd64` |

## From Source

```bash
pip install -r requirements.txt
```

## Configuration file

Packages create the config from a sample on first install. Edit it, then [adopt and start](Getting-Started):

| Platform | Config file |
|---|---|
| Debian, RHEL/Rocky/Fedora, OpenWRT | `/etc/unifi-gateway/unifi-gateway.conf` |
| FreeBSD, OPNSense, pfSense | `/usr/local/etc/unifi-gateway/unifi-gateway.conf` |
| From source | `conf/unifi-gateway.conf` (copy `conf/unifi-gateway.sample.conf`) |

## Service Management

Packages automatically install and enable the service. After configuring, just start it:

| Platform | Start | Logs |
|---|---|---|
| systemd (Debian/Ubuntu/RHEL) | `sudo systemctl start unifi-gateway` | `journalctl -u unifi-gateway -f` |
| rc.d (FreeBSD/OPNSense) | `sudo service unifi_gateway start` | `tail -f /var/log/unifi-gateway.log` |
| procd (OpenWRT) | `/etc/init.d/unifi-gateway start` | `logread -e unifi-gateway` |

Updates are handled by your package manager: `apt upgrade`, `dnf upgrade`, or `pkg upgrade`. On OpenWRT, use
`apk upgrade unifi-gateway` (25.12+) or `opkg upgrade unifi-gateway`.
