> [한국어](원격-명령-유예와-예약) · **English**

Shutdown, restart, sleep and hibernate commands from SmartThings do not run right away; they run **after a grace period (5 minutes by default)**. This gives you a chance to cancel when an automation fired by mistake or you are still working. The grace period uses the same **single schedule slot** as schedules set from the app, Telegram and SmartThings, so it shares their screens and cancel paths.

## 1. Commands the grace period applies to

| Item | Details |
|---|---|
| Applies to | `shutdown` `restart` `suspend` `hibernate` from SmartThings (when the driver's `버튼 실행 방식 (Button mode)` or `mode` follows the grace period) |
| Does not apply to | `forceshutdown` (always immediate), `lock` `turnscreenoff` `turnscreenon`, and commands run directly from the app, WebUI, tray or Telegram |
| Default | On, 5 minutes (`shutdown_grace: true`, `grace_seconds: 300`) |

When a command arrives, the service does the following.

1. Registers the command in the schedule slot and starts the timer.
2. If the tray app is not running, starts it in the logged-in user's session. If no user is logged in, a "Tray wake failed" notification is sent.
3. The tray app shows a **"Power command scheduled"** toast with [Run now] and [Cancel] buttons.
4. If Telegram is on, it sends a **"🔌 Remote command pending"** message with the same two buttons.
5. The SmartThings device shows the schedule summary and a countdown.
6. When the time is up, the command runs.

## 2. Grace period length

Settings tab → Service Settings → **Remote command grace**:

| Option | `shutdown_grace` | `grace_seconds` |
|---|---|---|
| Off (run immediately) | `false` | (keeps the last value) |
| 10 s / 30 s / 1 min / 5 min / 10 min / 30 min | `true` | 10 / 30 / 60 / 300 / 600 / 1800 |

Through the API or `config.json` you can set any value from 5 to 3600 seconds, and the app adds that value to the list. Changes take effect as soon as you save.

## 3. Cancel and run-now paths

| Path | Cancel | Run now |
|---|---|---|
| Windows toast | [Cancel] | [Run now] |
| Tray right-click menu | Cancel Schedule | – |
| App Schedule tab / browser WebUI | [Cancel Schedule] | – |
| SmartThings device | Switch on, or `Cancel schedule` in the delay list | – |
| Telegram grace message | [Cancel] | [Run now] |
| Telegram commands | `/cancel`, [⏱ Cancel schedule] in `/menu` | `/now` |
| API | `DELETE /api/schedule` | – |

Where it was cancelled from is recorded in the result line of the Telegram grace message (`✅ Cancelled · 14:32 · tray`) and in the "Grace cancelled" notification.

## 4. Force shutdown

`forceshutdown` shuts down immediately with `shutdown /s /f /t 0`, with no grace period. It is meant for when an unresponsive PC must be turned off, and unsaved work is lost. The "Force shutdown received" notification is always sent, even during quiet hours.

**Keep awake** ([[PC Remote Features|PC-Remote-Features-EN]]) only blocks automatic (idle) sleep. Grace-period and scheduled shutdowns and sleeps still run while keep awake is on.

## 5. Scheduling directly on the Schedule tab

- **Command**: Shutdown / Force Shutdown / Restart / Hibernate / Suspend / Lock
- **Delay**: 5 · 10 · 15 · 30 · 45 minutes, 1 · 1.5 · 2 · 3 · 4 · 6 · 8 · 12 hours, 1 · 2 · 3 days (default 30 minutes). With Telegram `/shutdown 45` or the API you can use any value from 1 to 4320 minutes.
- **[Start Schedule]** → confirm → scheduled. If the app is open, a [Run now]/[Cancel] toast appears as well.

## 6. Only one schedule

There is **one** schedule slot. When a new schedule comes in (a grace period, or a schedule from the app, Telegram or SmartThings), the existing one is cancelled and the new one takes its place.

- The Schedule tab shows "Replaced the existing schedule 'Shutdown' (this app)".
- A "Schedule replaced" notification is sent, and the Telegram grace message of the replaced schedule changes to `🔁 Replaced · 14:32`.

## 7. Origins

| Origin | Created by | Schedule tab label | Wakes the tray app |
|---|---|---|:--:|
| `remote` | Grace period of a SmartThings command | "SmartThings remote command · grace period" | ✓ |
| `smartthings` | A schedule set in SmartThings by picking a time | "Scheduled from SmartThings" | – |
| `ui` | App Schedule tab, WebUI, API | "Scheduled from this app / WebUI" | – |
| `telegram` | `/shutdown 30` and the like | "Scheduled from Telegram" | – |

The toast title is "Power command scheduled" for a grace period and "Scheduled (this app)" for everything else. The related notification events (grace started, cancelled, run; schedule created, cancelled, run, replaced) are in [[Notification Categories and Quiet Hours|Notification-Categories-and-Quiet-Hours-EN]].
