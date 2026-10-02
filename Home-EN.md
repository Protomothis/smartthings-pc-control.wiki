**SmartThings PC Control** is a Windows service plus tray app that lets SmartThings and Telegram control a Windows PC. The SmartThings side is this project's own Edge driver. The detailed pages are in Korean; this page covers the essentials for **PC app v1.2.0** and **driver 1.1.0**.

## What it does

| | |
|---|---|
| **Windows service** | Runs without a user login; single exe, no runtime |
| **SmartThings Edge driver** | Real power state (on / sleeping / hibernated / off / waking / shutting down), grace countdown, schedules up to 3 days, Wake-on-LAN, lock, screen off/on |
| **Grace period** | Remote shutdown/restart/sleep/hibernate wait 10 s – 30 min (default 5 min) and can be cancelled from a Windows notification, the tray, the app, Telegram or SmartThings. Force shutdown and commands from the app run immediately |
| **Volume and media** | Volume, mute, play/pause/stop, next/previous from SmartThings and Telegram. Sharing what is playing is opt-in |
| **PC notifications** | "Send a message to the PC" in SmartThings (detail view or routine) and Telegram `/say` show a Windows notification on the PC. Text only, up to 200 characters |
| **Presets** | Up to ten programs, URLs or scripts registered in the app, run remotely by slot number |
| **Running-app detection (opt-in)** | Up to five watched programs in slots 1–5. The PC device gets a "watch list" card; routines use "감시 1"–"감시 5" (running / stopped). The slot number is the priority. No extra devices are created |
| **Keep awake** | Holds off idle sleep for a while (default 60 min); shutdown and sleep you ask for still run |
| **Laptop battery** | Level and charging state in SmartThings, Telegram `/status` and the app |
| **Telegram** | 21 notification events in 5 categories, quiet hours with one digest, and optional control from allow-listed chats only |
| **Desktop app** | Commands / Schedule / Presets / Sharing / SmartThings / Telegram / Settings / Logs tabs, tray icon, Korean/English |
| **Signed auto-update** | Installs only releases whose Ed25519-signed manifest verifies, with SHA-256 checks and rollback |

Volume, media, notifications and presets need a signed-in user on the PC.

## Install

1. Download `smartthings-pc-control.exe` from [Releases](https://github.com/Protomothis/smartthings-pc-control/releases) and put it in a folder of its own, such as `C:\Program Files\SmartThings PC Control\`. `config.json` and `service.log` live next to the exe; do not move it after installing.
2. Run it → **Settings → Service Management → [Install]** → approve UAC. This registers the service, adds the firewall rules (TCP 5001, UDP 1900) and starts it. The install folder becomes admin-only (users can read and run).
3. Set a **Secret** on the Settings tab and press **[Save]**.

## SmartThings

1. Open the channel invite <https://bestow-regional.api.smartthings.com/invite/Kr2zNWYgpp2A> → **Enroll** → pick your hub. The channel is **Protomothis**.
2. Install the driver **SmartThings PC Control**. The hub keeps it updated through the channel.
3. With the PC on and PC Control running, open the SmartThings app → **Add device → Scan nearby**. Discovery is the only way to add the PC; the hub and PC must be on the same subnet.
4. In the device settings enter the same secret. The device model reads `PC Control · <8 chars>`, matching **This PC's ID** on the app's SmartThings tab.

The driver needs PC app v1.1.0 or later; the driver 1.1 features (media, presets, messages, watch list, keep awake, battery) need **v1.2.0**. With an older app the status row ends in "앱 업데이트 필요" (update app) and the new rows say "PC 앱 v1.2.0 필요". Right after the driver updates, a few rows may stay blank for up to about 10 minutes; they fill in by themselves. Details: [[SmartThings Edge 드라이버]].

## Telegram (optional)

1. Send `/newbot` to [@BotFather](https://t.me/BotFather), copy the token, then send any message to the new bot.
2. App → **Telegram** tab → paste the token → **[Find Chat ID]** → **[Send test]**.
3. Turn on **Enable Telegram notifications** → **[Save]**. For commands, also turn on **Allow Telegram commands to control this PC**.

No ports or webhooks are needed. Use one bot per PC. Commands include `/status` `/menu` `/shutdown [min]` `/cancel` `/awake` `/vol` `/mute` `/unmute` `/play` `/np` `/say` `/presets` `/run` `/quiet`. Since v1.2.0 `/mute` mutes the PC; pausing notifications is `/quiet 30m|2h|off`. Details: [[텔레그램]].

## Configuration and CLI

Everything is in `config.json` next to the exe. Only `port` and `webui_remote` need a service restart; the rest applies on save. `config.json` is readable by administrators only, so editing it by hand needs an elevated editor. The bot token is stored DPAPI-encrypted. Full key list: [[설정 파일 레퍼런스]].

```
smartthings-pc-control.exe install | uninstall | status | version | run | gui [--minimized]
```

API reference: [[CLI와 API 레퍼런스]]. Logs: `service.log` next to the exe (Logs tab) and `%LOCALAPPDATA%\SmartThings PC Control\gui.log` for the tray.

## Korean pages

[[Home]] · [[설치와 첫 설정]] (install) · [[데스크톱 앱 가이드]] (app guide) · [[PC 원격 기능]] (media, messages, presets, watch list, keep awake, battery) · [[SmartThings Edge 드라이버]] (Edge driver) · [[여러 PC 설정]] (several PCs) · [[원격 명령 유예와 예약]] (grace & schedules) · [[텔레그램]] (Telegram) · [[알림 카테고리와 조용한 시간대]] (events & quiet hours) · [[설정 파일 레퍼런스]] (config) · [[CLI와 API 레퍼런스]] (CLI & API) · [[자동 업데이트와 서명]] (signed updates) · [[보안]] (security) · [[문제 해결과 FAQ]] (troubleshooting) · [[아키텍처]] (architecture)
