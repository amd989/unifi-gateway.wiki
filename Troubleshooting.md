Most of these are for the [OPNsense with Docker](OPNsense-with-Docker) setup, and "step" means a step of that guide.

For more detail in the log, set `UNIFI_GW_LOG_LEVEL=DEBUG`. Where to find it: [Service Management](Installation#service-management).

| Symptom | Cause |
|---|---|
| Gateway Lite adopted and reporting, but the Internet page lists the WAN twice, or there's no Internet page and the dashboard shows nothing about the gateway | a [duplicate WAN network](Duplicate-WAN-Network) left over from a USG |
| uptime, traffic or client statistics still empty right after adopting | the controller writes its statistics with a delay: the first ones take about 10 to 15 minutes |
| still shows as a USG after setting `UNIFI_GW_MODEL=uxg` | check the first log line, `unifi-gateway build <sha>, emulating …`. If it says `UGW3` or doesn't appear, the old image or compose file is still in use: redeploy (or update a pasted compose file). If it says `UXG`, the controller still has the adopted USG record for this MAC: forget it and delete the volume (see [Choosing the emulated model](Emulated-Model)) |
| the WAN1 panel shows your LAN IP and MAC, or the log warns `The WAN port is eth0, but the controller expects …` | the port layout doesn't match the model: the USG expects the WAN on `eth0`, the Gateway Lite on `eth1`. The default layouts follow `UNIFI_GW_MODEL` by themselves; if you set `UNIFI_GW_PORTS`, put the WAN on the port the model expects |
| `Using platform collector: linux`, then `No [gateway] ports configured` | Dokploy deployed `./docker-compose.yml` instead of `./docker-compose.opnsense.yml`: fix the Compose Path ([step 4](OPNsense-with-Docker#4-deploy)) |
| deploy fails: `required variable … is missing a value` | `OPNSENSE_API_URL` or `UNIFI_ADOPT_URL` isn't set ([step 3](OPNsense-with-Docker#3-the-environment-variables)) |
| `HTTP 401 - check api_key/api_secret` | wrong key or secret |
| `HTTP 403 - the API user lacks the privilege` | add the privilege for the endpoint named in the log ([step 1](OPNsense-with-Docker#1-create-an-api-user-in-opnsense)) |
| `CERTIFICATE_VERIFY_FAILED` / hostname mismatch | see the certificate note in [step 3](OPNsense-with-Docker#3-the-environment-variables) |
| `does not match the pinned SHA-256 fingerprint` | OPNsense's certificate changed (renewed or replaced): get the new fingerprint ([step 3](OPNsense-with-Docker#3-the-environment-variables)) |
| `is plain http` at start | use `https://`, or see the plain HTTP note in [step 3](OPNsense-with-Docker#3-the-environment-variables) |
| `refused redirect` | `OPNSENSE_API_URL` points at an address that redirects elsewhere: use the final one |
| `OPNsense API key and secret are required` / `is not an OPNsense API key file` | the key file isn't mounted at `OPNSENSE_API_KEY_FILE`, or it isn't the `apikey.txt` from [step 1](OPNsense-with-Docker#1-create-an-api-user-in-opnsense) |
| `No answer from the router API for over 90s` (or `… yet`): `reporting its links as down` | OPNsense isn't reachable; the controller shows the gateway's ports down until it is. Clients and the last addresses are kept |
| `LAN MAC not known yet` at first start | OPNsense wasn't reachable yet; adoption waits for it instead of adopting a zero MAC |
| `timed out` / `Connection refused` to OPNsense | wrong URL or port, or a firewall rule between the Docker host and the GUI |
| `Could not determine MAC for eth0 (…)` | a `realif` in `UNIFI_GW_PORTS` doesn't match a device or identifier from Interfaces → Overview |
| `Authentication failed -- wrong authkey or device removed from controller?`, or inform errors after you removed the device in the controller | the device was removed while the container wasn't running, so it never got the reset and its adoption state is stale: delete the `unifi-gateway-data` volume (Dokploy: the service's volumes; Compose: `docker compose down -v`) and deploy again to re-adopt. All other settings come from the environment, so nothing else is lost |
| no clients listed | missing DHCP or ARP privilege, or the DHCP backend isn't detected: set `OPNSENSE_DHCP_BACKEND=kea` or `dnsmasq` |
| WAN latency 0 | gateway monitoring is off in OPNsense (System → Gateways), or set `OPNSENSE_WAN_GATEWAY` to the gateway name |
