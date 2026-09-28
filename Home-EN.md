**SmartThings PC Control** is a Windows service plus tray app that lets SmartThings and Telegram control a Windows PC's power. The SmartThings side is this project's own Edge driver. The detailed pages are in Korean; this page covers the essentials.

## What it does

| | |
|---|---|
| **Windows service** | Runs without a user login; single exe, no runtime |
| **SmartThings Edge driver** | Real power state (on / sleeping / hibernated / off / waking / shutting down), grace countdown, schedules up to 3 days, Wake-on-LAN, lock, screen off/on |
| **Grace period** | Remote shutdown/restart/sleep/hibernate wait 10 s – 30 min (default 5 min) and can be cancelled from a toast, the tray, the app, Telegram or SmartThings. Force shutdown and commands from the app run immediately |
| **Telegram** | 21 notification events in 5 categories, quiet hours with one digest, and optional control (`/status` `/menu` `/lock` `/shutdown [min]` `/cancel` …) from allow-listed chats only |
| **Desktop app** | Settings / Commands / Schedule / Notifications / Network / Logs tabs, tray icon, Korean/English |
| **Signed auto-update** | Installs only releases whose ed25519-signed manifest verifies, with SHA-256 checks and rollback |

## Install

1. Download `smartthings-pc-control.exe` from [Releases](https://github.com/Protomothis/smartthings-pc-control/releases) and put it in a permanent folder such as `C:\Program Files\SmartThings PC Control\`. `config.json` and the logs live next to the exe; do not move it after installing.
2. Run it → **Settings → Service Management → [Install]** → approve UAC. This registers the service, adds the firewall rules (TCP 5001, UDP 1900) and starts it.
3. Set a **Secret** on the Settings tab and press **[Save]**.

## SmartThings

1. Open the channel invite <https://bestow-regional.api.smartthings.com/invite/Kr2zNWYgpp2A> → **Enroll** → pick your hub. The channel is **Protomothis**.
2. Install the driver **SmartThings PC Control** (1.0.0).
3. With the PC on and PC Control running, open the SmartThings app → **Add device → Scan nearby**. Discovery is the only way to add the PC; the hub and PC must be on the same subnet.
4. In the device settings enter the same secret. The device model reads `PC Control · <8 chars>`, matching **This PC's ID** on the app's Network tab.

Requires service v1.1.0 or later; v1.1.1 is recommended (discovery status and the WoL adapter picker on the Network tab). Details: [[SmartThings Edge 드라이버]].

## Telegram (optional)

1. Send `/newbot` to [@BotFather](https://t.me/BotFather), copy the token, then send any message to the new bot.
2. App → **Notifications** → paste the token → **[Find Chat ID]** → **[Send test]**.
3. Turn on **Enable Telegram notifications** → **[Save]**. For commands, also turn on **Allow Telegram commands to control this PC**.

No ports or webhooks are needed. Use one bot per PC. Details: [[텔레그램]].

## Configuration and CLI

Everything is in `config.json` next to the exe. Only `port` and `webui_remote` need a service restart; the rest applies on save. The bot token is stored DPAPI-encrypted. Full key list: [[설정 파일 레퍼런스]].

```
smartthings-pc-control.exe install | uninstall | status | version | run | gui [--minimized]
```

API reference: [[CLI와 API 레퍼런스]].

## Korean pages

[[Home]] · [[설치와 첫 설정]] (install) · [[데스크톱 앱 가이드]] (app guide) · [[SmartThings Edge 드라이버]] (Edge driver) · [[여러 PC 설정]] (several PCs) · [[원격 명령 유예와 예약]] (grace & schedules) · [[텔레그램]] (Telegram) · [[알림 카테고리와 조용한 시간대]] (events & quiet hours) · [[설정 파일 레퍼런스]] (config) · [[CLI와 API 레퍼런스]] (CLI & API) · [[자동 업데이트와 서명]] (signed updates) · [[보안]] (security) · [[문제 해결과 FAQ]] (troubleshooting) · [[아키텍처]] (architecture)
