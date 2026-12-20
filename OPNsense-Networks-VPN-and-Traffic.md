Optional extras for `platform = opnsense-api` (see [OPNsense with Docker](OPNsense-with-Docker)).

## Showing other OPNsense networks (VLANs, DMZ) in UniFi

Clients are listed under the LAN until UniFi knows their network. Create it in UniFi (Settings → Networks → Create
New, with automatic settings off) with **the same subnet as in OPNsense**. The emulator finds it by that subnet, logs
`Showing OPNsense … as network … in UniFi`, and reports its clients, leases and traffic there. Nothing needs
configuring in the emulator, and nothing you set in UniFi (VLAN ID, DHCP, isolation) is applied to OPNsense.

Clients whose subnet matches no network in UniFi stay listed under the LAN.

## Showing OPNsense WireGuard users in UniFi

Optional, and only for the Gateway Lite model. The peers connected to OPNsense's WireGuard appear as VPN clients in
the controller. It's a display only: **nothing you change in UniFi reaches OPNsense**.

1. In OPNsense, give the emulator's user the WireGuard **status** privilege. Don't add the WireGuard settings
   privileges: those pages expose private keys and can be changed through the API.
2. Set `OPNSENSE_WIREGUARD=wg1` (the device is listed under VPN → WireGuard → Status; separate several with commas)
   and deploy. UniFi only offers WireGuard once this is done.
3. In UniFi, go to Settings → VPN → VPN Server → Create New and choose **WireGuard**. It's a placeholder to show the
   users under. The log says what to enter (`UniFi has no WireGuard server on port …`):
   - **Name**: anything, for example `OPNsense VPN`.
   - **Port**: the same as in OPNsense. This is how the two are matched.
   - **Advanced → Manual → subnet**: the same as in OPNsense.
   - **Add Client**: UniFi requires at least one. Enter one of your real peers, with the same name and tunnel address
     as in OPNsense. Leave the key UniFi generates. The other peers appear by themselves when they connect.

The client files UniFi generates for this server don't work: keep managing peers in OPNsense. The client you entered is
always listed, and shows as offline while that peer isn't connected.

A peer counts as connected while OPNsense reports it `online`, or had a handshake in the last 3 minutes. WireGuard
keeps no session start, so the uptime counts from when the emulator first saw the peer connected.

## Showing client traffic in UniFi

Optional, and only for the Gateway Lite model. UniFi's client list shows each client's download, upload and usage, taken
from OPNsense's NetFlow data.

**Without it, every client shows 0 bps, WiFi clients included.** While a UniFi OS gateway such as the Gateway Lite is
connected, UniFi takes live speeds from the gateway only, even for clients of your access points. WiFi details (band,
channel, signal) still come from the access point.

1. In OPNsense, go to Reporting → NetFlow:
   - **Listening interfaces**: the WAN and every network whose clients you want to see.
   - **WAN interfaces**: the WAN. Without this, downloads are counted for the router instead of the client.
   - **Capture local**: on.

   NetFlow uses some CPU and disk space on the router.
2. Give the emulator's user the **Diagnostics: Network Insight** privilege. It shows which addresses your clients talk
   to; the emulator only reads the totals per client. The *Netflow configuration* privilege isn't needed.
3. Set `OPNSENSE_CLIENT_TRAFFIC=true` and deploy.

What to expect:

- **Usage is right, speed is an average.** OPNsense processes the data every few minutes, and the emulator spreads it
  over 5 minutes. A long transfer is only recorded when it ends, or after NetFlow's *active timeout* (30 minutes by
  default), so its speed shows up late.
- Counting starts when the emulator starts. Traffic recorded while it was stopped isn't added.
- Only IPv4, and only traffic that goes through OPNsense: two devices on the same network talk to each other directly.
- If the log says `OPNsense has recorded no NetFlow data`, check step 1.
