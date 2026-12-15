> [한국어](데스크톱-앱-가이드) · **English**

The desktop app that opens when you run the exe manages the service through the local API (127.0.0.1:5002). The window has eight tabs — **Commands · Schedule · Presets · Sharing · SmartThings · Telegram · Settings · Logs** — and stays in the tray when you close it.

> [!NOTE]
> The screens on this page show the tab layout of v1.2.0 – v1.2.3. **Since v1.2.4** the app is a single home screen plus detail screens you open by tapping a card. Read the tab names used throughout this wiki as follows.
>
> | Old tab | Where it is now |
> |---|---|
> | Commands | Home **Quick actions** card (Screen Off · Suspend · Restart · Shutdown, Keep awake) |
> | Schedule | Home **Schedule** card |
> | Presets | Home **Presets** card → Presets screen |
> | SmartThings · Telegram · Sharing | Home **Connections** card → SmartThings · Telegram · Sharing screens |
> | Settings | Home **Settings** card → Service Settings · Service Management · Update, etc. |
> | Logs | **Logs** at the bottom of the home screen |
>
> Linux servers have no desktop app. They use the browser WebUI and the `setup` command ([[Install on Linux|Linux-Install-EN]]).

> In v1.1.x the **Network tab** became the **SmartThings tab** and the **Notifications tab** became the **Telegram tab**. Exposing session info moved to the new **Sharing tab**.

## Status bar

| Element | Description |
|---|---|
| Colored dot and text | Green "Service connected", red "Service unreachable (port 5002)", gray "Connecting..." |
| [Login] | Shown, together with "Login required", only after you pressed [Cancel] in the login window |
| Battery | Laptops only. For example `Battery 82% · charging` |
| Version | The running app version (`dev` for development builds) |
| Language | `한국어` / `English`. Follows the OS language at first; once changed, your choice is kept |

While the app is not connected to the service only the Settings tab can be used, and the app retries the connection every 5 seconds.

**Login** — on Windows signed in with an administrator account, the app connects without asking even if a secret is set (a local login that works only on this PC). For non-administrator accounts a **"Login"** dialog asks for the secret. After 5 failures in a row, login is locked for 60 seconds.

## Commands tab

<img src="images/gui-commands.png" alt="Commands tab" width="60%">

| Card | Contents |
|---|---|
| General | [Ping] [Lock] [Screen Off] [Screen On] — run without confirmation |
| Power (careful) | [Suspend] [Hibernate] [Restart] [Shutdown] [Force Shutdown] — run after the confirmation "Run 'Shutdown' on this PC now?" |
| Media | Now-playing info, ⏮ ⏯ ⏭, volume slider (sent when you release it), mute, playback device name |
| Keep awake | [On] toggle and duration (30 min · 1 h · 2 h · 4 h · Until turned off), time remaining |
| Presets | A [Run] button for each slot saved on the Presets tab |

Commands on this tab run **immediately, with no grace period**, and are recorded in the log and in SmartThings' **last command** (origin `app`). Media, Keep awake and Presets are covered in detail in [[PC Remote Features|PC-Remote-Features-EN]].

## Schedule tab

<img src="images/gui-schedule.png" alt="Schedule tab" width="60%">

| Area | Description |
|---|---|
| Countdown | `--:--` when nothing is scheduled. Otherwise `MM:SS`, `H:MM:SS` for an hour or more, `2d 3:15:00` for a day or more |
| Origin line | "SmartThings remote command · grace period" / "Scheduled from SmartThings" / "Scheduled from this app / WebUI" / "Scheduled from Telegram" |
| Command | Shutdown / Force Shutdown / Restart / Hibernate / Suspend / Lock |
| Delay | 16 presets from 5 minutes to 3 days (default 30 minutes) |
| [Start Schedule] / [Cancel Schedule] | Schedules after confirmation. A new schedule replaces the existing one |

When a schedule is set, a Windows notification with [Run now] / [Cancel] buttons appears, and the tray tooltip shows the time remaining. For details see [[Grace Period and Schedules|Grace-Period-and-Schedules-EN]].

## Presets tab

<img src="images/gui-presets.png" alt="Presets tab" width="60%">

Register programs, URLs and scripts that SmartThings and Telegram run by slot number (up to 10).

| Field | Description |
|---|---|
| Slot | 1–10. `Preset 1`…`Preset 10` in the SmartThings list and `/run <number>` in Telegram |
| Name | Up to 30 characters. Shown in the SmartThings names row and in Telegram `/presets` |
| Type | Program (`.exe`) · URL · app link (an `http(s)://` address, or a Windows app link such as `steam://rungameid/570` or `ms-settings:display`) · Script (`.ps1` · `.bat` · `.cmd`) |
| Path · Arguments | Full path. Arguments are separated by spaces; put values containing spaces in `"quotes"` (up to 32) |

Pick a file with [Browse] and try it before saving with [Test]. When you enter an app link, the app that will open it is shown under the path, e.g. `Opens in Steam`, and if no app on this PC opens that link you get a warning in advance. Links that open files or scripts, such as `file:` · `javascript:` · `search-ms:` · `ms-msdt:` · Office document links, cannot be saved, for security reasons. Presets run **as the user currently using the PC (the unlocked session)**, without a shell. Names must be unique.

- **Keep scripts in a folder only you can write to** (for example `Documents\scripts`). If you register a file directly under `C:\` or in a place other users can also modify, such as `C:\Users\Public`, you get a warning when you save.

<img src="images/gui-preset-warning.png" alt="Warning for a script other users can modify" width="60%">

- Editing presets and [Test] work only from **an administrator account on this PC**. They are locked in the WebUI on other devices and on standard user accounts.
- If you clear a slot that was in use or move it to another slot, the app asks you to confirm before saving that SmartThings routines using that slot will change (the same dialog as on the Sharing tab below).

Rules and security: "Presets" in [[PC Remote Features|PC-Remote-Features-EN#presets]].

## Sharing tab

<img src="images/gui-share.png" alt="Sharing tab" width="60%">

Choose what information about this PC **may be sent** to SmartThings and Telegram. Everything is off by default; only what you turn on is sent.

| Section | Controls |
|---|---|
| Session | Expose session info (lock, idle), Include user name |
| Now playing | Share what is playing — title · artist · album · app name. When off, only playing/paused |
| Running apps | Detect running apps, **Watch list** (Slot · Program file name · Label · delete), [Add], [Pick from running programs] |

The watch list holds one program per slot, Watch 1–5; a lower number takes priority. Programs are **told apart by executable file name only**, so a different program with the same name is matched too, and a program that runs for less than 10 seconds may be missed.

If you change or remove what a slot that was in use points to, SmartThings routines that use that slot as a condition will point to a different app, so the app asks you to confirm before saving.

<img src="images/gui-confirm-slot.png" alt="Slots change what they hold confirmation dialog" width="45%">

Editing the watch list also works only from an administrator account on this PC. For details see "Running-app detection" in [[PC Remote Features|PC-Remote-Features-EN#running-app-detection-watch-list-opt-in]].

## SmartThings tab

<img src="images/gui-smartthings.png" alt="SmartThings tab (addresses and IDs hidden)" width="60%">

[Refresh] at the top reloads the whole tab.

**SmartThings** section

| Item | Description |
|---|---|
| Connection status | `Hub 192.168.1.20 · driver v1.1.0 · last seen 3s ago`; without a hub, "No hub connected" |
| This PC's ID | 8-character short form and [Copy]. Matches `PC Control · <8 chars>` in the SmartThings device info |
| Discovery status | `Discovery responder on · Firewall rule OK · Last search from 192.168.1.105, 12s ago` |
| WoL adapter | The network adapter that receives the magic packet. The first entry is `Automatic (Ethernet · B4-2E-…)` |
| Allowed hubs | Empty allows all hubs. [Add current hub], [Remove] |

**Network / WoL** section — a summary line for the selected adapter ("WoL is on for Ethernet"), the external IP, and for each adapter its name, up/down, WoL state, MAC and IP.

Each item is explained under "Service-side settings" in [[SmartThings Edge Driver|SmartThings-Edge-Driver-EN]].

## Telegram tab

<img src="images/gui-telegram.png" alt="Telegram tab (Chat ID and bot name hidden)" width="60%">

| Section | Contents | Details |
|---|---|---|
| Telegram connection | Bot token, Chat ID, [Find Chat ID], [Send test], bot status, "Enable Telegram notifications" | [[Telegram|Telegram-EN]] |
| Control from Telegram | "Allow Telegram commands to control this PC", Allowed Chat IDs, list of main commands | [[Telegram|Telegram-EN]] |
| Notifications to receive | Master and individual checkboxes for the 5 categories, [All on] [All off] | [[Notification Categories and Quiet Hours|Notification-Categories-and-Quiet-Hours-EN]] |
| Quiet hours | Use, hours, Security alerts bypass, Send one digest when it ends | [[Notification Categories and Quiet Hours|Notification-Categories-and-Quiet-Hours-EN]] |
| Display | Detail (Simple / Full), PC name | [[Telegram|Telegram-EN]] |

## Settings tab

<img src="images/gui-settings.png" alt="Settings tab" width="60%">

| Section | Controls |
|---|---|
| Service Management | State (✓ Service running / ■ Service stopped / ✗ Service not installed) and [Install] · [Start] · [Uninstall]. All need UAC approval — [[Install on Windows|Windows-Install-EN]] |
| Service Settings | Port (default 5001, applies after a restart; the local API is port+1), Secret, Remote grace (`Off (run immediately)` · 10 s · 30 s · 1 min · 5 min · 10 min · 30 min), Allow browser WebUI access (local+LAN) |
| Media & notifications | Allow remote volume and media control, Allow PC notifications, [Test notification] |
| Tools | [Open WebUI (browser)], [Restart Service] |
| App | Start in tray at login (default on), Check for updates on startup (default on), [Check for updates] — [[Auto-Update and Signing|Auto-Update-and-Signing-EN]] |

If you change the port and restart the service, the app connects to the new port without being restarted. For the browser WebUI, see "WebUI and local API" in [[Security|Security-EN]].

## Logs tab

<img src="images/gui-logs.png" alt="Logs tab (filter in use)" width="60%">

The last 100 lines of `service.log`. **Auto-refresh (3s)**, [Refresh], [Open log file], [Open folder], **Filter…** (case-insensitive substring match). The tray app's own log (`gui.log`) is in `%LOCALAPPDATA%\SmartThings PC Control\`.

## Save bar

- The Presets · Sharing · SmartThings · Telegram · Settings tabs have a save bar at the bottom. [Save] is enabled only when something has changed, and the tab title gets a `•`.
- If you switch tabs or close the window with unsaved changes, the app asks **[Keep editing] · [Don't save] · [Save]**.
- Each tab saves only its own values. Saving one tab, reconnecting to the service or changing the language keeps your edits on the other tabs.
- The window does not freeze while saving, running a command or restarting; only the button you pressed stays disabled until the response arrives.

## Tray icon

| Action | Result |
|---|---|
| Left click | Opens the window |
| Right click | Menu: Open · status (connection, schedule time remaining) · Commands ▸ Lock, Screen Off · Cancel Schedule · Open WebUI (browser) · Exit |
| Hover | Connection status and schedule time remaining |

The window's ✕ does not quit the app; it hides it in the tray. To quit completely use the tray menu → **Exit** (the service keeps running). Running the exe again brings the existing window to the front instead of opening a new one. You can also open it with the **SmartThings PC Control** shortcut in the Start menu.
