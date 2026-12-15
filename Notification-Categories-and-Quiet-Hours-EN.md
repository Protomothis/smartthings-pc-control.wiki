> [한국어](알림-카테고리와-조용한-시간대) · **English**

You choose which notifications to receive in Telegram from 21 events in 5 categories. Set them under **Telegram tab → Notifications to receive** and **Quiet hours**; changes apply as soon as you save (`notify` and `telegram.quiet_hours` in `config.json`). To connect the bot, see [[Telegram|Telegram-EN]] first.

> This page is about **Telegram notifications**. Windows notifications shown on the PC screen ("Send a message to the PC", `/say`) are covered in [[PC Remote Features|PC-Remote-Features-EN]].

## 1. Event list

Names are the checkbox labels on the Telegram tab; the key in parentheses is the `config.json` key (`notify.<category>.<event>`).

### SmartThings remote commands (`remote`) 🔌

| Name (key) | When | Default |
|---|---|:--:|
| Command run immediately (`received`) | A remote command that ran right away with no grace period, a preset run remotely, a command run from the browser WebUI | On |
| Grace period started (`grace_scheduled`) | A remote power command enters the grace period. Includes [Run now] [Cancel] buttons. **Always sent** | On |
| Grace cancelled (`grace_cancelled`) | The grace period was cancelled (including how it was cancelled) | On |
| Run after grace (`executed`) | The grace period ended and the command ran | On |
| Force shutdown received (`force`) | `forceshutdown` received. **Always sent** | On |

Volume · media · keep-awake commands send no notification (one for every adjustment would be noise). Commands run from the desktop app's Commands tab also send no notification; they are only recorded in the log and in "last command".

### Schedules (`schedule`) ⏱

| Name (key) | When | Default |
|---|---|:--:|
| Schedule created (`created`) | A schedule was set from the app, WebUI, Telegram or SmartThings | Off |
| Schedule cancelled (`cancelled`) | That schedule was cancelled | Off |
| Schedule run (`executed`) | It ran at the scheduled time | On |
| Schedule replaced (`replaced`) | A new schedule replaced the existing one | On |

### Power & service (`power`) 🟢 🌙 🔴

| Name (key) | When | Default |
|---|---|:--:|
| Service started (boot) (`started`) | The service started after boot, a WoL wake or a restart. Includes version, boot time and external IP | On |
| Resumed from sleep (`resumed`) | Woke from sleep or hibernation (including how long it slept) | On |
| Service stopping (`stopping`) | Just before the service stops or the system shuts down. With the reason (shutdown, restart, sleep, hibernate) | On |

### Security (`security`) 🛡

| Name (key) | When | Default |
|---|---|:--:|
| Bad secret request (`unauthorized`) | A request with a wrong secret. Aggregated per source over 5 minutes | On |
| Login rate-limited (`login_limited`) | App or WebUI login blocked for 60 seconds after 5 failures | On |
| Unknown command (`unknown_command`) | The secret is right but the command does not exist | On |
| Settings changed (`config_changed`) | A security- or sharing-related setting changed (see below). Key names only, no values | On |
| Command from unknown chat (`unknown_chat`) | A message from a Telegram chat not on the allow list. Aggregated per chat over 5 minutes | On |

Keys reported by "Settings changed": `secret` · `port` · `webui_remote`, `telegram.*`, `smartthings.allowed_hubs` · `expose_session` · `expose_session_user` · `wol_mac`, `activity.enabled` · `activity.watch`, `media.enabled` · `media.now_playing`, `notify_pc.enabled`, and for presets only the changed slot numbers (`presets[1,3]`).

### System (`system`) 🆕 ⚠️

| Name (key) | When | Default |
|---|---|:--:|
| Update available (`update_available`) | A new release was found (10 minutes after the service starts, then every 24 hours, once per version) | On |
| Updated (`updated`) | Started with a different version than the previous run | On |
| Command failed (`exec_failed`) | A power command failed to run | On |
| Tray wake failed (`tray_wake_failed`) | The tray app used for grace notifications could not be started (no signed-in user, etc.) | On |

Regardless of the checkboxes, test messages (✅, [Send test]) and quiet hours digests (📋) are always sent. `ping` does not trigger notifications.

## 2. Checkbox rules

- Each category has a **master checkbox** with individual checkboxes under it. Turning the master off saves the whole category as off; turning it back on restores the individual checkboxes.
- **[All on] / [All off]** change everything at once.
- Keys missing from `config.json` use the defaults in the tables above. Values already saved as `false` are kept.

## 3. Security aggregation

`Bad secret request` (per source IP) and `Command from unknown chat` (per chat) send **the first one immediately** and open a 5-minute window. Repeats while the window is open are only counted, and are summarized in one message when the window closes.

```
🛡 Unauthorized request
┃ 12 requests with a bad secret from 192.168.1.77 (5 min)
```

## 4. Quiet hours

| Control | Key | Description |
|---|---|---|
| Use quiet hours | `enabled` | Off by default |
| Hours | `start`, `end` | 30-minute steps, default 22:00 – 07:00. **May cross midnight.** The start is included, the end is not. If they are equal, quiet hours are inactive |
| Security alerts bypass | `security_bypass` | On by default. The security category is sent immediately even during quiet hours |
| Send one digest when it ends | `digest` | On by default. When off, filtered notifications are dropped |

Notifications during quiet hours are held (up to 100; the count keeps going) and sent as **one digest** when quiet hours end. The digest contains the count and the last 3 notifications.

**Notifications that are always sent**: Grace period started, Force shutdown received, and the digest. The first two are the last chance for a person to cancel.

## 5. `/quiet` — pause notifications for a while

With Telegram control on, `/quiet 30m`, `/quiet 2h` or `/quiet 45` (minutes) pause notifications for 1 minute to 7 days. The same holding rules as quiet hours apply, and when the time is up or you send `/quiet off`, the held notifications arrive as one digest. While paused, `/status` shows when the pause ends.

> `/mute 30m` from v1.1.x still pauses notifications. But `/mute` without a time, and `/unmute`, **mute the PC** since v1.2.0 — [[Telegram|Telegram-EN]].

## 6. Suggested setups

| Goal | Settings |
|---|---|
| Only what matters | Turn on only Remote commands + Security and turn the other masters off |
| No disturbance at night | Quiet hours 22:00–07:00, security bypass on, digest on |
| A PC used like a server | Turn on all of Power & service and System |
