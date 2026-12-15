> [한국어](보안) · **English**

This service is a tool that can shut down or restart a PC through HTTP requests on the LAN. So the defaults lean toward less exposure: WebUI off, Telegram control off, the local API on localhost only, all PC information sharing off, and the install folder and settings file restricted to administrators.

## 1. Secret

| Item | Details |
|---|---|
| Role | Shared secret for SmartThings driver authentication (`X-PC-Secret` header) and for WebUI and app login |
| If empty | **Anyone on the same network** can send commands, and the local API is open without authentication. The service log and the driver show a warning |
| Recommended | A random string of 20 characters or more. Avoid `/`, `?`, `#` and spaces |
| Storage | **Plaintext** in `config.json`. Only SYSTEM and Administrators can read that file (section 3). The `status` command in an administrator terminal prints it in plaintext |
| Comparison | Constant-time comparison |
| Transport | Hub ↔ PC is **plain HTTP**. The LAN must be trusted; do not port-forward 5001 to the internet |
| When wrong | 401 + log (secret masked as `***`) + "Bad secret request" security alert (aggregated per source over 5 minutes). The old `/{secret}/{command}` path blocks an address for 1 minute after 5 wrong attempts |

## 2. SmartThings `/st/v1`

- If you fill in **Allowed hubs** (`smartthings.allowed_hubs`), sources not on the list get `403` even with the right secret. The app's SmartThings tab has [Add current hub] to allow only the hub connected right now.
- There is a rate limit of 10 per second per source IP.
- Push callbacks are only registered to the private address of the hub that sent the request.
- The only things open without authentication are the SSDP response and `/st/v1/description`, and they reveal only the `machine_id`, host name, version, port and whether a secret is set.
- **Presets** accept only a slot number. There is no way to send a path or arguments remotely. Failure messages use the file name instead of the path (`File not found: run.ps1`). The full error goes only to `service.log`.
- **PC notifications** (`/st/v1/notify`) are text only (200 characters, control characters removed), 10 per minute per source. Notifications carry no links or action buttons.
- Volume/media and PC notifications can each be turned off in Settings tab → Media & notifications.

## 3. Install folder and file permissions

| Target | Permissions |
|---|---|
| Install folder | Full control for SYSTEM and Administrators; regular users get read and execute only. Applied by `install` and **every time the service starts**, so older installs get fixed too |
| `config.json` · `state.json` | Read/write for SYSTEM and Administrators only (re-applied on every save) |
| `tray.json` | Non-secret values only (port, session exposure and media switches). Readable by regular users |
| `gui.log`, update downloads | The user's own `%LOCALAPPDATA%\SmartThings PC Control\` |

The service runs the exe in the install folder as SYSTEM. If a regular user could replace that exe, they would gain full control of the PC, so the folder is locked. Folders shared with other files, such as a drive root, are not locked automatically; if [Install] warns you, move to a dedicated folder ([[Install on Windows|Windows-Install-EN]]).

## 4. App and tray login

- **The app and tray** do not read the secret from the file. They use a **local login** that only works inside this PC (`/api/local-login`, loopback only). The service looks up the connecting process in the TCP table and lets it through only if it is the **same exe** as the service, belongs to **that very user** in an interactive session other than session 0, and is an **administrator account**. Browsers and other programs do not pass, even under the same user. The app uses this login even on PCs without a secret.
- The administrator requirement matches who can read `config.json` — this login grants nothing beyond what file permissions already allow. The app on a non-administrator account logs in with the secret as before.
- **Local only**: editing presets and [Test], editing the watch list, and the list of running programs (`/api/processes`) are open only to this local login. A secret login (browser WebUI, the app on a non-administrator account) gets `403 local_only`, and preset paths and arguments are stripped when it reads settings. This is so that someone who knows the secret cannot remotely change or peek at "what will run".

## 5. WebUI and local API (5002)

- **Disabled by default**: HTML pages return only a 403 notice, and the JSON API binds **to 127.0.0.1 only**.
- Turning on **"Allow browser WebUI access (local+LAN)"** binds to all interfaces and opens a firewall rule. **It cannot be turned on without a secret.**
- The browser WebUI remains **small, for remote access** — status, power commands, schedules and core settings (port, secret, remote access, grace period) only. Everything else (Telegram, sharing, presets, watch list …) is changed in the app on the PC.
- Login is a single secret and there is no TLS. If the network segment is shared with guest Wi-Fi or IoT devices, turn it off and use only the desktop app.
- Session cookies are HttpOnly and SameSite=Strict; a new login ends the previous session, and all sessions become invalid when the service restarts.
- **CSRF**: every `POST` without the `X-Requested-With: XMLHttpRequest` header gets 403. Commands run only through `POST /api/command`; the old `GET /api/test/{command}` has been removed.
- **DNS rebinding protection**: with remote access off, only requests whose `Host` is `127.0.0.1`, `localhost` or `[::1]` are answered.
- **Login limit**: 5 failures per IP → 60-second lockout (429) + "Login rate-limited" alert. The desktop app's login is subject to the same limit.

## 6. Telegram

| Safeguard | Details |
|---|---|
| Off by default | Unless control is turned on, the bot accepts no commands (it does not poll at all) |
| Allow list | Only chats in Allowed Chat IDs (or the Chat ID, if that is empty) are processed. Others are ignored + security alert |
| Confirmation | Power commands need the [Confirm] button or a number of minutes |
| Time limit | Messages queued before the service started are discarded; messages older than 10 minutes are not executed |
| Token | Stored encrypted with DPAPI **machine scope**; the app and API only show `****1234`; never written to logs |

A Chat ID cannot be spoofed, but anyone with the **bot token** can intercept commands or send fake notifications. If you suspect a leak, run `/revoke` in BotFather and enter the new token. If you allow a group chat, every member of the group can issue commands, so a private chat is recommended.

DPAPI encryption keeps the plaintext token out of backups and copies of `config.json`. It does not stop an administrator process on this PC that can read the file from decrypting it.

## 7. Information that leaves the PC

Every item in the Sharing tab is **off by default**; only what you turn on goes to SmartThings and Telegram.

| Item | What is sent when on |
|---|---|
| Expose session info | Lock state, idle time (+ the Windows account name if Include user name is on) |
| Share what is playing | Title, artist, album and app name of what is playing. For browsers, the tab title. File paths, URLs and thumbnails are not sent |
| Detect running apps | Only the file name, label and running state **of programs on the watch list**. Names of programs not on the list are not stored, logged or sent |

Even when these are off, playing/paused state, volume/mute and battery level (laptops) go to SmartThings because the features need them. Volume and media can be turned off in the Settings tab.

`service.log` is readable by every user on the PC, so app detection log lines record only how many watched programs are running, not their names.

## 8. What runs in the user session

Volume, media, PC notifications and presets run **in the session of the user currently using the PC, with that user's permissions**, not in the service (SYSTEM). An unlocked session is preferred; if all are locked, the console session is used. So **a preset runs with the permissions of whoever is using the PC at that moment, not the person who registered it**. The service launches an internal subcommand of the same exe (`user-action`) with fixed arguments and does not pass arguments to a shell. Preset scripts run with a fixed interpreter (PowerShell, cmd), and `"` and `%`, which a shell could interpret, are rejected in paths and arguments.

**Keep preset files in a folder only you can modify** (for example, your Documents folder). Anyone who can modify the file can decide what the remote button runs. If the program or script file, or its folder, can be modified by anyone other than SYSTEM, Administrators, TrustedInstaller, the file owner or the running user, saving and [Test] still work but the app shows a warning (`writable_by_others` in the API). The install folder is administrator-only, so it is not a good place for scripts you edit yourself.

## 9. Signed updates

Auto-update proceeds only after verifying an ed25519-signed manifest with the built-in public key, and checks the downloaded exe's SHA-256 and size before running it. Just before installing, it **re-verifies a copy placed in an administrator-only folder**, so if the file in the user folder changes in between, it is not installed. Even if the GitHub account or release assets are compromised, the app cannot be made to update without the signing key. For the full flow, see [[Auto-Update and Signing|Auto-Update-and-Signing-EN]].

## 10. Execution rights

| Process | Account | What it does |
|---|---|---|
| Service | LocalSystem | Receives and runs commands, API, Telegram, firewall rules, install folder permissions |
| Desktop app · tray | Signed-in user | Edits settings (through the API), notifications, reports idle/volume/playback state. Writes only to HKCU and `%LOCALAPPDATA%` |
| `user-action` | Signed-in user (launched by the service) | Volume · media · PC notifications · presets · screen off/on |
| Elevation helper | Administrator (UAC) | `install`, `uninstall`, starting the service, update replacement — only when needed |

The service can launch the tray app in the signed-in user's session for grace notifications, and the only thing it launches then is its own exe.

## 11. Checklist

- [ ] Secret set (long and random), with the same value in the SmartThings device settings
- [ ] 5001 not port-forwarded to the internet
- [ ] If needed, only the hub you use registered in Allowed hubs
- [ ] Browser WebUI access only when needed, and only on a trusted LAN
- [ ] Telegram control allowed only for a private chat's Chat ID
- [ ] All 5 security alerts on + "Security alerts bypass" on for quiet hours
- [ ] exe installed in a **dedicated folder** under `Program Files`, with no other files in that folder
- [ ] Only the needed items turned on in the Sharing tab
- [ ] Preset scripts in a folder only you can modify; move them if the app warns
- [ ] Updates only through the app's [Update now] or the official Releases
