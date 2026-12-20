`UNIFI_GW_MODEL` picks the hardware the controller sees:

| `UNIFI_GW_MODEL` | Shows up as | Notes |
|---|---|---|
| `uxg` (or `gateway-lite`) *(default)* | Gateway Lite (`UXG`) | UniFi OS gateway, provisioned in the newer "udapi" format. See [How the Gateway Lite emulation works](How-It-Works#how-the-gateway-lite-emulation-works) |
| `usg` *(deprecated)* | UniFi Security Gateway (`UGW3`) | USG config format. UniFi Network 10.6 is the last release line that supports the USG, and this mode will be removed in a later release |

The default only applies to new installs. A deployment already set up as a USG stays one, and logs a deprecation
warning at start, until you [move it](Emulated-Model#moving-from-the-usg-to-the-gateway-lite).

The preset sets the device, its display name, a starting firmware version and the default port layout. The
Gateway Lite numbers its ports the other way round: eth0 = LAN, eth1 = WAN. If you set `UNIFI_GW_PORTS` yourself,
follow that layout. A firmware version the controller upgrades the device to is kept across restarts.
`UNIFI_GW_DEVICE`, `UNIFI_GW_DEVICE_DISPLAY` and `UNIFI_GW_FIRMWARE` override the preset, for example to match the
version your controller lists as current, so it doesn't show an Update button. Other model codes are untested.

## Moving from the USG to the Gateway Lite

The controller can't change an adopted device's model, so the USG has to be removed and the Gateway Lite adopted:

1. In the controller, remove (**forget**) the gateway: open the device, and in its settings choose Forget. Do this
   while the emulator is running, so it receives the reset.
2. Delete the `unifi-gateway-data` volume (Dokploy: the service's volumes; Compose: `docker compose down -v`).
3. Set `UNIFI_GW_MODEL=uxg` (or remove it, if it was `usg`) and deploy again.
4. Adopt the new Gateway Lite in the controller ([step 5](OPNsense-with-Docker#5-adopt-in-the-controller) of the Docker guide).
5. Check that the controller didn't create a [second WAN network](Duplicate-WAN-Network).

Without Docker: stop the daemon after step 1, set `device`, `device_display`, `firmware` and `ports` as in
[How the Gateway Lite emulation works](How-It-Works#how-the-gateway-lite-emulation-works) (the WAN moves from `eth0` to `eth1`),
set `is_adopted = False`, remove `key` from `[gateway]` and everything under `[provisioned]`, then adopt again.

Network settings such as DHCP ranges are stored in the controller, not in the gateway.
