What `platform = opnsense-api` reads, and its settings. For the setup, see [OPNsense with Docker](OPNsense-with-Docker).

## Endpoints and privileges

| Data | Endpoint | Privilege |
|---|---|---|
| Interfaces, MACs, IPv4 and global IPv6 addresses, gateways, link speed, counters | `/api/interfaces/overview/interfaces_info/1` | Status: Interfaces |
| WAN latency and packet loss (dpinger) | `/api/routes/gateway/status` | System: Gateways |
| Neighbors | `/api/diagnostics/interface/get_arp` | Diagnostics: ARP Table |
| DHCP leases (Kea / Dnsmasq / ISC plugin) | `/api/kea/leases4/search`, `/api/dnsmasq/leases/search`, `/api/dhcpv4/leases/search_lease` (or `searchLease` on older releases) | Services: DHCP: Kea(v4) / Services: Dnsmasq DNS/DHCP: Settings / the ISC DHCPv4 leases page |
| Client names from Kea reservations, for leases without a hostname (every 5 min) | `/api/kea/dhcpv4/search_reservation` | Services: DHCP: Kea(v4) |
| Uptime, memory, hostname | `/api/diagnostics/system/system_time`, `system_resources`, `system_information` | Lobby: Dashboard |
| CPU (sampled every `cpu_interval`, default 60 s) | `/api/diagnostics/activity/get_activity` | Diagnostics: System Activity |
| WireGuard users (only with `wireguard` set) | `/api/wireguard/service/show` | the WireGuard *status* page |
| Traffic per client (only with `client_traffic` on) | `/api/diagnostics/networkinsight/get_metadata`, `top/FlowSourceAddrTotals/…` | Diagnostics: Network Insight |

OPNsense privileges are per page, not read-only: some of these (Kea, Gateways) also allow changes through
the API. Only grant the DHCP privilege for the server you use, and keep the key secret.
A 401 or 403 is logged as an error naming the endpoint.

## Options

Options go in an `[opnsense]` section (see [`conf/unifi-gateway.opnsense.sample.conf`](https://github.com/amd989/unifi-gateway/blob/master/conf/unifi-gateway.opnsense.sample.conf)) or environment variables:

| Key | Env | Default | Description |
|---|---|---|---|
| `api_url` | `OPNSENSE_API_URL` | *(required)* | e.g. `https://192.168.1.1` |
| `api_key_file` | `OPNSENSE_API_KEY_FILE` | | The `apikey.txt` OPNsense downloads (`key=` and `secret=` lines) |
| `api_key` / `api_secret` | `OPNSENSE_API_KEY` / `OPNSENSE_API_SECRET` | | API key pair, instead of `api_key_file` |
| `api_secret_file` | `OPNSENSE_API_SECRET_FILE` | | Read the secret alone from a file (Docker secrets), with `api_key` |
| `cert_sha256` | `OPNSENSE_CERT_SHA256` | | SHA-256 fingerprint of OPNsense's certificate: trust exactly that one (for the self-signed GUI cert) |
| `verify_ssl` | `OPNSENSE_VERIFY_SSL` | `true` | `true`, `false` (logs a warning), or a path to a CA/cert file. Ignored when `cert_sha256` is set |
| `allow_http` | `OPNSENSE_ALLOW_HTTP` | `false` | Accept an `http://` URL (the key is then sent unencrypted) |
| `timeout` | `OPNSENSE_TIMEOUT` | `10` | HTTP timeout in seconds. After a connection failure the rest of that cycle's calls are skipped |
| `dhcp_backend` | `OPNSENSE_DHCP_BACKEND` | `auto` | `auto`, `kea`, `dnsmasq`, `isc`, `none` |
| `wan_gateway` | `OPNSENSE_WAN_GATEWAY` | *(WAN's gateway)* | Gateway name whose dpinger delay is the reported latency |
| `latency_source` | | `gateway` | `gateway` (dpinger) or `ping` (from the container) |
| `nameservers` | `OPNSENSE_NAMESERVERS` | *(DNS received on WAN, else LAN IP)* | Comma-separated |
| `wireguard` | `OPNSENSE_WIREGUARD` | *(off)* | WireGuard devices whose users to show, e.g. `wg1` or `wg1,wg2`. Each is matched to the UniFi server with the same port; `wg1=2` picks UniFi's server 2 instead. See [WireGuard users](OPNsense-Networks-VPN-and-Traffic#showing-opnsense-wireguard-users-in-unifi) |
| `client_traffic` | `OPNSENSE_CLIENT_TRAFFIC` | `false` | Show each client's traffic, from OPNsense's NetFlow data. See [client traffic](OPNsense-Networks-VPN-and-Traffic#showing-client-traffic-in-unifi) |
| `cpu_interval` | | `60` | Seconds between CPU samples (runs `top` on OPNsense for ~2 s); `0` disables |
