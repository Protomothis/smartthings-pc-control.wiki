> [한국어](문제-해결과-FAQ) · **English**

> For problems on a Linux server, see the "Troubleshooting" section of [[Install on Linux|Linux-Install-EN]] first. This page mainly covers Windows PCs.

Almost every diagnosis starts in the app's **Logs tab** (or `service.log` next to the exe). It helps to skim the last section, "Reading the logs", first.

## Frequently asked questions

### Windows Defender removed the app

It's a false positive. Releases aren't code-signed yet, so right after a new version Defender sometimes flags it with a name ending in `!ml` (a machine-learning guess), such as `Program:Script/Wacapew.A!ml`.

1. In **Windows Security → Virus & threat protection → Manage settings → Add or remove exclusions**, add the install folder as a **Folder** exclusion: `C:\Program Files\SmartThings PC Control` for the installer, or the folder of your exe.
2. Run the installer from [Releases](https://github.com/Protomothis/smartthings-pc-control/releases/latest) again. Your settings (`config.json`) stay.
3. Tell us the detection name and version in an [issue](https://github.com/Protomothis/smartthings-pc-control/issues), and we'll submit that version to Microsoft as a false positive.

If the file didn't come from GitHub Releases, delete it instead of excluding it.

### Screen on doesn't work on my laptop

It is a modern standby (S0) laptop: `powercfg /a` lists `Standby (S0 Low Power Idle)`. On these, turning the screen off soon enters Windows standby, which wakes only on real keyboard or mouse input or the power button. Since v1.2.7 a remote Screen off uses Windows' own display timer (set to one second for a moment, then put back once the display is off). A display turned off that way does not lead into standby, so music and the network keep going and Screen on works. Plugged in, it stays awake until the screen is on again; on battery it holds for the sleep timeout plus about 5 minutes, then sleeps as before.

### Volume or notification commands say the tray app is not running

If you quit the tray from its menu, it is not started again until you next sign in. Open the app from the Start menu. These commands also don't work while nobody is signed in.

### Crash records and reporting a problem

- If something quits unexpectedly, turn on **Settings → Service Settings → Advanced → Debug mode**; the next crash leaves a record in a `crash\` folder.
- To report a problem, use **Settings → Report a problem** on the home screen. It gathers PC info and logs with personal details masked and opens a GitHub issue, or saves a zip you can attach elsewhere.

## 1. After upgrading to v1.2.0

| What changed | What to do |
|---|---|
| The tabs are now **Commands · Schedule · Presets · Sharing · SmartThings · Telegram · Settings · Logs** | Network tab → **SmartThings tab**, Notifications tab → **Telegram tab**. Session info exposure is in the **Sharing tab** — [[Desktop App Guide|Desktop-App-Guide-EN]] |
| Telegram `/mute` **mutes the PC** instead of pausing notifications | To pause notifications use `/quiet 30m` · `/quiet 2h` · `/quiet off`. With a duration, such as `/mute 30m`, it pauses notifications as before |
| `config.json` cannot be opened in Notepad | The install folder and `config.json` are now administrator-only. **Run Notepad as administrator** to open it |
| Preset scripts in the install folder cannot be edited | Same reason. Put scripts somewhere else, such as your Documents folder, and change the preset path |
| `gui.log` is no longer next to the exe | Moved to `%LOCALAPPDATA%\SmartThings PC Control\gui.log`. `service.log` is still next to the exe |
| A login window appears once right after the update | That is the old tray, still running. Exit that tray and start the app again |
| Some settings are missing from the browser WebUI | The WebUI was trimmed for remote use (status · power · schedule · port · secret · remote access · grace period). Everything else is in the app on the PC |
| Some SmartThings device rows show `-` | Driver 1.1.0 has just moved the device to the new layout. They fill in by themselves within about 10 minutes |
| `Update app` in the SmartThings status row | The driver is ahead of the PC app. Upgrade the PC app to v1.2.0 — [[Auto-Update and Signing|Auto-Update-and-Signing-EN]] |
| Presets and the watch list cannot be edited (view only) | They can only be edited in the app on an **administrator account** of this PC. The browser WebUI and the app on a non-administrator account (secret login) can only view them, and preset paths and arguments are hidden |

## 2. App shows "Service unreachable (port 5002)"

| Check | Fix |
|---|---|
| Settings tab says "✗ Service not installed" | [Install] ([[Install on Windows|Windows-Install-EN]]) |
| "■ Service stopped" | [Start]. If it keeps stopping, check the last lines of `service.log` |
| You moved or renamed the exe after installing | Move it back, or run [Install] again from the new location |
| Another program is using 5002 | Check with `netstat -ano | findstr :5002` |
| The "Login" dialog keeps coming back | Wrong secret. 5 failures lock you out for 60 seconds. On an administrator account, the login window normally does not appear at all |
| `run` console mode and the service are running at the same time | Port conflict. Run only one |

If you changed the port and restarted the service, the app connects on the new port without being restarted.

## 3. SmartThings

| Symptom | Check |
|---|---|
| Nothing shows up in [Scan nearby] | Whether the PC and PC Control are on, the firewall rule and last search request time under **search status** in the SmartThings tab, Allowed hubs, and whether they are on the same subnet — "When discovery finds nothing" in [[SmartThings Edge Driver|SmartThings-Edge-Driver-EN]] |
| `Secret mismatch` / `No response` / `Version mismatch` | The troubleshooting table in [[SmartThings Edge Driver|SmartThings-Edge-Driver-EN]] |
| `PC app not responding` | The PC is on and only the PC app (service) has stopped. Power stays `On`. If an update or service restart is in progress, it will be back soon. If it persists, open the app on the PC and press [Start] in the Settings tab, or restart the service. If there is still no answer after 10 minutes, it becomes `Off` as usual |
| `No reply · seen Nm ago`, with the notice `The PC is off or offline` | The PC is off or the network is down (no answer twice in a row, about 1 minute by default). The track info, session and running-app rows show `PC off`, while the values routines use (watch slots, volume, playback state) keep their last values |
| `Update app` / `Needs PC app v1.2.0` | The PC app is older than the v1.2.0 the driver uses. App Settings tab → [Check for updates]. Power and schedules keep working. A v1.2.0 pre-release (rc) counts as v1.2.0 |
| Two PCs merged into one device | Same MachineGuid from a cloned image — [[Multiple PCs|Multiple-PCs-EN]] |
| Remote commands run 5 minutes later | That is the default grace period. Settings tab → Remote grace → "Off (run immediately)", or set the driver's `버튼 실행 방식 (Button mode)` to immediate |
| Volume, media, messages or presets show `No user signed in` | No user is signed in to the PC (the lock screen is fine), or that session's audio could not be read (no default playback device, etc.). For sessions without the tray app the service reads it directly, so right after signing in or restarting the service, wait a moment |
| `Media control is off` / `PC notifications are off` | Settings tab → Media & notifications |
| Watch-list routines do not run | Whether Detect running apps is on in the Sharing tab (when off, the running-apps row shows `Detection off`), and whether the app is in **the slot** the routine uses (Watch N). Watching is by executable file name only, so Store apps appear under their host process name, and runs shorter than 10 seconds can be missed |
| A watch slot stays `Running` after the PC is turned off | On sleep, network loss or when only the PC app stops, slots keep their last value (to avoid false "when stopped" routines). They change to `Stopped` only on a real shutdown or restart |
| "Other users can modify this file" warning when saving a preset | Other accounts can modify that file or its folder. Move it somewhere only you use, such as your Documents folder — [[Security|Security-EN]] |

## 4. Wake-on-LAN does not turn the PC on

- If the SmartThings tab says "WoL is off on …", check power management, the BIOS and Fast Startup for **the adapter named there** — "Wake-on-LAN setup" in [[SmartThings Edge Driver|SmartThings-Edge-Driver-EN]].
- If the wrong network card was picked, change it under SmartThings tab → **WoL adapter**.
- If it says "WoL is on" but the PC still does not turn on: check that the adapter LED stays lit after shutdown, that the router does not block `255.255.255.255` (set the device's `WoL 브로드캐스트 (Broadcast)` to the subnet broadcast), and that the hub and PC are on the same subnet. If it works from sleep but not from a full shutdown, turn off "ErP/EuP" in the BIOS.

## 5. Windows notifications do not appear / buttons do nothing

This applies both to grace notifications and to "send a message to the PC".

- **The tray app is not running** (grace notifications): the service tries to wake it, but fails if no user is signed in (`Tray app wake failed …`). Turn on start at login (Settings tab → App).
- **Windows notifications are off**: allow "SmartThings PC Control" in Settings → System → Notifications, and check Focus (Do not disturb). The **SmartThings PC Control** shortcut must exist in the Start menu for banners to appear — running the app once recreates it.
- **Messages do not reach the PC**: first check with Settings tab → Media & notifications → [Test notification]. Above 10 per minute you get `Try again shortly`.
- **Pressing a button does nothing**: the `stpc://` registration may point to an old exe path (right after moving the exe). Running the app once registers it again.
- Alternatives: tray menu → Cancel Schedule, the Telegram [Cancel] button, turning on the SmartThings device switch.

## 6. Telegram messages do not arrive

1. Does **[Send test]** in the Telegram tab show "✓ Sent"? For the cause of each failure message, see section 2 of [[Telegram|Telegram-EN]].
2. Did you turn on **"Enable Telegram notifications"** and save? If the log has `Telegram notifications are off or incomplete …`, one of enabled, token or Chat ID is missing.
3. Is the **checkbox** for that event on? Schedule created and cancelled are off by default. Volume, media, keep-awake and commands from the app's Commands tab never send notifications.
4. Are you in **quiet hours / `/quiet`**? Messages are bundled into a digest and arrive later. `/status` shows when it ends.
5. Security alerts may be in their **5-minute aggregation** window.
6. `Telegram API error 401` → the token was reissued. `chat not found` → you must first send the bot a message from that chat.

## 7. No response to Telegram commands

| Log | Cause / fix |
|---|---|
| No `Telegram control: polling started` | The control toggle is off, or one of notifications enabled, token or Chat ID is empty |
| `Telegram: ignored message from unknown chat …` | The sending chat is not on the allow list. Add it to **Allowed Chat IDs** |
| `… getUpdates failed: Telegram API error 409: Conflict` | Something else is polling with the same token (another PC, or `run` and the service at the same time). **One bot = one PC** |
| `… getUpdates failed: … (retry in 4s)` repeating | Outbound 443 to `api.telegram.org` is blocked |
| `Telegram control: cannot read bot token …` | `config.json` from another PC → enter the token again |
| `… ignoring /shutdown … (older than 10m0s)` | The command was sent more than 10 minutes ago. This stops commands sent while the PC was asleep or offline from running late. Send it again |

If `/vol`, `/play`, `/say` or `/run` replies "Nobody is logged in to this PC", no user is signed in to the PC.

## 8. Update only opens the release page

The dialog text tells you why — section 3 of [[Auto-Update and Signing|Auto-Update-and-Signing-EN]]. If the version is `dev`, it is a development build and there is no automatic replacement. If it failed during the replacement step, check `%LOCALAPPDATA%\SmartThings PC Control\gui.log`.

## 9. Other symptoms

| Symptom | Cause / fix |
|---|---|
| Screen off/on does not work | It needs a user session signed in on the console with a physical monitor attached (the lock screen works; a Remote Desktop session alone does not) |
| Hibernate does not work | Hibernation is disabled in Windows → administrator terminal: `powercfg /h on` |
| Keep-awake is on but the PC turned off | Keep-awake only blocks automatic (idle) sleep. Manual, remote and scheduled shutdown and sleep still run. Restarting the service also turns it off |
| Shutdown from the app's Commands tab turns the PC off right away | Intended — commands from the app, WebUI and Telegram [Confirm] run immediately |
| The WebUI address gives 403 "WebUI is disabled" | Settings tab → "Allow browser WebUI access" + a secret + service restart |
| "Restart service to apply port/remote-access changes." on save | Port and WebUI access changes need a restart |
| The bot token disappeared after copying `config.json` to another PC | Expected (DPAPI is tied to the PC). Enter the token again |
| Changed the app language, but Telegram still uses the old one | The message language is recorded **when the Telegram tab is saved**. Save once in the Telegram tab |

## 10. Reading the logs

- **App Logs tab**: last 100 lines; type a keyword in **Filter…** (case-insensitive). [Open log file] for the whole file.
- **Files**: `service.log` next to the exe (rotates to `.1`–`.3` every 512 KB); tray and updates in `%LOCALAPPDATA%\SmartThings PC Control\gui.log`.

| Filter | What you see |
|---|---|
| `Request:` | Incoming HTTP requests (including `UNAUTHORIZED`) |
| `Command:` / `Schedule` | Command runs; grace/schedule created, cancelled, replaced |
| `ST API` | Driver requests (including volume, media, presets, keep-awake) |
| `SSDP` | Discovery responder, firewall rule |
| `Telegram` | Sending, polling, commands, chats not allowed |
| `WARNING` | Settings parsing, port, token, firewall and install folder permission problems |
| `exec` | Command run results |
| `Power:` | Entering and leaving sleep |

Secrets are masked as `***`, but **Chat IDs and IPs are left as is**, so be careful when sharing logs. For SmartThings driver logs, see the troubleshooting section of [[SmartThings Edge Driver|SmartThings-Edge-Driver-EN]].

## 11. Filing an issue

Include the following in [GitHub Issues](https://github.com/Protomothis/smartthings-pc-control/issues).

1. App version (`smartthings-pc-control.exe version`), driver version (the device's version row), Windows version
2. What you did, what you expected, and what actually happened
3. The relevant part of `service.log` (with secrets, Chat IDs and IPs masked), and `gui.log` for update problems
4. Steps to reproduce and how often it happens
