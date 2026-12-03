# MeshRelay: server sign-in by MDM (managed configuration)

From MeshRelay 4.4.0 the Android app reads **managed configuration**
(Android Enterprise "app restrictions"). Any MDM that supports managed
configuration (Atlas MDM, Samsung Knox, and other Android Enterprise MDMs)
shows the keys below when you configure the MeshRelay app. You fill them in
per device or per group, and the phone signs in to your MeshRelay server
without anyone typing a password or scanning a QR code.

## Keys

All keys are text. Leave a key empty to leave it unset.

| Key | Required | What to enter |
|---|---|---|
| `server_address` | yes | The server: `relay.example.org`, `relay.example.org:5000`, `10.0.0.5:5000` or `[2001:db8::1]:5000`. Without a port, 5000 is used. |
| `username` | yes | The MeshRelay login, exactly as it is on the server. |
| `password` | yes, in practice | The password of that account on the server. |
| `agency_id` | yes, in practice | The account's agency ID, as on the server dashboard. The app does not sign in without an agency ID. |
| `callsign` | no | The name others see. Empty: a new phone uses the username; a phone that already has a callsign keeps it. |
| `server_key` | no | The server's public key: 64 hexadecimal characters, the same value the server's sign-in QR code carries as `spk`. When set, the phone only ever signs in to the server that holds this key. |

Managed configuration takes effect only when **both** `server_address` and
`username` are set. Without them the app ignores the configuration and
behaves as on an unmanaged phone.

## Example

Per-device values using the MDM's device-name variable:

| Key | Value |
|---|---|
| `server_address` | `relay.example.org:5000` |
| `username` | `${device.name}` |
| `password` | `Example-Password-1` |
| `agency_id` | `agency-a` |
| `callsign` | *(empty)* |
| `server_key` | *(the 64-character key from the dashboard, optional)* |

A phone named `unit-1` in the MDM then signs in as `unit-1`.

The MDM must replace `${device.name}` before the value reaches the phone. A
value that still contains `${` is treated as not set, so a phone whose
variable was not filled in is left alone instead of signing in as
"${device.name}".

## Before you push it

- **The device name must equal the MeshRelay login exactly**, letter for
  letter (including case, dashes and spaces). A phone named `Unit-1` does not
  sign in as the account `unit-1`.
- **Every account needs that password set on the server.** Create each login
  (one per device name) on the MeshRelay dashboard and give it the password
  you put in `password`. A login that does not exist, or has another
  password, is refused, and the phone shows the server's refusal.
- Set `agency_id` to the agency the accounts belong to.

## What happens on the phone

- **New install:** the first-run screens skip the server and QR step (the
  phone shows "Server sign-in set by your organisation") and go straight to
  the permission steps (microphone, location, notifications, and so on),
  which still need the user to tap Allow. The app then signs in.
- **Settings > Connection** shows "Server sign-in set by your organisation."
  The fields stay editable.
- **Applied once per configuration.** The phone remembers a fingerprint
  (a one-way hash, not the password) of the configuration it last applied.
  It applies the configuration again only when you change a value in the
  MDM. A change the user makes by hand afterwards is not overwritten at every
  start; your next change in the MDM is applied.
- **A change pushed while the app is running** is applied at once: the app
  signs out of the server and signs in again with the new values.
- The password is kept in the app's encrypted storage, the same place as a
  password typed in Settings. It is never written to the app's logs.

## Phones already enrolled

If a phone is already signed in to the same server (same address and port)
as the same username, for example from a server QR code, the app leaves that
sign-in as it is: it does not sign out and does not replace the device key
the QR gave it. It only records that the configuration was seen (and sets the
callsign, if you set one). Pushing managed configuration to a fleet that was
enrolled by QR is therefore safe.

A phone signed in to a different server, or as a different user, is moved to
the configured server and user.

## Server key

`server_key` works like the key in a server QR code:

- If the phone has no key stored for that server, it stores this one, and
  from then on refuses any server that does not hold it.
- If the phone already has the **same** key, nothing changes.
- If the phone already has a **different** key stored for that server, the
  app keeps the stored key and does not replace it. Settings > Connection
  then says the organisation's key differs. If the server really was
  reinstalled, the user (or you, on the phone) uses **Settings > Connection >
  Forget server key**; the app then stores the key from the managed
  configuration in its place.
- A `server_key` that is not exactly 64 hexadecimal characters is refused,
  and then the whole managed configuration is not applied (as a damaged QR
  code is refused). Check the value if nothing happens on the phone.

## Troubleshooting

The app's log (Settings > View Logs) has lines starting with
`ManagedConfig` naming any key whose value was refused. Values themselves
are never logged.
