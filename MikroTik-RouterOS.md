RouterOS can't run the daemon itself, so `platform = routeros` runs it on another host (or in a container) and reads
everything from the router's REST API (RouterOS 7.1+). The router keeps doing all routing: the collector only reads,
and controller-pushed config is recorded, never applied to the router.

This needs a release newer than 0.6.0.

## 1. Create a read-only user

Allow it only from the daemon host:

```
/user group add name=unifi-gw-ro policy=read,api,rest-api,test,!web,!local,!telnet,!ssh,!ftp,!reboot,!write,!policy,!password,!sniff,!sensitive,!romon,!winbox
/user add name=unifi-gw group=unifi-gw-ro address=<daemon-host-ip>/32 password=<password>
```

`test` is only for `/rest/ping` (WAN latency and loss are measured from the router itself). RouterOS logs every REST
login under the `account` topic; you can send that topic to its own memory action to keep the main log readable.

## 2. Turn on HTTPS for the API

The service is `www-ssl`. Plain `http://` (`www`) sends the password in the clear and is refused unless
you set `allow_http = true`. A self-signed certificate is fine when you pin it:

```
/certificate add name=rest-api common-name=192.168.88.1 subject-alt-name=IP:192.168.88.1 key-usage=digital-signature,key-encipherment,tls-server
/certificate sign rest-api
/ip service set www-ssl certificate=rest-api address=<daemon-host-ip>/32 disabled=no
```

Its SHA-256 fingerprint, for `cert_sha256`:

```bash
openssl s_client -connect 192.168.88.1:443 </dev/null 2>/dev/null | openssl x509 -noout -fingerprint -sha256
```

## 3. Configure

Start from [`conf/unifi-gateway.routeros.sample.conf`](https://github.com/amd989/unifi-gateway/blob/master/conf/unifi-gateway.routeros.sample.conf):

```ini
[gateway]
platform = routeros
ping_target = 1.1.1.1
# realif = RouterOS interface names. "speed" (Mb/s) is optional; without it ethernet ports report the negotiated rate.
ports = [ { "ifname": "eth0", "name": "LAN", "type": "lan", "realif": "bridge" },
          { "ifname": "eth1", "name": "WAN", "type": "wan", "realif": "ether1" } ]

[routeros]
url = https://192.168.88.1
username = unifi-gw
password_file = /run/secrets/routeros-password
# the self-signed certificate's fingerprint, from step 2
cert_sha256 = AB:CD:...
```

Keep comments on their own lines: the config file doesn't support them after a value. In Docker, use the environment
variables instead:

| `[routeros]` key | Env | Default | Description |
|---|---|---|---|
| `url` | `ROUTEROS_URL` | *(required)* | e.g. `https://192.168.88.1` |
| `username` | `ROUTEROS_USERNAME` | *(required)* | The user from step 1 |
| `password` / `password_file` | `ROUTEROS_PASSWORD` / `ROUTEROS_PASSWORD_FILE` | *(one is required)* | The password, or a file that contains it |
| `cert_sha256` | `ROUTEROS_CERT_SHA256` | | Fingerprint of the router's certificate: trust exactly that one |
| `verify_ssl` | `ROUTEROS_VERIFY_SSL` | `true` | `true`, `false`, or a path to a CA/cert file. Ignored when `cert_sha256` is set |
| `allow_http` | `ROUTEROS_ALLOW_HTTP` | `false` | Accept an `http://` URL, only for a link that is otherwise protected |
| `timeout` | `ROUTEROS_TIMEOUT` | `10` | Seconds per request |
| `latency_source` | `ROUTEROS_LATENCY_SOURCE` | `router` | `router` pings from the router, `host` from the daemon's host |
| `nameservers` | `ROUTEROS_NAMESERVERS` | *(the router's, else its LAN IP)* | Comma-separated |

For a PPPoE WAN, use the PPPoE interface as `realif` and add `"mac"` to that port (the MAC of the ethernet port under
it), because PPPoE interfaces don't have one. The router pings `1.1.1.1` unless `ping_target` is set.

Then adopt it as in [Getting Started](Getting-Started#2-adopt-to-controller), or set `UNIFI_ADOPT_URL` in Docker.

`lan_ip` and `lan_mac` default to the first LAN port's address and MAC once the router answers, so the controller's
topology shows the router as the gateway. Uptime and hostname are the router's (`/system/resource`,
`/system/identity`), not the daemon host's.

If the WAN port has several addresses (for example a static one to reach a bridged modem), the one whose subnet holds the
default gateway is used, else the one from DHCP, else the first.

## What it reads

Per cycle (interfaces are read once and shared): per-port counters and rates, MACs, link state (`running`),
addresses, the WAN default gateway from the **main** routing table only (a VPN table's default route is ignored), bound
DHCP leases and ARP neighbors (the last answer is kept if a call fails), CPU and memory. Negotiated link rates
(`/interface/ethernet/monitor`) are read every minute and DNS servers and hostname hourly. Tested with an RB5009
(RouterOS 7.25) emulated as a Gateway Lite on UniFi Network 10.6 and 11.1.
