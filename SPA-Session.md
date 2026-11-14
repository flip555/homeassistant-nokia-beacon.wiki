# SPA session

The gateway runs **two independent admin APIs** with **separate session types**. Only one
session can exist at a time: logging in to one evicts the other. Both use a cookie called
`sid`, which makes the conflict hard to spot.

| Session | Created by | Can do | Used by |
|---|---|---|---|
| Legacy | `login_app.cgi` | DHCP reservations, gateway status | this integration |
| SPA | `login_web_app.cgi` | Wi-Fi settings, diagnostics, speed tests | the gateway's web UI |

The integration stays on the legacy session because its reservation services depend on it.

## The handshake

```
POST /login_web_app.cgi?nonce     body: userName=<user>
  → {"nonce":"…","randomKey":"…","pubkey":"-----BEGIN PUBLIC KEY-----…"}

POST /login_web_app.cgi           body: encrypted=1&ct=<aes>&ck=<rsa>
  → HTTP 299 {"result":0,"sid":"…","token":"…"}
```

`ct` is the login string AES-128-CBC encrypted with a random key/iv, PKCS#7 padded, then
base64url-encoded (the app uses `.` in place of `=` padding). `ck` is RSA PKCS#1 v1.5
encryption of `base64(key) + " " + base64(iv)`.

The plaintext to encrypt is:

```
userhash=<user>&RandomKeyhash=<randomKey>&response=<urlquoted password>
&nonce=<nonce>&enckey=<b64 key>&enciv=<b64 iv>&nohash=1&hPassword=undefined
```

HTTP **299** means success — not 200.

## CSRF

Write endpoints are `POST_CSRF`. The token must be sent as a **form field**:

| Attempt | Result |
|---|---|
| no token | 302 |
| `CsrfToken:` header | 302 |
| `X-CSRF-Token:` header | 302 |
| `csrf_token=<token>` form field | 200 |

The token is the `token` value from the login response.

## What the SPA session authorises

`capabilities_status_web_app.cgi` returns **150 `authorizedcgi` entries**. The interesting ones:

- **Wi-Fi**: `wlan_config_web_app.cgi?setwifi`, `?do_config_glb`, `?do_config_glb11ac`,
  `?do_config_6gband`, `?do_config_mlo`, `?OptimizeNetwork`, `?pbc`, `?pin_get`, `?wps_status`
- **Guest network**: `wlan_config_guest_web_app.cgi?ConfigWhwGuest`
- **Diagnostics**: `troubleshooting_web_app.cgi?ping`, `?dnsrestest`, `?latencytest`,
  `?dspacketloss`, `?dsthroughputtest`, `?usthroughputtest`, `?port_mirror`
- **Speed tests**: `speed_test_tr143_web_app.cgi?start_download|start_upload|start_latency`
- **Storage / USB**: `storage_web_app.cgi?ls`, `usb_web_app.cgi?import|export`
- **Status**: `statistics_status_web_app.cgi`, `sta_info2_web_app.cgi`,
  `whw_beacon_mode_app_web_app.cgi`
- **Client list**: `device_home_nw_client_status_web_app.cgi` — authorised, but returns an
  empty body on this firmware. The websocket remains the only usable source.

**Not authorised:** `lan_ipv4_web_app.cgi`. The LAN/DHCP configuration writer is absent from
the list. Subnet and pool changes are impossible from any session, which is why the
integration exposes reservations only.

## What the SPA session cannot do

With an SPA session, the legacy endpoints return
`{"result":-1,"reason":403}`:

```
dhcpv4_server_status_app.cgi  403
device_status_app.cgi         403
wlan_list_app.cgi             403
```

So the two sessions are not interchangeable — there is no "one session for everything".

## The `nokia-spa` tool

Because the SPA surface is genuinely useful for one-off changes, the repository ships a
standalone CLI:

```sh
pip install cryptography
export NOKIA_HOST=192.168.1.1 NOKIA_USER=admin

python3 tools/nokia-spa.py status
python3 tools/nokia-spa.py optimize --commit
python3 tools/nokia-spa.py raw --path "wlan_config_web_app.cgi?setwifi" \
    --data "ssid=MyNetwork&pwd=secret" --commit
```

- Writes are **dry-run** unless `--commit` is passed.
- It logs in, acts, and exits. Each run evicts the Home Assistant session, which recovers on
  its next poll.
- **Do not run it in a loop.** Continuous use will starve the integration.

## Why this is not in the integration

Putting SPA actions behind services would mean every call fights the integration for the single
session, and a failure mid-call could leave the entry unable to authenticate. A one-shot
external tool has none of those failure modes and no permanent cost.

If a particular SPA action turns out to be needed regularly, it can be promoted to a service
that explicitly re-authenticates the legacy session before returning — but that is a deliberate
decision, not a default.
