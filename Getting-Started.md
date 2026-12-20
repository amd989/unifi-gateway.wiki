For an emulator that runs **on the router itself**. To run it on another machine against OPNsense, see [OPNsense with Docker](OPNsense-with-Docker) instead.

[Install it](Installation) first.

## 1. Configure

Edit the [config file](Installation#configuration-file). From source, copy the sample first:

```bash
cp conf/unifi-gateway.sample.conf conf/unifi-gateway.conf
```

```ini
[gateway]
# Map the Gateway Lite's ports to your real system interfaces: eth0 = LAN, eth1 = WAN
ports = [ { "ifname": "eth0", "name": "LAN", "type": "lan", "realif": "br-lan" }, { "ifname": "eth1", "name": "WAN", "type": "wan", "realif": "eth0" } ]

# Your LAN-side IP and MAC (how the controller identifies this device)
lan_ip = 192.168.1.1
lan_mac = aa:bb:cc:dd:ee:ff
```

The `realif` values must match your actual system interface names (check with `ip link` on Linux or `ifconfig` on FreeBSD).
`ifname` is the emulated port, so it stays `eth0` for the LAN and `eth1` for the WAN whatever your interfaces are called.
An existing USG setup (`device = UGW3`) has them the other way round: `eth0` is the WAN and `eth1` the LAN.

## 2. Adopt to controller

Installed from a package:

```bash
sudo env UNIFI_GW_CONFIG=/etc/unifi-gateway/unifi-gateway.conf unifi-gateway set-adopt -s http://your-controller:8080/inform
```

On FreeBSD, OPNSense and pfSense the config is `/usr/local/etc/unifi-gateway/unifi-gateway.conf`. Leave out `sudo` where you are already root, as on OpenWRT.

From source:

```bash
python unifi_gateway.py set-adopt -s http://your-controller:8080/inform
```

The first run sends a discovery inform. Go to the UniFi Controller UI, find the new Gateway Lite, and click **Adopt**. Then run the same `set-adopt` command again to complete the handshake.

## 3. Run

Installed from a package, start the [service](Installation#service-management). From source:

```bash
# Foreground (recommended for initial testing)
python unifi_gateway.py run

# Background daemon (Linux only)
python unifi_gateway.py start

# Stop / restart
python unifi_gateway.py stop
python unifi_gateway.py restart
```

## Platform Setup

### OpenWRT

The daemon works with OpenWRT's default dnsmasq DHCP server. Typical interface mapping:

```ini
ports = [ { "ifname": "eth0", "name": "LAN", "type": "lan", "realif": "br-lan" }, { "ifname": "eth1", "name": "WAN", "type": "wan", "realif": "eth0" } ]
```

DHCP leases are auto-detected at `/tmp/dhcp.leases`.

### OPNSense (FreeBSD)

The daemon auto-detects FreeBSD and uses `arp -an` for the neighbor table, `netstat -rn` for routing. It supports KEA DHCP (OPNSense's default DHCP server) with auto-detection of the lease file at `/var/db/kea/kea-leases4.csv`.

Typical interface mapping (check your interfaces with `ifconfig`):

```ini
ports = [ { "ifname": "eth0", "name": "LAN", "type": "lan", "realif": "vmx1" }, { "ifname": "eth1", "name": "WAN", "type": "wan", "realif": "vmx0" } ]
dhcp_lease_file = /var/db/kea/kea-leases4.csv
dhcp_lease_format = kea
```

Recommended setup using a Python virtual environment:

```bash
python3 -m venv /opt/unifi-gateway/venv
/opt/unifi-gateway/venv/bin/pip install -r requirements.txt
/opt/unifi-gateway/venv/bin/python unifi_gateway.py set-adopt -s http://your-controller:8080/inform
/opt/unifi-gateway/venv/bin/python unifi_gateway.py run
```

### OPNsense, remotely via the REST API

To run the emulator in Docker on another machine and read OPNsense over its API instead of installing it
on the router, see [Deploy with Docker against OPNsense](OPNsense-with-Docker).

### pfSense (FreeBSD)

Same as OPNSense but uses ISC dhcpd instead of KEA:

```ini
dhcp_lease_file = /var/dhcpd/var/db/dhcpd.leases
dhcp_lease_format = isc
```

### Generic Linux (Debian, Ubuntu, etc.)

Works out of the box. Uses `/proc/net/dev` for multicast counters, `/proc/net/route` for default gateway, and `/etc/resolv.conf` for nameservers.

## Speed Test

The controller can trigger speed tests. Install `speedtest-cli` for this to work:

```bash
pip install speedtest-cli
```

Results are saved to `speedtest.json` and reported in the next inform cycle.
