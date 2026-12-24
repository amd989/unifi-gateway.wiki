## How the Gateway Lite emulation works

By default (`device = UXG`) the daemon poses as a UniFi Gateway Lite, a supported UniFi OS gateway, and the controller provisions it with the UniFi OS ("udapi")
config format instead of the USG one.

In Docker, the default `UNIFI_GW_MODEL` does all of this (see [Choosing the emulated model](Emulated-Model)).
In a config file:

```ini
[gateway]
device = UXG
device_display = Gateway Lite
# use the version the controller lists as current for UXG, or it shows an Update button
firmware = 6.0.17.36539
# Gateway Lite ports: eth0 = LAN, eth1 = WAN (optional per port: "mac", "port_idx", "media", "speed" in Mb/s)
ports = [ { "ifname": "eth0", "name": "LAN", "type": "lan", "realif": "br-lan" },
          { "ifname": "eth1", "name": "WAN", "type": "wan", "realif": "wan" } ]
```

For any model that isn't `UGW*`, the complete inform also carries:

- `port_table`: one entry per configured port with `port_idx` and `name` = the emulated ifname, plus live counters
  and rates (`rx_bytes-r`/`tx_bytes-r` in bytes/s, `rx_rate`/`tx_rate` in bits/s). Without it the controller logs
  `Could not find port information for NetworkConf interface eth1` and sends no interfaces or DHCP config. The WAN
  entry becomes the controller's WAN stats (throughput, "Down/Up Activity"). Speed is the detected link speed
  (psutil), or the port's `speed`; the media follows from it (`FE`, `GE`, `2.5GE`, `10GE`) unless `media` is set.
- `port_table[].mac_table` on the LAN port: the connected clients. The controller reads the USG's `host_table` for the
  USG only; without this list it shows every client as offline.
- `uptime_stats.WAN`: uptime, availability and latency from the ping to `ping_target`. The controller marks the
  WAN online when `uptime > 0`, and takes latency/availability from the first `alerting_monitors` entry. The UI's
  "Connection" is Excellent at availability 100 and latency < 50 ms, and Failed when those values are missing.
- `udapi_version.versionDetail`: the udapi features the "firmware" supports (`services/dhcpServers`, `interfaces`,
  `vlans`, ...). It affects which config sections the controller sends: with every feature reported (together with
  `udapi_caps`), Network 10.6.109 added sections such as `sla/monitors` and `firewall/mangle`. It isn't a strict
  filter, though: some, such as `firewall/nat`, are sent even when not listed. For features left out the controller
  logs `UDAPI feature … is defined, but is not supported by firmware`.
- `leaseExpiry` per `ipv4_active_leases` entry, and `active_dhcp_lease_count` on the LAN `network_table` entry.

The config arrives as `setparam` → `system_cfg`, a JSON string `{"udapi": {...}, "ubntconf": "..."}`.
`udapi.services.dhcpServers[]` holds each network's pool, lease time, DNS, domain, options and
`staticLeases[{"id": MAC, "addresses": [IP]}]`. It's recorded in `unhandled_commands.json` and contains secrets
(tokens, certificates, password hashes). Moving an existing USG to UXG means forgetting the device and adopting
it again.

Tested against self-hosted UniFi Network 10.1.89 and 10.6.109. It has also been used on UniFi OS Server with 10.6.109,
where a [duplicate WAN network](Duplicate-WAN-Network) had to be removed. On Network 11,
only the RouterOS collector has been used (11.1).

## Architecture

| Module | Purpose |
|---|---|
| `unifi_gateway.py` | Entry point, inform loop, controller response handling, adoption |
| `unifi_protocol.py` | TNBU binary protocol: AES-CBC/GCM encryption, zlib/snappy compression, JSON payload construction |
| `collectors/` | Data collection: one collector per platform (Linux, OpenWrt, FreeBSD, OPNsense, pfSense) on a shared psutil base, plus `opnsense-api` and `routeros`, which read OPNsense and MikroTik routers over their REST APIs from another host |
| `provisioners/` | Applies controller settings to the router: the optional [OpenWrt DHCP sync](OpenWrt-DHCP-Sync) |
| `datacollector.py` | Compatibility wrapper around `collectors/` |
| `tools.py` | Helper functions for building `if_table` and `network_table` structures |
| `tlv.py` | TLV encoding for UDP discovery packets |
| `daemon.py` | Unix daemon (double-fork, PID file) |
