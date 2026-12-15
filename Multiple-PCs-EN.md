> [한국어](여러-PC-설정) · **English**

This page is for when PC Control is installed on two or more PCs. The service runs independently on each PC, and the [[SmartThings Edge Driver|SmartThings-Edge-Driver-EN]] handles several PCs from one hub.

## 1. Values set per PC

Install the service on each PC ([[Install on Windows|Windows-Install-EN]]) and set the values below for each PC.

| Value | Where | Notes |
|---|---|---|
| **Secret** | The PC's Settings tab + `시크릿 (Secret)` on that PC's device | Using a different secret per PC is safer |
| **MAC address** | The device's `MAC 주소 (MAC address)` | Usually left empty. If empty, the PC's **WoL adapter** choice is used |
| **WoL broadcast** | The device's `WoL 브로드캐스트 (Broadcast)` | For a PC on a different subnet, that subnet's broadcast address (for example `192.168.2.255`) |
| **Telegram bot** | The PC's Telegram tab | Create **a separate bot for each PC** (section 3) |
| **PC name** | The PC's Telegram tab → Display → PC name | Shown in the header of every Telegram message. If empty, the host name |
| **Presets · watch list** | The PC's Presets tab · Sharing tab | Stored separately per PC and shown only on that PC's device. "Watch 1" in a routine can be a different app on each device (PC) |

You can leave the port at the default 5001. Even if you change it, auto-discovery reports the port as well.

## 2. Why devices do not get mixed up

The driver tells PCs apart by the **Windows MachineGuid** (`machine_id`), not by IP.

- When discovery finds a `machine_id` it already knows, it does not create a new device; it only updates the IP, port and host name.
- Push events also find their device by `machine_id`.
- The device name follows the host name, as in `DESKTOP-ABC PC`, and **a name you changed yourself is never overwritten.**
- The device's **model** is the first 8 characters of the `machine_id`, as in `PC Control · 58bff996` (the app's *device information*). It matches **This PC's ID** on the desktop app's **SmartThings tab**, so you can tell which device is which PC even after renaming.

### Watch out for cloned MachineGuids

If you **cloned a PC from a disk image**, both machines have the same MachineGuid and the driver **merges them into one device** (the IP flips back and forth and the state keeps changing). When the driver detects "same `machine_id` but a different host name", it shows a warning on the status row. Regenerate the GUID on one of the PCs.

- The proper way: run `sysprep /generalize` on the clone.
- The quick way: as administrator, change `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Cryptography` → `MachineGuid` to a new GUID (PowerShell `[guid]::NewGuid()`) and reboot.

Other Windows features also refer to the MachineGuid, so create a restore point first. For a device that has already been merged, it is cleanest to delete it after changing the GUID and scan again.

## 3. Telegram: one bot = one PC

Telegram allows `getUpdates` long polling for a bot token in **only one place**. If two PCs turn on **Telegram command control** with the same token, only one receives commands and the others get **409 Conflict**. The service detects this, shows the warning "Another PC is receiving commands with this bot…" in the log and on the Telegram tab, and increases the polling interval.

If you only send notifications, sharing a token does not conflict, but still give each PC a different **PC name**. To create another bot, send `/newbot` to @BotFather once more ([[Telegram|Telegram-EN]]).

> The "hub agent" mentioned in the warning is a component being designed in this repository to handle several PCs with one bot (`docs/design/hub-agent.md`). It has not shipped yet.

## 4. When the IP changes (DHCP)

- **If the device's `PC IP 주소 (IP address)` is left empty**, the address found by auto-discovery is used. If you fill it in, that value always wins.
- With **`검색 따라가기 (Follow discovery)`** on (the default), the address is updated when discovery reports the same PC at a different IP.
- A disconnected device looks for its address again with a targeted search at most once every 5 minutes.
- If the PC has several adapters, the service answers with **the address of the interface that received** the search request.

The easiest approach is to set a **DHCP reservation** for each PC on your router.

## 5. When the subnets differ

| Feature | Behavior |
|---|---|
| Auto-discovery | **Does not work.** Multicast does not cross routers. Create the device by placing the PC on the hub's subnet for a moment and using [Scan nearby], then enter the real address in `PC IP 주소 (IP address)` and turn off `Follow discovery` |
| Commands · status | Works if the router allows TCP 5001 from the hub to the PC |
| Push | Works, as long as both segments use private IPs |
| Wake-on-LAN | Difficult. The magic packet is a broadcast and does not cross routers. Use your router's directed broadcast forwarding, or give up on it |

## 6. Checklist when adding a PC

- [ ] Installed the service on the new PC and set a secret
- [ ] Set a distinct **PC name** on the Telegram tab
- [ ] If using Telegram commands, created **a bot just for this PC**
- [ ] The **discovery status** on the SmartThings tab reads `Discovery responder on · Firewall rule OK`
- [ ] With the new PC on and PC Control running, [Scan nearby] → **only one** new device was created
- [ ] Entered the secret on the new device and the status row became `Connected`
- [ ] The existing PC devices' states are unchanged
- [ ] If the PC was cloned from an image, regenerated its MachineGuid
