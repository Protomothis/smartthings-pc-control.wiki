> [한국어](텔레그램) · **English**

The service sends notifications through a Telegram bot and, if you want, takes commands through the same bot. It uses only outbound Bot API calls and `getUpdates` long polling, so **no open ports or webhooks are needed.** Everything is set up on the desktop app's **Telegram tab** (the Notifications tab in v1.1.x) and applies as soon as you save. Windows notifications (grace notifications, Send a message to the PC) work regardless of these settings.

## 1. Create a bot

1. In Telegram, send `/newbot` to [@BotFather](https://t.me/BotFather).
2. Enter a display name (e.g. `Home PC`) and a username (ending in `…_bot`).
3. Copy the **token** BotFather gives you (`123456789:AAH…`). Anyone who knows the token can control the bot, so do not share it.
4. Open a chat with the new bot and **send it any message.** The Chat ID can only be found after that.

To receive messages in a group, invite the bot to the group and send one message in the group (group Chat IDs are negative, like `-100…`). If you have several PCs, create **a separate bot for each PC** — [[Multiple PCs|Multiple-PCs-EN]].

## 2. Connect and test

1. Telegram tab → **Telegram connection → Bot token**: paste the token.
2. **[Find Chat ID]** → pick the chat in "Pick a chat". This also works with a token that is not saved yet. If you see "The bot has not received any messages…", repeat step 1-4.
3. **[Send test]** → "✓ Sent" appears and "✅ Test message" arrives in Telegram. The test uses the values you are editing, and is sent regardless of notifications being enabled, quiet hours or a pause.
4. Turn on **"Enable Telegram notifications"** and press **[Save]**. The bot status line changes to "Connected bot: @name".

| Test failure message | Cause |
|---|---|
| `Telegram is not configured: bot token is missing.` / `chat id is missing.` | The token or Chat ID is empty |
| `Telegram API error 401: Unauthorized` | A typo in the token, or the token was reissued in BotFather |
| `Telegram API error 400: Bad Request: chat not found` | The Chat ID is wrong, or nobody has sent the bot a message in that chat |
| `Bot token cannot be decrypted on this machine; enter it again.` | `config.json` was copied from another PC → enter the token again |

Choose what to receive under **Notifications to receive** on the same tab — [[Notification Categories and Quiet Hours|Notification-Categories-and-Quiet-Hours-EN]].

## 3. Display

| Setting | Description |
|---|---|
| Detail | `Full` (default): title · one key line · 2–4 field lines · time. `Simple`: title and the key line only |
| PC name | The first line of every message and bot reply (`🖥 name`). Empty uses the hostname |
| Language | No separate setting. Saving the Telegram tab records the **app language**, and messages, replies and buttons follow it |

Example — remote command grace period (`Full`):

```
🖥 DESKTOP-HOME
🔌 Remote command pending
┃ shutdown in 5 min — you can still cancel below
Command: shutdown
From: 192.168.1.10
Grace: 5 min
Executes at: 14:35:00
DESKTOP-HOME · 14:30:00
[Run now] [Cancel]
```

However the grace period ends, a result line (`✅ Cancelled · 14:32 · Telegram`, `▶️ Executed · 14:35 · timer`, `🔁 Replaced · 14:33`) is added under this message and the buttons go away.

## 4. Control the PC from Telegram

Control is **off by default**. Telegram tab → **Control from Telegram**:

1. "Enable Telegram notifications" must be on.
2. Turn on **"Allow Telegram commands to control this PC"**.
3. **Allowed Chat IDs**: comma-separated. **If left empty, only the Chat ID above** is allowed.
4. **[Save]**. The service starts polling right away and registers the bot's command menu (the list shown when you type `/`).

### Commands

Both `/command` and `/command@botname` are recognized, case-insensitively. Text that is not a command, and `/help` · `/start`, get the command list as a reply.

**Status and power**

| Command | Action |
|---|---|
| `/status` | PC name and version, uptime, active schedule (command, origin, time left), last remote command, keep awake, battery (laptops), media playing, running watched apps, when the notification pause ends |
| `/menu` | Button menu |
| `/lock` `/screenoff` `/screenon` | Run immediately |
| `/sleep` `/hibernate` `/restart` `/shutdown` | Without minutes: [Confirm] [Cancel] buttons → on [Confirm], runs **immediately with no grace period** |
| 〃 `[minutes]` (1–4320) | Schedules it (origin `telegram`). Replaces any existing schedule. Example: `/shutdown 30` |
| `/cancel` | Cancels the active schedule or grace period |
| `/now` | Runs the active schedule or grace period now |
| `/awake [minutes\|off]` | Keep awake. Without minutes = default duration, `0` = until turned off, at most 1440, `off` = turn off |

**Volume · media · messages · presets** (need a user signed in on the PC — [[PC Remote Features|PC-Remote-Features-EN]])

| Command | Action |
|---|---|
| `/vol [0-100\|+n\|-n]` | PC volume. Without a value: the current volume and mute state |
| `/mute` · `/unmute` | Turn **PC mute** on and off |
| `/play` `/pause` `/stop` `/next` `/prev` | Media playback control |
| `/np` | Media playing now (title and artist if sharing what is playing is on) |
| `/say text` | Show a Windows notification on the PC screen (200 characters, 10 per minute). Follows **Allow PC notifications** on the Settings tab |
| `/presets` | Preset list |
| `/run name\|number` | Run a preset. Example: `/run 3`, `/run Game mode` |

**Notifications**

| Command | Action |
|---|---|
| `/quiet 30m` · `2h` · `1h30m` · `45` | Pause notifications for 1 minute to 7 days. When it ends, held notifications arrive as one summary |
| `/quiet off` | Resume notifications |

> **Changed in v1.2.0:** `/mute` · `/unmute` now control **PC mute**. Pausing notifications moved to `/quiet`. Adding a time as before, like `/mute 30m`, still pauses notifications. While notifications are paused, `/unmute` only unmutes and adds a note that "`/quiet off` resumes them".

### Buttons

`/menu`:

```
[🔒 Lock]      [🖥 Screen off]
[🌙 Sleep]     [🔄 Restart]
[⏻ Shut down]  [⏱ Cancel schedule]
```

- Lock and Screen off run immediately.
- Sleep, Restart and Shut down change to "⚠️ **Shut down** – run it right now?" with [Confirm] [Cancel].
- Cancel schedule clears the active schedule, and the menu stays.

The [Run now] [Cancel] buttons on a grace notification work exactly like the same buttons on the Windows notification. If you press them after the grace period has already ended another way, the message is closed off with `⏹ Already handled`.

## 5. Safeguards

| Safeguard | Behavior |
|---|---|
| Allow list | Every message and button is checked against the Allowed Chat IDs (the Chat ID if empty). Other chats are ignored and trigger a "Command from unknown chat" security notification (aggregated per chat over 5 minutes) |
| Confirm buttons | Power commands run only after [Confirm] is pressed or minutes are given |
| Discard commands from before start-up | Messages queued when the service starts are dropped, not run |
| Ignore old commands | Messages sent more than **10 minutes** ago are not run; the bot replies "⏹ … sent while this PC was off or asleep, so it was not run" |
| Presets | Telegram sends only the slot number or name. What to run is stored only on the PC |
| Audit log | Commands that ran are recorded in `service.log` |

| Situation | Result |
|---|---|
| Command sent while the PC is asleep | Arrives after it wakes. Runs if sent within the last 10 minutes; otherwise the "old command" reply |
| Command sent while the PC is off | Dropped without a reply after boot |
| Network down | Retries at intervals from 1 second up to 60 seconds. The 10-minute rule applies to messages that arrive after recovery |

Turning on a PC that is off cannot be done from Telegram. Wake-on-LAN is handled by the [[SmartThings Edge Driver|SmartThings-Edge-Driver-EN]].

## 6. Token protection

The bot token is encrypted with Windows **DPAPI (machine scope)** and stored as `"bot_token": "dpapi:…"`; the app and API only show `****1234`. Saving with the token field empty or unchanged keeps it, and saving with **`-`** deletes it. A token in a `config.json` moved to another PC cannot be decrypted, so enter it again.

If the token leaks, someone else can intercept commands or send messages as the bot. Change the token with BotFather's `/revoke` and enter the new token in the app. For the full threat model see [[Security|Security-EN]].

If something goes wrong, see the Telegram section of [[Troubleshooting and FAQ|Troubleshooting-and-FAQ-EN]].
