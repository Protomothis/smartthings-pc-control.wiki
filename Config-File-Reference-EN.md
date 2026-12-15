> [한국어](설정-파일-레퍼런스) · **English**

> This page is for Windows. On a Linux server the settings live in `/etc/smartthings-pc-control/config.json` (root only, 0600) with the same keys, and you change them with `sudo smartthings-pc-control setup` or the WebUI. After a change, run `sudo systemctl restart smartthings-pc-control`. State files are in `/var/lib/smartthings-pc-control/`.

All service settings are in a single `config.json` in the same folder as the exe. You normally edit it through the desktop app (or the WebUI or API). Every value except `port` and `webui_remote` takes effect as soon as it is saved.

> **Only administrators can read and write `config.json`** (SYSTEM and Administrators only; it is rewritten with those permissions on every save). To edit it by hand you need **an editor started as administrator**. Non-secret values the tray app needs are written separately to `tray.json` (section 4).

## 1. Full example

The service writes every key when it saves. Below are the v1.2.0 defaults (only `bot_token` is a sample value).

```json
{
  "port": 5001,
  "secret": "",
  "webui_remote": false,
  "shutdown_grace": true,
  "grace_seconds": 300,
  "telegram": {
    "enabled": false,
    "bot_token": "dpapi:AQAAANCMnd8BFdERjHoAwE...",
    "chat_id": "",
    "control_enabled": false,
    "allowed_chat_ids": [],
    "detail": "full",
    "lang": "ko",
    "pc_name": "",
    "quiet_hours": { "enabled": false, "start": "22:00", "end": "07:00", "security_bypass": true, "digest": true }
  },
  "smartthings": {
    "allowed_hubs": [],
    "expose_session": false,
    "expose_session_user": false,
    "wol_mac": ""
  },
  "notify": {
    "remote":   { "received": true, "grace_scheduled": true, "grace_cancelled": true, "executed": true, "force": true },
    "schedule": { "created": false, "cancelled": false, "executed": true, "replaced": true },
    "power":    { "started": true, "resumed": true, "stopping": true },
    "security": { "unauthorized": true, "login_limited": true, "unknown_command": true, "config_changed": true, "unknown_chat": true },
    "system":   { "update_available": true, "updated": true, "exec_failed": true, "tray_wake_failed": true }
  },
  "awake": { "default_minutes": 60, "keep_display": false },
  "activity": { "enabled": false, "watch": [] },
  "media": { "enabled": true, "now_playing": false },
  "notify_pc": { "enabled": true },
  "presets": []
}
```

## 2. Keys

In the "Applies" column, **now** = on save, **restart** = after a service restart (Settings tab → Tools → [Restart Service]).

### Top level

| Key | Type | Default | Applies | Description |
|---|---|---|---|---|
| `port` | int 1–65535 | 5001 | restart | Command port. The local API uses `port`+1. After changing it, run `install` again to update the firewall rules |
| `secret` | string | `""` | now | Secret used for SmartThings authentication and for app/WebUI login. Empty means no authentication |
| `webui_remote` | bool | `false` | restart | Opens the browser WebUI to the LAN and adds a firewall rule. Ignored if `secret` is empty |
| `shutdown_grace` | bool | `true` | now | Turns the grace period for remote power commands on or off |
| `grace_seconds` | int 5–3600 | 300 | now | Grace period length (seconds) |

### `smartthings`

Settings for the `/st/v1` API used by the [[SmartThings Edge Driver|SmartThings-Edge-Driver-EN]]. They are edited in the app's **SmartThings tab** (Allowed hubs, WoL adapter) and **Sharing tab** (session), and all apply immediately. The SSDP discovery responder is always on; there is no key to turn it off.

| Key | Type | Default | Description |
|---|---|---|---|
| `allowed_hubs` | string[] | `[]` | Hub IPs allowed to call `/st/v1/*`. **Empty allows all** (authentication by secret only). Requests from other sources get `403` |
| `expose_session` | bool | `false` | Sends the lock state and idle time to the driver. Idle time is only available while the tray app is running |
| `expose_session_user` | bool | `false` | Also sends the signed-in user name. Only effective when `expose_session` is on |
| `wol_mac` | string | `""` | MAC of the adapter to use for Wake-on-LAN. **Empty means automatic** (in order: the adapter the hub request came in on → WoL enabled → WoL supported → first adapter with a MAC; virtual adapters go last). Accepts `B4-2E-99-45-B4-F5`, `b4:2e:99:45:b4:f5` and `b42e9945b4f5`. If it matches no adapter, it falls back to automatic |

A leftover `discovery` key in an old file is ignored and removed on the next save.

### `telegram`

Edited in the Telegram tab. All apply immediately.

| Key | Type | Default | Description |
|---|---|---|---|
| `enabled` | bool | `false` | Sends notifications. Control also requires this to be `true` |
| `bot_token` | string | `""` | `dpapi:` + DPAPI (machine scope) ciphertext. A plaintext value is also read and gets encrypted on the next save. If this PC cannot decrypt it, it is cleared and a warning is logged |
| `chat_id` | string | `""` | Chat that receives notifications (negative for groups) |
| `control_enabled` | bool | `false` | Accepts Telegram commands |
| `allowed_chat_ids` | string[] | `[]` | Chats allowed to issue commands. If empty, only `chat_id` |
| `detail` | `"simple"` \| `"full"` | `"full"` | Message detail level |
| `lang` | `"ko"` \| `"en"` | `"ko"` | Message language. Overwritten with the app language when the Telegram tab is saved |
| `pc_name` | string | `""` | PC name in the message header. Host name if empty |
| `quiet_hours.enabled` | bool | `false` | Use quiet hours |
| `quiet_hours.start` / `end` | `"HH:MM"` | `"22:00"` / `"07:00"` | Local time. If `end` is earlier, the window crosses midnight |
| `quiet_hours.security_bypass` | bool | `true` | Security alerts are sent even during quiet hours |
| `quiet_hours.digest` | bool | `true` | Sends one digest when quiet hours end. If `false`, held messages are dropped |

### `notify`

`notify.<category>.<event>`: bool. The 21 events and their defaults are in [[Notification Categories and Quiet Hours|Notification-Categories-and-Quiet-Hours-EN]]. Applies immediately. The default for `power.stopping` is `true` (if the file already says `false`, it stays that way).

### `media` · `notify_pc`

Edited in Settings tab → **Media & notifications** and in the Sharing tab. Applies immediately. For details on how they work, see [[PC Remote Features|PC-Remote-Features-EN]].

| Key | Type | Default | Description |
|---|---|---|---|
| `media.enabled` | bool | `true` | Allows remote volume, mute and media commands (SmartThings, Telegram) |
| `media.now_playing` | bool | `false` | Sends the title, artist, album and app of what is playing (opt-in). When off, only the playback state |
| `notify_pc.enabled` | bool | `true` | Allows SmartThings and Telegram to show notifications on the PC screen. When off, `/st/v1/notify` returns `403` |

### `presets`

Edited in the Presets tab. Applies immediately. Up to 10.

| Key | Type | Description |
|---|---|---|
| `slot` | int 1–10 | Must be unique |
| `name` | string ≤ 30 chars | Name shown in the SmartThings name row and in Telegram `/presets`. **Must be unique** (case-insensitive), so that Telegram `/run name` points to exactly one preset. No leading or trailing spaces |
| `type` | `"program"` \| `"url"` \| `"script"` | Kind |
| `path` | string | `program`: full path to an `.exe` · `url`: an `http(s)://` address (host required) or a Windows app link (`steam://…`, `ms-settings:…`; `file:`, `javascript:`, `search-ms:` and the like are rejected) · `script`: `.ps1`, `.bat`, `.cmd` |
| `args` | string[] ≤ 32 | Arguments (optional). Not allowed for `url` |

```json
"presets": [
  { "slot": 1, "name": "Game mode", "type": "program", "path": "C:\\Program Files\\Steam\\steam.exe", "args": ["-bigpicture"] },
  { "slot": 3, "name": "Dashboard", "type": "url", "path": "https://example.com" },
  { "slot": 4, "name": "Dota 2", "type": "url", "path": "steam://rungameid/570" }
]
```

If a save breaks these rules (including duplicate names), the API rejects it with `400`. In a hand-edited file, invalid entries are ignored one by one and logged; if slots or names collide, the later entry is dropped.

Presets run with the permissions of **the user currently using the PC** (the unlocked session). Keep scripts somewhere only you can modify, such as your Documents folder. If other accounts can modify them, the preset still saves but the app shows a warning ([[Security|Security-EN]]).

### `activity`

Edited by **Detect running apps** in the Sharing tab. Applies immediately (re-read every 10 seconds).

| Key | Type | Default | Description |
|---|---|---|---|
| `activity.enabled` | bool | `false` | Turns detection on (opt-in) |
| `activity.watch` | object[] ≤ 5 | `[]` | Watch list |
| `watch[].slot` | int 1–5 | – | Watch slot = priority = SmartThings routine condition "Watch N". Must be unique |
| `watch[].process` | string | – | `.exe` file name without a path (case-insensitive, no duplicates in the list) |
| `watch[].label` | string ≤ 30 chars | file name without `.exe` | Display name |

```json
"activity": { "enabled": true, "watch": [
  { "slot": 1, "process": "steam.exe", "label": "Steam" },
  { "slot": 3, "process": "obs64.exe", "label": "OBS" }
] }
```

### `awake`

| Key | Type | Default | Description |
|---|---|---|---|
| `awake.default_minutes` | int 0–1440 | 60 | Length of a keep-awake request that gives no length (Telegram `/awake`, a driver command without a value). 0 = until turned off |
| `awake.keep_display` | bool | `false` | Also keeps the display on while keep-awake is active |

These two keys have no controls in the app. To change them, edit `config.json` and restart the service. Whether keep-awake is on or off is not a setting and is not saved.

## 3. Read and write rules

- **Missing keys use their defaults.** Old files are read as they are.
- **On a parse error** the service logs `WARNING: config.json 파싱 실패 (기본값 사용)` (parse failed, using defaults) and runs with defaults (the file is not overwritten).
- **After editing the file directly**, restart the service. The service does not watch the file.
- **API POST** (`POST /api/config`, used by the app and WebUI):
  - Omitted keys keep their current values.
  - `telegram.bot_token`: `""` or the masked value = keep, `"-"` = delete, anything else = new token.
  - `allowed_chat_ids` · `allowed_hubs` · `activity.watch` · `presets`: omitted = keep, `[]` = clear.
  - If you send a `notify` object, missing events are filled with defaults.
  - `grace_seconds` 0 or omitted = keep.
  - `webui_remote: true` without a secret = 400. Breaking the preset or watch list rules = 400.
  - A save that **changes** `presets` or `activity.watch` can only come from the app running under an administrator account on this PC (local login). Anything else (browser WebUI, secret login) gets `403 {"error":"local_only"}`. Omitting them or sending the same values does not count as a change — see [[CLI and API Reference|CLI-and-API-Reference-EN]].
  - In settings read by a session that is not a local login, preset `path` is `""` and `args` is omitted.
- When a security- or sharing-related key changes, the "Settings changed" security alert carries only the changed **key names** ([[Notification Categories and Quiet Hours|Notification-Categories-and-Quiet-Hours-EN]]).

## 4. Other files

**Install folder (next to the exe)** — an administrator-only folder.

| File | Contents |
|---|---|
| `config.json` | Settings. Read/write for SYSTEM and Administrators only |
| `state.json` | `last_version` (last version that ran → "Updated" notification), `last_notified_tag` (new version already announced). Same permissions as `config.json`. Safe to delete |
| `tray.json` | Non-secret values the tray app reads without logging in: `port`, `smartthings.expose_session`, `media.enabled`, `media.now_playing`. Rewritten whenever the service saves. Readable by regular users |
| `service.log` | Service log. Rotates to `.1` → `.2` → `.3` past 512 KB |
| `update\` | Administrator-only copy that auto-update re-verifies just before installing. Removed when done |
| `smartthings-pc-control.exe.old` | Previous exe left briefly after a replacement. The service deletes it on its next start |

**User folder** — `%LOCALAPPDATA%\SmartThings PC Control\`

| File | Contents |
|---|---|
| `gui.log` | Tray app log and auto-update steps (`[update]`). Cleared past 1 MB. If it cannot be written, `%TEMP%\smartthings-pc-control-gui.log` |
| `update\` | Auto-update downloads (if not writable, `%TEMP%\smartthings-pc-control\update\`) |

The app's own preferences (language, start at login, update check) are stored per user in `%APPDATA%\fyne\com.protomothis.smartthings-pc-control\`.

## 5. Moving to another PC

1. Install on the new PC ([[Install on Windows|Windows-Install-EN]]).
2. As administrator, copy `config.json` next to the exe and restart the service. The secret, grace period, notifications, quiet hours, presets and watch list are used as they are. Check that the preset paths exist on the new PC.
3. **Enter the bot token again** (DPAPI is tied to the PC). The Telegram tab shows "No bot token saved".
4. The new PC is a different device to SmartThings. With the PC and PC Control running, add it with [Scan nearby].
