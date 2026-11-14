# Troubleshooting

## Symptoms

| Symptom | Cause | Fix |
|---|---|---|
| Setup fails with *invalid auth* | wrong username/password, or the gateway uses a different login type | confirm the credentials work in the gateway's web UI |
| Setup fails with *not a Nokia gateway* | wrong host, or another vendor on that address | check the IP |
| Setup fails with *cannot connect* | gateway unreachable on port 80 | ping it, check VLAN or firewall |
| Sensors work but no trackers | TCP 8099 unreachable | open/route port 8099 to the gateway |
| Trackers stop updating after a while | another admin session logged in and evicted ours | see "single session" below — it self-heals |
| Everything unavailable for a minute | same as above | wait one poll interval |
| `add_reservation` fails with `result:1` | address outside the pool, or already bound to another MAC | check the Reservations sensor attribute |
| Three sensors missing on an older HA | you are on a release before v0.1.2 | update to v0.1.2 or later |

## Single admin session

The gateway permits **one** authenticated admin session at a time. If you:

- open the gateway's web UI,
- use the Nokia mobile app against the same device, or
- run the `nokia-spa` tool,

…the integration is logged out. It detects the rejection, re-authenticates, and retries once,
so the visible effect is at most one poll interval of stale sensor data. Presence trackers come
from the websocket and recover separately.

This is device behaviour, not a bug. The integration is designed around it.

## The three diagnostic sensors

`Firmware`, `Uptime` and `DHCP pool utilisation` are diagnostic entities. On releases before
**v0.1.2** they failed to register on some Home Assistant versions with:

```
ValueError: entity_category must be a valid EntityCategory instance, got diagnostic
```

Update to v0.1.2 or later. If they are still missing after updating, force a redownload in
HACS and restart.

## Enabling debug logging

```yaml
logger:
  default: warning
  logs:
    custom_components.nokia_wifi_beacon: debug
```

At debug level you get each request, the websocket session lifecycle, and re-authentication
events. Useful when a specific endpoint returns something unexpected.

## Diagnostics download

**Settings → Devices & Services → Nokia WiFi Beacon → Download diagnostics**

The file contains the coordinator snapshot, the reservation table, the connected-device map
and the capability flags. Credentials are redacted unless you enabled *Include credentials in
diagnostics* in the options.

It is the most useful thing to attach to a bug report.

## Known limitations

These are device-side and will not be "fixed":

- **No client list over HTTP.** Presence is websocket-only.
- **`band` and `rssi` are meaningless for clients behind third-party access points.** They
  report `Ethernet` with no band, because that is all the gateway can see.
- **LAN subnet and DHCP pool are read-only.** The write endpoint is absent from the firmware's
  authorised-CGI list, regardless of login type.
- **Wi-Fi settings are not exposed.** They live behind a different session type that would
  evict the integration; use the `nokia-spa` tool for one-off changes.

## Getting help

Open an issue with:

1. integration version
2. Home Assistant version
3. gateway model and firmware
4. the diagnostics download
5. a debug log covering the failure

Please redact anything you consider private before posting — diagnostics are redacted by
default, but they do contain your device list.
