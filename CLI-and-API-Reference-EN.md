> [한국어](CLI와-API-레퍼런스) · **English**

A single exe is the service, the desktop app and the installer. On the network it uses TCP **5001** (`port`, the `/st/v1` API for SmartThings), TCP **5002** (`port`+1, the local API for the app and WebUI) and UDP **1900** (discovery). The authoritative contract is `docs/design/edge-driver.md` · `docs/design/media-notify.md` in the repository and the golden files in `testdata/st-v1/`.

## 1. Subcommands

```
smartthings-pc-control.exe <command>
```

| Command | Rights | What it does |
|---|---|---|
| (none) | – | Runs as the service if started as a service, otherwise the desktop app |
| `install` | Administrator | Creates a default `config.json` (if missing) → registers the service `RemoteShutdownService` → locks the install folder → firewall rules → starts the service. If already installed, removes and re-registers it |
| `uninstall` | Administrator | Removes the service, firewall rules and Start menu shortcut. Settings and log files are kept |
| `status` | Administrator recommended | Service state, port, secret (**plaintext**), or `Status: Not installed`. Only administrators can read `config.json`, so in a regular terminal the port and secret show their defaults |
| `version` | – | `SmartThings PC Control v1.2.0` |
| `run` | Administrator recommended | Console mode (debugging). **Do not run it alongside the installed service** (port and Telegram polling conflicts) |
| `gui [--minimized]` | – | Desktop app. `--minimized` starts in the tray with no window |

Internal (do not run directly): `install --gui` (the app's [Install] button), `toast stpc://runnow|cancel` (notification buttons), `user-action …` (when the service runs volume, media, notification, preset and screen commands in the signed-in user's session), `update-apply "<new exe>" <app PID> "<update.json>" "<update.json.sig>"` (the auto-update replacement step).

## 2. `/st/v1` API (port 5001)

The JSON API used by the [[SmartThings Edge Driver|SmartThings-Edge-Driver-EN]]. The protocol number is still `1`; v1.2.0 features were added through the `features` list and new blocks and commands.

| Item | Value |
|---|---|
| Authentication | If a secret is set, header **`X-PC-Secret: <secret>`** (constant-time comparison). Mismatch or missing → `401` |
| Allow list | If `smartthings.allowed_hubs` is not empty, sources not on the list get `403` |
| Rate limit | 10 per second per source IP. Over the limit → `429` + `Retry-After: 1` |
| Body size | 8 KiB |

| Method | Path | Request | Response |
|---|---|---|---|
| GET | `/st/v1/status` | | Full status (below) |
| POST | `/st/v1/command` | `{"command":"shutdown","mode":"default","minutes":0}` · `{"command":"volume","value":30}` | `{"accepted":true,"executed":false,"schedule":{…}}`, plus an `audio`, `awake` or `preset` block depending on the command |
| DELETE | `/st/v1/schedule` | | `{"cancelled":true|false}` |
| POST | `/st/v1/notify` | `{"text":"The front door opened","title"?:"…"}` | `{"ok":true,"toast":"shown"|"pending"}`. 1–200 characters, title defaults to "SmartThings", 10 per minute per source |
| POST | `/st/v1/subscribe` | `{"callback":"http://<hub IP>:<port>/pc/evt","ttl_seconds":600,"driver_version":"1.1.0"}` | `{"id":"sub-1","expires_at":…}`. The callback host must be a private address equal to the request's source IP. TTL 60–3600 seconds |
| DELETE | `/st/v1/subscribe/{id}` | | `{"removed":true|false}` |
| GET | `/st/v1/description` | | **No authentication.** Target of the discovery response's `LOCATION`. Returns only `protocol`, `machine_id`, `hostname`, `service_version`, `port`, `secret_set` |

**status fields** — `protocol`, `service_version`, `machine_id`, `hostname`, `power`, `uptime_seconds`, `secret_set`, `last_shutdown_clean`, `grace{enabled,seconds}`, `schedule{active,command,origin,remaining_seconds,execute_at}`, `last_command`, `update{available,latest}`, `wol{ready,selected{…},adapters[…]}`, `display`, `session{exposed,locked,idle_seconds,user}`, and from v1.2.0 `features`, `audio{available,volume,muted,device,updated_at}`, `media{status,title,artist,album,app,updated_at}`, `awake{on,until}`, `battery{present,percent,charging,ac}`, `activity{enabled,apps[{slot,id,label,running}],top,scanned}`, `presets[{slot,name}]`.

`activity.scanned` is `true` once the first scan with the current settings (list, slots, labels, enabled) has finished. Right after the settings change or detection is turned on, it is `false` until then and every `running` is `false`, so the driver does not switch slots that were running to stopped in the meantime. When detection is off: `{enabled:false, apps:[], top:"", scanned:false}`.

`features` lists only features available right now: `audio` · `media` (when `media.enabled`), `nowplaying` (when `media.now_playing` is also on), `notify` (always), `presets` (always), `awake` (always), `battery` (when there is a battery), `activity` (when detection is on). If the key is missing, the service predates v1.2.0.

**Commands** — Power: `shutdown` `forceshutdown` `restart` `hibernate` `suspend` `lock` `turnscreenoff` `turnscreenon` `ping` (`mode` is `default`/`immediate`/`grace`; `minutes` is 0–4320 and schedules the command when above 0; origin `smartthings`).

| v1.2.0 command | `value` | Notes |
|---|---|---|
| `volume` | 0–100, required | |
| `volumeup` / `volumedown` | 1–100, default 5 | |
| `mute` / `unmute` | – | |
| `play` `pause` `playpause` `stop` `next` `prev` | – | Media session of the playing app; media keys if there is none |
| `preset` | Slot number, required | A missing slot → `404 no_such_preset` |
| `awake` / `awakeoff` | Minutes 0–1440 (0 = until turned off); if absent, `awake.default_minutes` | |

v1.2.0 commands run immediately regardless of grace and schedules; giving `minutes` returns `400`. Errors: `403 media_disabled` · `403 notify_disabled`, `409 no_user_session`, `429 rate_limited`, `400 bad_text`, `501 unsupported`, `502 failed`, `504 timeout`.

**Push** — When there is a subscription, the service `POST`s `{"protocol":1,"machine_id":…,"type":…,"at":…,"data":{…},"status":{…}}` to the callback. `type` is `power.stopping`, `power.started`, `power.resumed`, `schedule.*`, `remote.*`, `system.updated`, `system.update_available`, `display.changed`, `session.locked`/`unlocked`, and from v1.2.0 `audio.changed`, `media.changed`, `awake.changed`, `battery.changed`, `activity.changed`. Each push carries the full `status`, with a 2-second timeout and one retry; after 3 consecutive failures the subscription is removed. Subscriptions live in memory only, so after a service restart the driver subscribes again.

`power.stopping` is sent synchronously before the service goes down, and `data.reason` says what is stopping.

| `reason` | Meaning | Deadline | Driver |
|---|---|---|---|
| `shutdown` / `restart` | PC shutting down · restarting | 1.5 s | `Shutting down`; watch slots that were running → `Stopped` |
| `suspend` / `hibernate` | Sleep · hibernate | 1.5 s | `Sleeping` / `Hibernated` |
| `app_stop` | **Only the service** stops (update · uninstall · service restart · manual stop). The PC stays on | 4 s | Power stays `On`, `PC app not responding` (held for 10 minutes) |

A stopped service's port stays silent instead of refusing (RST), so this `app_stop` push is the only way the hub can tell that "only the PC app stopped". `unknown` remains in the protocol, but the current service does not send it.

**SSDP** — Answers `M-SEARCH` on `239.255.255.250:1900` with `ST: urn:smartthings-pc-control:device:pc:1` (or `ssdp:all`). `LOCATION` is the address of the interface that received the request; `USN` is `uuid:<machine_id>::urn:smartthings-pc-control:device:pc:1`.

**Compatibility endpoint** — The same port also accepts simple HTTP commands in the form `/{secret}/{command}` (`/{command}` if the secret is empty). On success it returns 200 with a short body such as `OK` or `Shutting down...`; a wrong secret returns `401`, an unknown command `400`. **After 5 wrong secrets, that address gets `429` for 1 minute.** Commands that go through the grace period also respond immediately.

## 3. Local API (port 5002)

| Item | Value |
|---|---|
| Bind | **127.0.0.1** by default. All interfaces with `webui_remote: true` + a secret |
| Host check | With remote access off, it answers only when `Host` is `127.0.0.1`, `localhost` or `[::1]` (blocks DNS rebinding) |
| HTML (`/`, `/login`) | Only when `webui_remote` is on. Otherwise 403 "WebUI is disabled" |
| Authentication | If a secret is set, `POST /api/login` gives a session cookie (`session`, HttpOnly, SameSite=Strict). A new login ends the previous session. The app and tray on this PC use `POST /api/local-login` (loopback only, even without a secret) |
| CSRF | Every `POST` requires the header **`X-Requested-With: XMLHttpRequest`**. Otherwise 403 |
| Login limit | 5 failures per IP → 429 for 60 seconds |

| Method | Path | Request | Response |
|---|---|---|---|
| POST | `/api/login` | `{"secret":"…"}` | 200 + cookie / 401 / 429 |
| POST | `/api/local-login` | | **Local trusted session.** 200 + cookie only when the connecting process is the same exe as the service, belongs to that very user in an interactive session other than session 0, and is an **administrator account**. Otherwise 403 `{"status":"error","code":…}`. Works on PCs without a secret too (it is the key to the local-only APIs, so the app always logs in here). 10 per minute |
| GET | `/api/status` | | Summary for the WebUI status card |
| GET | `/api/config` | | Full settings. `bot_token` masked, `bot_token_set` added. Outside a local trusted session, preset `path` is `""` and `args` is omitted |
| POST | `/api/config` | Settings JSON (partial allowed) | `{"status":"ok","message":…}`. A save that changed presets may include `warnings` (below). A save that changes presets or `activity.watch` is **local only**. Rules: [[Config File Reference|Config-File-Reference-EN]] §3 |
| POST | `/api/command` | `{"command":"lock","by":"app"}` | Runs the command **immediately, with no grace period**. Unknown command → 404 |
| POST | `/api/restart-service` | | Restarts the service |
| GET | `/api/logs` | | `{"lines":[…]}` last 100 lines |
| GET | `/api/wol-status` | | Adapter list (`name`, `mac`, `ips`, `status`, `wolEnabled`, `wolCapable`), `externalIP`, `ready` |
| GET | `/api/schedule` | | `{"active":false}` or `{"active":true,"command","origin","executeAt","remainingSec","replaced"?}` |
| POST | `/api/schedule` | `{"command":"shutdown","minutes":30}` (1–4320) | Schedules (origin `ui`). Replaces any existing schedule |
| DELETE | `/api/schedule` | Optional `?by=app|tray|toast|webui|smartthings` | Cancels the schedule |
| GET·POST·DELETE | `/api/awake` | POST `{"minutes":n}` (0 = until turned off, omitted = default length) | Keep-awake status / on / off |
| GET | `/api/battery` | | Battery status |
| GET·POST | `/api/media` | POST `{"command":"next"}` · `{"command":"volume","value":30}` | Media status / status after one command |
| POST | `/api/notify/test` | | [Test notification]. Ignores the on/off switch; the rate limit still applies |
| POST | `/api/presets/run` | `{"slot":3}` | Runs a saved preset. Failure messages contain only the file name |
| POST | `/api/presets/test` | One preset row `{"slot","name","type","path","args"}` | Test-runs a row before saving. **Local only**. May include `warnings` |
| GET | `/api/processes` | | Names of running programs (for picking the watch list). **Local only** |
| POST | `/api/telegram/test` | Optional `{"bot_token","chat_id"}` | Test message. Ignores the notifications switch and quiet hours |
| GET | `/api/telegram/me` | | Bot user name and display name |
| GET·POST | `/api/telegram/chats` | POST optional `{"bot_token"}` | Chats the bot received messages from recently |
| GET | `/api/telegram/state` | | `{"polling","conflict","since"?}` — whether there is a 409 conflict with another PC |
| GET | `/api/st/hub` | | Connected hub (`connected`, `ip`, `driver_version`, `last_seen`), `machine_id`, `ssdp{running,firewall_rule,last_search}`, `wol{selected,auto,adapters}` |
| POST | `/api/session/heartbeat` | `{"idle_seconds":120,"audio"?:{…},"media"?:{…},"session_id"?:1}` | The tray app reports idle time, volume and playback state |

**Local only** — `POST /api/presets/test`, `GET /api/processes`, and a `POST /api/config` that changes presets or `activity.watch` can only be used by a local trusted session obtained through `/api/local-login`. A secret login (browser WebUI, the app on a non-administrator account) or no session gets `403 {"error":"local_only"}` (if a secret is set and there is no session at all, `401` comes first). If the body has no `presets` or `activity.watch`, or the values are unchanged, it does not count as a change, so other settings can still be saved with a secret login.

**`warnings`** — When a save that changed presets, or [Test], involves a `program` or `script` file, or its folder, that can be modified by anyone other than SYSTEM, Administrators, TrustedInstaller, the file owner or the running user, the save (or run) still happens but returns `"warnings":[{"slot":1,"code":"writable_by_others","path":"…"}]`. UNC paths are not checked.

> v1.1.x's `GET /api/test/{command}` **has been removed** (a single web page could force the PC to shut down). Use `POST /api/command`.

The Telegram token is only ever accepted in the request **body**, never in the URL.

### Example (PowerShell, secret `mysecret`)

```powershell
$h = @{ 'X-Requested-With' = 'XMLHttpRequest' }
$s = New-Object Microsoft.PowerShell.Commands.WebRequestSession
Invoke-RestMethod http://127.0.0.1:5002/api/login -Method Post -WebSession $s -Headers $h -ContentType 'application/json' -Body '{"secret":"mysecret"}'
Invoke-RestMethod http://127.0.0.1:5002/api/schedule -WebSession $s                                   # get schedule
Invoke-RestMethod http://127.0.0.1:5002/api/schedule -Method Post -WebSession $s -Headers $h -ContentType 'application/json' -Body '{"command":"shutdown","minutes":15}'
Invoke-RestMethod http://127.0.0.1:5002/api/schedule -Method Delete -WebSession $s -Headers $h        # cancel schedule
Invoke-RestMethod http://127.0.0.1:5002/api/command -Method Post -WebSession $s -Headers $h -ContentType 'application/json' -Body '{"command":"lock"}'
```

With `curl.exe`, add `-c cookies.txt -b cookies.txt -H "X-Requested-With: XMLHttpRequest"`.

## 4. Port summary

| Port | Purpose | Bind | Firewall rule |
|---|---|---|---|
| TCP `port` (5001) | `/st/v1/*` API, compatibility endpoint | All interfaces | "SmartThings PC Control" |
| UDP 1900 | SSDP discovery responses | All interfaces | "SmartThings PC Control SSDP" |
| TCP `port`+1 (5002) | App · WebUI · local API | 127.0.0.1 (default) / all interfaces (`webui_remote`) | "SmartThings PC Control WebUI" (only with `webui_remote`) |

Changing `port` also changes the local API port. After a service restart, the app reconnects on the new port.

## 5. Linux commands

`smartthings-pc-control` on a Linux server uses the same `/st/v1` API and WebUI (port+1), but its subcommands differ.

| Command | Rights | What it does |
|---|---|---|
| `run` | – | The service itself (started by systemd) |
| `setup [options]` | root | Secret · WebUI remote access · Telegram · usage. Interactive when run without options. `--secret`, `--generate-secret`, `--remote-webui[=false]`, `--telegram-token` (`-` clears it), `--telegram-chat-id`, `--telegram-control[=false]`, `--port`, `--telemetry on\|off` |
| `status` | (root to see all settings) | Service response, settings, Wake-on-LAN status |
| `open` | – | Opens the WebUI in this computer's browser (app menu entry) |
| `update [--check\|--pre\|--version vX.Y.Z\|--force]` | root (except `--check`) | Verifies the signature, installs the new release and restarts. `--check` exits with code 10 if a new version is available |
| `version` | – | Prints the version |

For installation and setup steps, see [[Install on Linux|Linux-Install-EN]].
