UniFi Gateway Emulator makes a router that isn't from Ubiquiti (OpenWRT, OPNsense, pfSense, or any Linux/FreeBSD router) show up as the gateway in the UniFi Controller, with its stats, clients and traffic.

New here? Pick how you want to run it:

- **On the router:** [install a package](Installation), then follow [Getting Started](Getting-Started). There's also a [Docker](Docker) setup for Linux routers.
- **On another machine, reading OPNsense over its API:** follow [OPNsense with Docker](OPNsense-with-Docker). Nothing is installed on the router.
- **With a MikroTik router:** follow [MikroTik RouterOS](MikroTik-RouterOS). The emulator runs on another machine.

## Setup

| Page | What's in it |
|---|---|
| [Installation](Installation) | Packages, binaries, source, config file locations, starting the service, updating |
| [Getting Started](Getting-Started) | Configure, adopt and run on the router; notes per platform; speed tests |
| [Docker](Docker) | Container on the router itself |
| [OPNsense with Docker](OPNsense-with-Docker) | Container on another machine, step by step |
| [MikroTik RouterOS](MikroTik-RouterOS) | Read a MikroTik router over its REST API from another machine |

## Features

| Page | What's in it |
|---|---|
| [OPNsense Networks, VPN and Traffic](OPNsense-Networks-VPN-and-Traffic) | Show VLANs, WireGuard users and each client's traffic in UniFi |
| [OpenWrt DHCP Sync](OpenWrt-DHCP-Sync) | Apply the controller's DHCP pool and reservations to OpenWrt |
| [Emulated Model](Emulated-Model) | Gateway Lite or USG, and moving from one to the other |

## Reference

| Page | What's in it |
|---|---|
| [Configuration Reference](Configuration-Reference) | Environment variables and config file keys |
| [OPNsense API Reference](OPNsense-API-Reference) | Endpoints, privileges and `[opnsense]` options |
| [How It Works](How-It-Works) | What the Gateway Lite emulation sends and receives, and the code's modules |

## Problems

| Page | What's in it |
|---|---|
| [Troubleshooting](Troubleshooting) | Log messages and symptoms, with their causes |
| [Duplicate WAN Network](Duplicate-WAN-Network) | WAN listed twice, or no Internet page, after replacing a USG |
