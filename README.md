# Encrypts Tweaks 2027 - licensing dist

Public, read-only for clients. Everything here is signed; a client verifies with the
public key pinned inside the app.

| Path | What |
|---|---|
| `entitlements/<LIC-ID>.tok` | Signed license token per customer PC (renewal = overwrite) |
| `channel/stable/revocations.json` | Revoked license ids |
| `channel/stable/update.json` | Update manifest (updater, next phase) |

Do not put customer names, HWIDs or payment data in this repo.

Licenses are issued from the hidden admin page of Encrypts Tweaks 2027
(Ctrl+Alt+Shift+A). Tokens are signed with an ECDSA P-256 key that never ships.