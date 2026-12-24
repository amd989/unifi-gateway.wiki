## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `UNIFI_GW_CONFIG` | `conf/unifi-gateway.conf` | Path to config file |
| `UNIFI_GW_LOG_LEVEL` | `DEBUG` | Log level (DEBUG, INFO, WARNING, ERROR) |
| `UNIFI_GW_LOG_FILE` | *(stderr)* | Log to file instead of stderr |
| `UNIFI_GW_UNHANDLED_LOG` | `unhandled_commands.json` next to the config file | Where controller requests the daemon doesn't act on are recorded. The file can contain secrets |
| `UNIFI_ADOPT_URL` | *(none)* | Controller inform URL for automatic adoption on start |
| `UNIFI_ADOPT_KEY` | *(none)* | Auth key for auto-adoption (optional, rarely needed) |
| `UNIFI_GW_MODEL` | `uxg` for new installs | Emulated model preset: `uxg` (Gateway Lite) or `usg` (deprecated). Sets `device`, `device_display`, a starting `firmware` (kept once the controller upgrades it) and the default port layout |
| `UNIFI_GW_PLATFORM`, `UNIFI_GW_PORTS`, `UNIFI_GW_LAN_IP`, `UNIFI_GW_LAN_MAC`, `UNIFI_GW_HOSTNAME`, `UNIFI_GW_DEVICE`, `UNIFI_GW_DEVICE_DISPLAY`, `UNIFI_GW_FIRMWARE`, `UNIFI_GW_PING_TARGET`, `UNIFI_GW_ISP_NAME`, `UNIFI_GW_EXTRA_INFORM`, `UNIFI_GW_DISABLE_BROADCAST` | *(none)* | Override the matching `[gateway]`/`[global]` key on every start; blank values are ignored. With these, no config file is needed: a missing one is created with defaults. Adoption state (`is_adopted`, keys, `[provisioned]`) always stays with the daemon |

## Config File (`conf/unifi-gateway.conf`)

### `[global]`

| Key | Default | Description |
|---|---|---|
| `pid_file` | `unifi-gateway.pid` | PID file path for daemon mode |
| `disable_broadcast` | `True` | Disable UDP multicast discovery |

### `[gateway]`

| Key | Default | Description |
|---|---|---|
| `ports` | *(required)* | JSON list mapping UniFi ports to real interfaces. Optional per port: `mac` (overrides detection, e.g. for PPPoE interfaces without a MAC) |
| `lan_ip` | *(required)* | LAN IP address |
| `lan_mac` | *(required)* | LAN MAC address |
| `firmware` | `6.0.17.36539` | Reported firmware version |
| `device` | `UXG` | Device model string. `UGW3` (USG) is deprecated. An adopted config without this key is taken as a USG |
| `device_display` | `Gateway Lite` | Display name |
| `use_aes_gcm` | `False` | Use AES-GCM encryption (set by controller) |
| `hostname` | *(auto-detected)* | Override reported hostname |
| `dhcp_lease_file` | *(auto-detected)* | Path to DHCP lease file |
| `dhcp_lease_format` | `dnsmasq` | Lease format: `dnsmasq`, `isc`, or `kea` |
| `ping_target` | `ping.ubnt.com` | Host for latency measurement |
| `isp_name` | *(none)* | ISP shown for the WAN in UniFi (Gateway Lite only). It's only a label: nothing is looked up online |
| `speedtest_file` | `./speedtest.json` | Path to speedtest results JSON |
| `platform` | `auto` | Collector: `auto`, `linux`, `openwrt`, `opnsense`, `opnsense-api` (remote, see [OPNsense with Docker](OPNsense-with-Docker)), `routeros` (remote, see [MikroTik RouterOS](MikroTik-RouterOS)), `pfsense`, `freebsd`. Also sent as the platform string in discovery broadcasts |
| `extra_inform` | *(none)* | JSON object merged into every complete inform last (testing/overrides). An invalid value is logged and ignored |

### `[openwrt]`

DHCP from the controller, optional and off by default: see [OpenWrt DHCP Sync](OpenWrt-DHCP-Sync).

### `[opnsense]`

Reading OPNsense over its API: see [OPNsense API Reference](OPNsense-API-Reference#options).

### `[routeros]`

Reading a MikroTik router over its API: see [MikroTik RouterOS](MikroTik-RouterOS#3-configure).

### `[provisioned]`

Populated automatically by the controller after adoption. Do not edit manually.
