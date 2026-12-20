With `platform = opnsense-api` the emulator reads everything from the OPNsense REST API, so it runs in
a container on any Docker host (NAS, home server, VM, Raspberry Pi, Dokploy) instead of on the router. It only
makes outbound HTTP(S) calls, to the OPNsense API and to the controller's `/inform`, so it needs
**no host networking and no open ports**.

```
 Docker host                      OPNsense                    UniFi Network controller
 unifi-gateway  ──HTTPS GET /api/*──▶  web GUI / API
 container      ──HTTP POST /inform────────────────────────▶  shows a Gateway Lite
```

What you need:

- A Docker host with Compose v2, or a platform like Dokploy or Portainer, that can reach the OPNsense web GUI (its LAN address, e.g. `https://192.168.1.1`) and the controller's inform port (usually `8080`).
- A current OPNsense release. This was developed against the 26.x API; older releases may lack some endpoints (Dnsmasq DHCP leases, for example, only exist since Dnsmasq became a DHCP server). The endpoints used are listed under [OPNsense API reference](OPNsense-API-Reference).
- A UniFi Network controller, self-hosted or on a UniFi OS console, with **no real UniFi gateway** adopted on the same site.

**Already running the emulator on the router?** Both would report as the same gateway (they use the LAN's MAC), so
retire the old one first:

1. In the controller, remove (**forget**) the gateway, while the old emulator is still running if possible.
2. Uninstall the old emulator, on OPNsense with `service unifi_gateway stop` and then `pkg delete unifi-gateway`. Only
   disabling the service isn't enough: installing or upgrading the package enables it again. If you run it from source,
   remove whatever starts it.
3. Follow the steps below and adopt the new gateway. If the old one was a USG, also check for a
   [duplicate WAN network](Duplicate-WAN-Network).

## 1. Create an API user in OPNsense

1. **System → Access → Users → Add**. Name it, for example, `unifi-gateway`, set a long random password (it is never used to sign in), and save.
2. Edit the user, open **Effective Privileges → Edit**, and add:
   **Status: Interfaces**, **System: Gateways**, **Diagnostics: ARP Table**, **Lobby: Dashboard**,
   **Diagnostics: System Activity**, and the one for your DHCP server: **Services: DHCP: Kea(v4)**
   *or* **Services: Dnsmasq DNS/DHCP: Settings**. Save.
3. Under **API keys**, click **+**. Your browser downloads `apikey.txt`, which contains `key=` and `secret=`. Keep it safe: OPNsense won't show the secret again.

OPNsense privileges are per page, not read-only. The Kea and Gateways privileges also allow changes through
the API, so treat the key like a password. The emulator itself only makes GET requests.

## 2. The compose file

Everything is configured through environment variables, so this one file is the whole deployment. There's no
config file to copy over, and the adoption state goes in a named volume. Download
[`docker-compose.opnsense.yml`](https://github.com/amd989/unifi-gateway/blob/master/docker-compose.opnsense.yml) from the repository:

```bash
mkdir unifi-gateway && cd unifi-gateway
curl -fsSLo docker-compose.yml https://raw.githubusercontent.com/amd989/unifi-gateway/master/docker-compose.opnsense.yml
```

Its comments explain each variable. On Dokploy you can deploy straight from the repository, see [step 4](OPNsense-with-Docker#4-deploy).

## 3. The environment variables

Only the URLs, the API key and the certificate fingerprint are needed. This is the content for Dokploy's
**Environment** tab or a `.env` file next to the compose file:

```bash
OPNSENSE_API_URL=https://192.168.1.1
# the apikey.txt from step 1, mounted read-only (uncomment its line under volumes: in the compose file)
OPNSENSE_API_KEY_FILE=/run/secrets/opnsense-apikey.txt
OPNSENSE_CERT_SHA256=<fingerprint, see the certificate note below>
UNIFI_ADOPT_URL=http://192.168.1.10:8080/inform

# Optional
# OPNSENSE_API_KEY=<key>             # instead of OPNSENSE_API_KEY_FILE, with OPNSENSE_API_SECRET=<secret>
# UNIFI_GW_MODEL=usg                 # emulate a USG (deprecated) instead of a Gateway Lite
# OPNSENSE_DHCP_BACKEND=kea          # auto (default), kea, dnsmasq, isc, none
# OPNSENSE_WAN_GATEWAY=WAN_DHCP      # gateway name whose latency is reported
# OPNSENSE_WIREGUARD=wg1             # show WireGuard users in UniFi
# OPNSENSE_CLIENT_TRAFFIC=true       # show each client's traffic in UniFi
# UNIFI_GW_ISP_NAME="Your ISP"       # label shown for the WAN in UniFi
# UNIFI_GW_PORTS='[{"ifname":"eth0","name":"LAN","type":"lan","realif":"opt1"},{"ifname":"eth1","name":"WAN","type":"wan","realif":"wan"}]'
# UNIFI_GW_LAN_MAC=aa:bb:cc:dd:ee:ff # default: read from OPNsense's first LAN port
# UNIFI_GW_IMAGE=ghcr.io/amd989/unifi-gateway:X.Y.Z   # pin a release
# UNIFI_GW_LOG_LEVEL=DEBUG
```

- **Inform URL:** `http://<controller-ip>:8080/inform`, for both a self-hosted Network application and a UniFi OS console.
- **Ports:** by default WAN is OPNsense's `wan` interface and LAN is `lan`. To use other interfaces, set
  `UNIFI_GW_PORTS` and wrap the JSON in single quotes. `realif` is the device (`igc0`, `vlan01`) or identifier
  (`wan`, `lan`, `opt1`) shown in **Interfaces → Overview**; `ifname` is the UniFi side: `eth0` is the Gateway Lite's
  LAN and `eth1` its WAN. VLANs and other LANs don't need a port, see
  [Showing other OPNsense networks](OPNsense-Networks-VPN-and-Traffic#showing-other-opnsense-networks-vlans-dmz-in-unifi).
- **LAN IP and MAC:** if you don't set them, they're read from OPNsense's first LAN port at start. The controller
  identifies the gateway by that MAC.
- **HTTPS certificate:** OPNsense's web GUI uses a self-signed certificate by default, which fails the default
  `OPNSENSE_VERIFY_SSL=true`. Pin it instead: from the Docker host, run

  ```bash
  openssl s_client -connect 192.168.1.1:443 </dev/null 2>/dev/null | openssl x509 -noout -fingerprint -sha256
  ```

  and set `OPNSENSE_CERT_SHA256` to the fingerprint it prints (the whole line, or just the hex, colons or not). The emulator then talks only to a
  server with exactly that certificate, checked before the API key is sent, and the IP in the URL doesn't have to
  match the certificate. Replace it when the certificate changes (the log says `does not match the pinned
  SHA-256 fingerprint`). Alternatives: export the certificate (**System → Trust → Certificates**), mount it and set
  `OPNSENSE_VERIFY_SSL=/certs/opnsense.pem` (the host in the URL must then match it), or `OPNSENSE_VERIFY_SSL=false`,
  which logs a warning because anyone between the Docker host and the router could read the key.
- **Plain HTTP** (`http://` in `OPNSENSE_API_URL`) is refused, since the key would cross the network unencrypted.
  Set `OPNSENSE_ALLOW_HTTP=true` only if that link is protected some other way.
- **Redirects** to another host or port are refused rather than followed, so the key is never sent to a second
  server. If the log says `refused redirect`, put the final address in `OPNSENSE_API_URL`.
- Any `[opnsense]` option from the [reference](OPNsense-API-Reference) that isn't in the compose file can be
  added as an extra line under `environment:`.

### Optional features

- [Choosing the emulated model](Emulated-Model): Gateway Lite (default) or the deprecated USG.
- [VLANs and other networks, WireGuard users, and traffic per client](OPNsense-Networks-VPN-and-Traffic).

### Checking the API key

To check the key before deploying, from the Docker host:

```bash
curl -sS -u "<key>:<secret>" https://192.168.1.1/api/diagnostics/system/system_time
# {"uptime":"3 days, 04:12:33",...}   401 = wrong key/secret, 403 = missing privilege
```

Add `-k` if the certificate isn't set up yet.

## 4. Deploy

**Dokploy**

1. In a project, **Create Service → Compose**. As the source, either paste the [compose file](https://github.com/amd989/unifi-gateway/blob/master/docker-compose.opnsense.yml) (*Raw*), or
   connect this GitHub repository and set **Compose Path** to `./docker-compose.opnsense.yml`.
   The default, `./docker-compose.yml`, is the on-router setup (host networking, local interfaces) and won't
   work here: its log shows `Using platform collector: linux`.
2. In the service's **Environment** tab, paste the variables from step 3 and save.
3. Click **Deploy** and open **Logs**. Continue with step 5.

The service doesn't need a domain or published ports. Dokploy keeps the `unifi-gateway-data` volume across
redeploys.

**Plain Docker Compose** (Portainer stacks work the same way)

```bash
# in the folder with docker-compose.yml from step 2, with the variables saved as .env
chmod 600 .env
docker compose up -d && docker compose logs -f
```

## 5. Adopt in the controller

Adoption runs on its own:

1. The container announces itself and logs `Waiting for you to click Adopt in the controller`. It keeps running
   and checks again every 10 seconds.
2. In the controller, a new gateway (a Gateway Lite, or a USG if you chose that) appears as *Pending Adoption*. Click **Adopt**.
3. Within about 10 seconds the log shows `setparam received, device now adopted` and
   `Device adopted, starting inform loop`. The device key is saved in the `unifi-gateway-data` volume.

You can leave `UNIFI_ADOPT_URL` set: once the device is adopted it's ignored.

## 6. Check that it works

A healthy start looks like this:

```
INFO : unifi-gateway build 0468dd5, emulating UXG (Gateway Lite), firmware 6.0.17.36539
INFO : Using platform collector: opnsense-api
INFO : Using OPNsense DHCP backend: kea
INFO : lan_mac not set, using the OPNsense lan MAC aa:bb:cc:dd:ee:ff
INFO : Device adopted, starting inform loop (interval=10s)
```

The informs themselves only show at `UNIFI_GW_LOG_LEVEL=DEBUG`. In the controller, the gateway should show
WAN IP, throughput, latency and clients within a minute.

If something is missing or the log shows an error, see [Troubleshooting](Troubleshooting).

## 7. Updating and pinning

Dokploy: click **Deploy** again, which pulls the image anew. Compose: `docker compose pull && docker compose up -d`.

Tags: `:latest` is the newest release, `:X.Y.Z` / `:X.Y` a specific one. To pin a version, set
`UNIFI_GW_IMAGE=ghcr.io/amd989/unifi-gateway:X.Y.Z`.

Updating or recreating the container keeps the device adopted, as long as the `unifi-gateway-data` volume stays.

Not included: speed tests started from the controller need `speedtest-cli`, which the image doesn't contain.
They're logged as unavailable.
