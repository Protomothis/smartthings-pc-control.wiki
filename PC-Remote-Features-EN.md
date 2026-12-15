> [한국어](PC-원격-기능) · **English**

PC app **v1.2.0** added features beyond power — volume and media, now-playing info, sending a message to the PC, presets, running-app detection (watch list), keep awake, and laptop battery. To use them from SmartThings you also need driver **1.1.0** (the channel updates it automatically). If the PC app is too old, the new rows show `Needs PC app v1.2.0` and send no commands.

| Feature | PC app | SmartThings | Telegram | Default |
|---|---|---|---|---|
| Volume · mute · media | Commands tab, **Media** card | Media group (standard rows) | `/vol` `/mute` `/unmute` `/play` `/pause` `/stop` `/next` `/prev` | On |
| Now playing | Sharing tab, **Share what is playing** | Track info row | `/np`, `/status` | Off |
| Send a message to the PC | Settings tab, **Media & notifications** | **Send a message to the PC** row · routine action | `/say text` | On |
| Presets | **Presets** tab, [Run] on the Commands tab | Preset list · routine action | `/presets` `/run` | None |
| Running-app detection | Sharing tab, **Detect running apps** | **Watch list** card · routine conditions Watch 1–5 | `/status` | Off |
| Keep awake | Commands tab, **Keep awake** | Switch on the **Keep awake** card | `/awake` | Off |
| Battery | Status bar | **Battery** card (laptops only) | `/status` | Automatic |

**Features that need a signed-in user**: volume · media · sending a message to the PC · presets. The service runs them in the session of **the user currently using the PC** — an unlocked session comes first (if there is a Remote Desktop session next to a locked console, that one), and if all are locked, the console. If there is no user, SmartThings shows `No user signed in` and Telegram replies "Nobody is logged in to this PC".

## Volume · mute · media

- Volume and mute apply to the **default playback device**. Changing the volume leaves mute as it is.
- Play · pause · stop · previous/next track are sent **directly to the app that is playing**; if no such app is found, media keys are used instead.
- The SmartThings media group uses standard capabilities, so it works as-is in routine actions and conditions. The play button follows the PC's actual playback state.
- Telegram: `/vol` (current value), `/vol 30` (0–100), `/vol +10`, `/vol -10`, `/mute`, `/unmute`, `/play` `/pause` `/stop` `/next` `/prev`.
- To turn it off: Settings tab → Media & notifications → **Allow remote volume and media control** (`media.enabled`). When off, SmartThings shows `Media control is off`.
- The current volume and playback state are read and sent by the **tray app** every 3 seconds. If the session that receives the command has no tray app (the tray runs only in a Remote Desktop session, or right after installing or restarting the service), **the service reads that session's volume and playback state directly** — right after start-up, when the session changes, and after that at most once every 30 seconds. So commands are not blocked with `No user signed in` just because there is no tray.

> Since v1.2.0, Telegram `/mute` · `/unmute` **mute the PC**. Pausing notifications is `/quiet` — [[Notification Categories and Quiet Hours|Notification-Categories-and-Quiet-Hours-EN]].

## Sharing what is playing (opt-in)

Turn on Sharing tab → **Share what is playing** (`media.now_playing`, default off) to send the title · artist · album · app name of what is playing to SmartThings and to Telegram `/np`.

- For browsers, the **tab title** (a YouTube video title, for example) is sent as the title.
- File paths, URLs and thumbnails are not sent.
- When it is off, only whether something is playing or paused is sent, and the SmartThings track info row reads `Now playing is off`.

## Sending a message to the PC

Text sent from SmartThings or Telegram appears on the PC screen as a **Windows notification**. Only the text is shown; no links or buttons are attached.

| From | How |
|---|---|
| SmartThings detail view | Type the text in the **Send a message to the PC** row. The row keeps the last text sent |
| SmartThings routine | Action → PC device → **Send a message to the PC** |
| Telegram | `/say The front door opened` |
| PC app | Settings tab → Media & notifications → [Test notification] |

- Text can be up to **200 characters**, and each sender can send up to **10 per minute**. Line breaks become spaces and control characters are removed.
- To turn it off: Settings tab → Media & notifications → **Allow PC notifications** (`notify_pc.enabled`). [Test notification] works regardless of this switch.
- Status rows when SmartThings could not send: `PC notifications are off` · `No user signed in` · `Try again shortly` (more than 10 per minute).
- If the notification does not appear as a banner, check **SmartThings PC Control** and Do Not Disturb (Focus) under Windows Settings → System → Notifications. The app registers its notifications by creating a Start menu shortcut with the same name.

## Presets

Run actions registered on the **Presets tab** (up to 10) remotely **by slot number**. What to run is stored only on this PC; SmartThings and Telegram send only the number.

| Type | Path | How it runs |
|---|---|---|
| Program | `.exe` with a full path | Arguments as given, no shell |
| URL | `http://` · `https://` | Default browser. No arguments |
| Script | `.ps1` · `.bat` · `.cmd` | `.ps1` through PowerShell (`-NoProfile -ExecutionPolicy Bypass -File`), batch files through `cmd.exe`. `"` and `%` cannot be used in the path or arguments |

- Names up to 30 characters, up to 32 arguments. The working folder is the folder the file is in.
- **Names must be unique** (case-insensitive), so that `/run <name>` points to exactly one preset.
- Changing or removing what a slot that was in use points to also changes the routines that use that slot, so the app asks **"Slots change what they hold"** before saving.
- Presets run **with the permissions of the user currently using the PC (the unlocked session)**. Not with SYSTEM permissions, and possibly not as the person who registered the preset.
- SmartThings: list `Preset 1`…`Preset 10`, names row `1 Game mode · 2 Start stream`. When run, the list shows `Preset 3 started` for 5 seconds; an empty slot shows `Preset 7 is empty`.
- Telegram: `/presets` (list), `/run 3` or `/run Game mode`. If the number is not a filled slot, the bot looks it up again as a name — `/run 2077` runs the preset named `2077` because there is no slot 2077.
- On failure, Telegram · SmartThings · WebUI show **only the file name** (e.g. `File not found: run.ps1`). The full path and error are written only to `service.log`.
- When presets change, the "Settings changed" security notification carries **only the changed slot numbers** (`presets[1,3]`). Paths and arguments are not included.

**Keep scripts in a folder only you can modify** (for example your Documents folder). Anyone who can modify that file can decide what a remote button runs. If the program or script file, or its folder, can be modified by anyone other than administrators · SYSTEM · the file owner · the user it runs as, saving and [Test] still work but the app warns you. The install folder is admin-only and cannot be modified without administrator rights, so do not put scripts there either.

**Editing works only in the app on an administrator account on this PC.** Editing presets and [Test] require the local login that the app gets on an administrator account; a secret login (the browser WebUI, or the app on a non-administrator account) can only view them, and paths and arguments are hidden too. Running presets remotely still works.

## Running-app detection (watch list, opt-in)

<img src="images/phone-watch-card.png" alt="Watch list card in the SmartThings app" width="50%">

Turn on Sharing tab → **Detect running apps** (`activity.enabled`, default off) and add programs to the **Watch list**.

- Up to **5**, one per slot **Watch 1–5**. **A lower number takes priority** (empty slots are fine).
- Programs are entered as **file name only**, without a path (`steam.exe`, case-insensitive, no duplicates). Labels are up to 30 characters; left empty, the label is the file name without `.exe`.
- [Pick from running programs] shows the list of programs running now on this PC's screen only, and adds only the ones you pick.
- While detection is on, the app checks every 10 seconds (immediately after saving). **The only things that leave the PC are the file name, label and running state of the programs on the list.** Names of programs not on the list are not stored, logged or sent.
- Like presets, editing the watch list and the running-program list work **only in the app on an administrator account on this PC**. Turning detection on or off does not have this restriction.

**Limitation — programs are told apart by executable file name only.**

- A different program with the same name also counts as running.
- Store apps show up under their host process name (`ApplicationFrameHost.exe`, etc.).
- Programs that run for less than 10 seconds may be missed.
- Sessions are not distinguished, so **programs started by other users** count too.

**SmartThings** — the PC device gets one **Watch list** card. No separate device is created per app.

| Row | Value |
|---|---|
| Running apps | The running app with the lowest number: `Steam`, `Steam +1` if two or more run, `None` if none, `Detection off` if detection is off. `PC off` when the PC is off, `PC app not responding` when the PC app has stopped |
| Watch 1 … Watch 5 | `Running` / `Stopped` / `Empty` |
| Watch names | `1 Steam · 3 OBS` (up to 12 characters per name) |

The card on the main screen shows the first three (Running apps · Watch 1 · Watch 2).

**Routine conditions** are when **Watch 1**–**Watch 5** on the PC device become `Running` / `Stopped`. Example: "When Watch 1 becomes Running, set the living room lights to the 'Game' scene".

- Moving an app to another slot also changes which app the routines using that slot point to. So the app asks **"Slots change what they hold"** (`Watch 2: Steam → OBS`) before saving. Removing an app from the list makes its slot `Empty`, and routines on that slot no longer match.
- If detection is turned off for a while, the PC is off or asleep, only the PC app has stopped, or the connection drops, the slots **keep their last value** — no false "stopped" routines run.
- **When the PC actually shuts down or restarts**, slots that were running become `Stopped` right away. "Stopped" routines also run when the PC shuts down.
- Right after you edit the list or turn detection on, slots that were running do not change to `Stopped` **until the PC app finishes its first check**.
- When several slots change at once, SmartThings does not guarantee the order in which routines run.
- Telegram `/status`: `Activity: Steam running · 1 more`.
- Not available in the browser WebUI.

## Keep awake

Keeps the PC from going into **automatic (idle) sleep** for a set time.

- Shutdown and sleep you trigger yourself or send remotely **still run**.
- It does not prevent the display from turning off. To keep the display on as well, set `awake.keep_display: true` in `config.json`.
- It turns off when the service restarts (the remaining time is not carried over).

| From | How |
|---|---|
| PC app | Commands tab → Keep awake → [On] toggle, duration 30 min · 1 h · 2 h · 4 h · Until turned off |
| Telegram | `/awake` (default duration), `/awake 90` (minutes, 0 = until turned off, at most 1440), `/awake off`. Sending it again while on starts a new duration from now |
| SmartThings | The switch on the **Keep awake** card. The duration is the device preference **잠들지 않기 시간 (Keep-awake min)** (default 60 minutes, 0 = until turned off, at most 1440). It is a standard switch, so it works in routine actions and conditions |

For requests that give no duration, the default is `awake.default_minutes` (default 60, 0–1440).

## Laptop battery

Only PCs with a battery show the level and charging state — in the app's status bar (`Battery 82% · charging`), Telegram `/status`, and the SmartThings **Battery** card (level % and power source).

- Example SmartThings routine condition: "When the battery is 20% or lower, turn on the charger plug".
- After the PC reports a battery twice in a row, the driver moves the device to a layout with the battery card. Desktops do not get an empty battery card.

## Related pages

- [[SmartThings Edge Driver|SmartThings-Edge-Driver-EN]] — screens, routine examples, troubleshooting
- [[Telegram|Telegram-EN]] — full command list
- [[Config File Reference|Config-File-Reference-EN]] — `media` · `notify_pc` · `presets` · `activity` · `awake` keys
- [[Security|Security-EN]] — what leaves the PC
