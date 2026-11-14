# API reference

The gateway exposes endpoints from two CGI families. The integration uses **only the legacy
family**; the other one is documented on the [SPA session](SPA-Session) page.

## Login

```
POST /login_app.cgi
name=<user>&pswd=<password>&srip=
```

```json
{"result":0,"reason":0,"prio":0,"gwsnum":"AA11BB22CC33",
 "hieSrvURL":"https://edge.example.com",
 "cookie":{"sid":"sid=…","lsid":"lsid=…"},
 "gwtime":1700000000}
```

Session tokens are returned in the JSON body as well as (sometimes) `Set-Cookie`. Legacy CGIs
accept either a cookie jar or an explicit `Cookie:` header.

### Result codes

| Response | Meaning |
|---|---|
| `{"result":0,"reason":0}` | success, or "nothing to do" for a writer |
| `{"result":1,"reason":1}` | bad parameters |
| `{"result":-1,"reason":403}` | not authenticated / not authorised |
| `302` with `Location: /` | session expired, or an endpoint from the other family |
| `411 Length Required` | POST with no body |
| `408` / empty body | timeout or unsupported parameters |

## Endpoints used by the integration

| Endpoint | Purpose |
|---|---|
| `GET device_status_app.cgi` | model, serial, hardware/firmware version, uptime |
| `GET dhcpv4_server_status_app.cgi` | DHCP config and `bind_mac[]` reservations |
| `POST lan_ipv4_app.cgi` | `act=Add` / `act=Del` for reservations |
| `GET wan_internet_status_app.cgi` | `gwwanup` |
| `GET wan_list_app.cgi` | PPPoE identity and connection state |
| `GET network_optimize_status_app.cgi` | per-radio `CongestionLevel` |
| `GET get_devmap_cap_status_app.cgi` | capability flags |

### Reservations

```
POST lan_ipv4_app.cgi
act=Add&bindmac=aa:bb:cc:dd:ee:ff&bindip=192.168.1.127&oid=0
```

```
POST lan_ipv4_app.cgi
act=Del&oid=<oid>
```

Mac addresses must be **lowercase, colon separated**. `oid=0` means "new"; delete requires the
handle from the reservation list. The fields are named after BOOTP: `Chaddr` is the MAC and
`Yiaddr` is the address.

## Other legacy endpoints (not used)

| Endpoint | Notes |
|---|---|
| `wlan_list_app.cgi` | SSIDs, including the PSK in clear text |
| `wlan_devices_status_app.cgi` | clients on the gateway's own radios; empty if you use third-party APs |
| `lan_devices_app.cgi` | writer for device names, not a reader |
| `portmaps_status_app.cgi` | port forwards (read); `portmaps_app.cgi` writes |
| `upnp_status_app.cgi` | UPnP state |
| `ledctrl_status_app.cgi` | LED state |
| `speed_test_tr143_status_app.cgi` | TR-143 speed test results |
| `parentalctrl_status_app.cgi` | parental control |
| `websoc_session_app.cgi` | websocket session start/stop |

Absent or unusable on this SKU: `cell_*` and `index_app.cgi` return 404 (no LTE),
`radio_receiver_status_app.cgi` returns 403.

## Websocket — the only source of clients

Port **8099**, local, no cloud.

### Handshake

1. `POST /login_app.cgi` → `sid`, `lsid`
2. Open `ws://<host>:8099` with `Cookie: lang=eng; sid=…; lsid=…`
3. **Client sends the first frame**: `base64("<user>:<password>")`
4. Server replies with the text frame `200 OK`
5. `POST /websoc_session_app.cgi` with `command=Session_START{Mobile}&timeout=1800`
6. JSON events stream

A wrong credential returns a failure string instead of `200 OK` and the socket closes.

### Events

| Event | Meaning |
|---|---|
| `AllDeviceInfo` | full snapshot; treat as authoritative |
| `DeviceStatusUpdate` | repeated full/delta refresh |
| `NewDeviceAdded` | a client joined |
| `Wifi_Associated_Devices_Update` | clients on the gateway's own radios |
| `SSIDInfo`, `MeshNetwork` | SSID state and mesh topology |

### Device record

```json
{"gw":"AA11BB22CC33","mac":"aa:bb:cc:dd:ee:ff","ip":"192.168.1.206",
 "host":"laptop","friendlyname":"laptop","interface":"Ethernet",
 "active":"1","band":"NA","rssi":"0",
 "txPhyRate":"10000000","rxPhyRate":"10000000",
 "isBeacon":false,"isCritical":false,"model":"","category":""}
```

- `active` `"1"`/`"0"` is presence
- `interface` is `Ethernet` for anything behind a third-party AP
- rates are strings, in bits per second, and are `null`/absent for wireless clients

## Capability flags

`get_devmap_cap_status_app.cgi` returns a `Settings` block. The useful fields:

```json
{"Bridge_Mode":1,"Multiple_SSID_Support":1,"Port_Forwarding":1,
 "Ip_Reservation":1,"Upnp":1,"Network_Mode":1,"MLO":0,"WPA3Encryption":1}
```

`1` supported, `0` disabled, `-1` not applicable. Note `Ip_Reservation` is `1` here — lease
management is a supported feature — while `MLO` is `0` on this firmware.
