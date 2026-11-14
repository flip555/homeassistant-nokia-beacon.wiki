# Nokia WiFi Beacon

A Home Assistant integration for **Nokia WiFi** gateways that talks to the device on your
LAN — no Nokia cloud account, no mobile app, no internet dependency.

The integration gives you:

- **Live device tracking** for every client on the network, fed from the gateway's own
  telemetry websocket rather than ping guesses
- **DHCP reservation management** — list, add and delete static leases from Home Assistant
- **Gateway sensors** — firmware, uptime, DHCP pool usage, per-radio congestion, WAN state
- **Optional credential backup** — keeps the WAN/PPPoE identity in Home Assistant backups

## Quick start

1. Install the integration (see [Installation](Installation)).
2. **Settings → Devices & Services → Add Integration → Nokia WiFi Beacon**.
3. Enter the gateway's LAN address, admin username and password.

## Supported devices

| Model | Status |
|---|---|
| Nokia WiFi Beacon 19.1 | ✅ developed and tested against this model |
| Other ALCL-based Nokia WiFi gateways | likely, if `login_app.cgi` and TCP 8099 exist |
| Nokia XS-2426G-B | different firmware — use the [mversluijs integration](https://github.com/mversluijs/homeassistant_nokiaxs2426gb_devicetracker) |

## Wiki contents

- **[Installation](Installation)** — HACS, manual install, setup and options
- **[Entities and services](Entities-and-Services)** — what gets created and how to drive it
- **[Troubleshooting](Troubleshooting)** — symptoms, logging, and the single-session quirk
- **[API reference](API-Reference)** — every endpoint the integration uses, with the websocket protocol
- **[SPA session](SPA-Session)** — the gateway's second admin API and the `nokia-spa` tool

## Scope and honesty

This integration drives your gateway's **administration interface**. It is not affiliated with
Nokia, and some settings are deliberately out of reach because the firmware's capability
profile does not authorise them — notably the LAN subnet and DHCP pool. Those limits are
documented rather than worked around.

Licence: MIT.
