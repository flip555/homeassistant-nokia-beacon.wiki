# Entities and services

## Entities

One Home Assistant device represents the gateway, identified by its serial number.

| Entity | Type | Notes |
|---|---|---|
| One per client | `device_tracker` | presence, MAC, IP, interface, link rates |
| Firmware | `sensor` | diagnostic |
| Uptime | `sensor` | diagnostic, seconds |
| Reservations | `sensor` | count, with the full list as an attribute |
| DHCP pool utilisation | `sensor` | percent, diagnostic |
| Congestion 2.4 GHz | `sensor` | percent, per radio |
| Congestion 5 GHz | `sensor` | percent, per radio |
| WAN | `binary_sensor` | connectivity |
| WAN PPPoE credentials | `sensor` | **disabled by default** |

### Device trackers

Trackers are created dynamically as clients appear, and removed only when the integration is
reloaded. Name resolution order is `friendlyname` → `host` → MAC.

Attributes:

```yaml
mac: aa:bb:cc:dd:ee:ff
ip: 192.168.1.50
interface: Ethernet        # or 802.11g / 802.11ac / 802.11ax
tx_rate: 10000000          # bits per second, or null for wireless clients
rx_rate: 10000000
is_beacon: false
nokia: true                # marks entities owned by this integration
```

Presence comes from the gateway's `active` flag, not from ping. State is `home` or `not_home`.

### The reservations attribute

`sensor.*_reservations` carries the full lease table:

```yaml
reservations:
  - oid: "1"
    mac: "aa:bb:cc:dd:ee:01"
    ip: "192.168.1.30"
```

The `oid` is the gateway's own handle and is what `delete_reservation` needs if you prefer it
over a MAC address.

## Services

### Add a reservation

```yaml
action: nokia_wifi_beacon.add_reservation
data:
  mac: "aa:bb:cc:dd:ee:ff"     # any case, colons or dashes
  ip: "192.168.1.127"
```

### Delete a reservation

```yaml
action: nokia_wifi_beacon.delete_reservation
data:
  mac: "aa:bb:cc:dd:ee:ff"
```

or by handle:

```yaml
action: nokia_wifi_beacon.delete_reservation
data:
  oid: "29"
```

Both services accept an optional `entry_id` when more than one gateway is configured. On
failure they raise a validation error rather than silently doing nothing — a rejected address
or a MAC already bound elsewhere is reported in the UI.

## Credential backup

The gateway returns the WAN/PPPoE username and password in clear text. Enabling the
**WAN PPPoE credentials** sensor makes the integration persist them to:

```
.storage/nokia_wifi_beacon_wan_credentials.json
```

That file is included in Home Assistant backups and is never purged by the recorder — so
restoring an old backup gives you what you need to re-dial PPPoE on replacement hardware. It
is written with `0600` permissions.

The sensor is disabled by default because enabling it also writes the password into the
recorder database. If you would rather keep it out of history, leave the sensor disabled and
rely on the `.storage` file alone.

## Dashboard

The repository ships `nokia-network-dashboard.yaml`, a two-view dashboard:

- **Devices** — online and offline tables with device, IP, MAC and link type
- **Gateway** — the sensors plus a full reservation table

It is written as a YAML-mode dashboard. To edit it in the UI instead, paste it into a
storage-mode dashboard's raw configuration editor.
