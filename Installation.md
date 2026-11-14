# Installation

## Requirements

- Home Assistant **2024.6** or newer
- The gateway reachable on your LAN over **HTTP (port 80)** and **TCP 8099**
- The gateway's admin username and password
- Home Assistant and the gateway on the same network, or routed to each other

Port **8099** is not optional if you want device trackers: the gateway exposes no client list
over HTTP, only over that websocket.

## HACS (recommended)

1. HACS → **Integrations**
2. ⋮ → **Custom repositories**
3. Repository: `https://github.com/flip555/homeassistant-nokia-beacon`, category **Integration**
4. Install **Nokia WiFi Beacon**
5. Restart Home Assistant

## Manual

Copy `custom_components/nokia_wifi_beacon/` into your Home Assistant
`config/custom_components/` directory and restart.

## Setup

**Settings → Devices & Services → Add Integration → Nokia WiFi Beacon**

| Field | Value |
|---|---|
| Host | the gateway's LAN address, e.g. `192.168.1.1` |
| Admin username | usually `admin` |
| Password | the gateway admin password |

The integration logs in, reads the serial number, and creates one device with its entities.
If the credentials are accepted but the host is not a Nokia gateway, setup is refused rather
than creating a half-working entry.

## Options

**Settings → Devices & Services → Nokia WiFi Beacon → Configure**

| Option | Default | Notes |
|---|---|---|
| Poll interval | 60 s | 30–600 s. Affects sensors only; presence is pushed live |
| Include credentials in diagnostics | off | When off, the diagnostics download redacts the WAN password |

## Changing the admin username or password

Use **Reconfigure** on the integration. It validates the new credentials by logging in before
saving, and refuses if they now point at a **different** gateway (different serial number), so
you cannot silently repoint an entry at another device.

If the gateway starts rejecting the stored password, Home Assistant raises a **reauth** prompt
automatically — password only, not the whole configuration.

## Updating

HACS → Nokia WiFi Beacon → **Update**. If a new release does not appear, use **Update
information** first. After updating, restart Home Assistant.

## Uninstalling

Delete the integration entry, then remove the `nokia_wifi_beacon` custom component. If you
enabled the credential sensor, the file
`.storage/nokia_wifi_beacon_wan_credentials.json` persists until you delete it manually —
that is intentional, so a backup still contains your PPPoE credentials.
