> [한국어](아키텍처) · **English**

This page is for developers. The repository consists of one Go module (`github.com/Protomothis/smartthings-pc-control`) and a Lua Edge driver (`edge/`), and the same exe acts as the Windows service / Fyne desktop app / user-session helper / elevation helper depending on how it is started. The detailed contracts are defined by the design documents in `docs/design/` and the golden files in `testdata/st-v1/`; build, test and commit rules are in [`CONTRIBUTING.md`](https://github.com/Protomothis/smartthings-pc-control/blob/main/CONTRIBUTING.md).

## 1. Package layout

```
main.go                     CLI dispatch: (none)=service or GUI, install/uninstall/status/version/run/gui/toast/user-action/update-apply
service/                    Windows service core and wiring (*_wiring.go)
  windows.go                SCM (start/stop/power events), Install/Uninstall/Status
  server.go commands.go     5001 server and compatibility path /{secret}/{command}, command registry
  dispatch.go schedule.go   Wiring of grace, immediate run and the schedule slot
  install_acl.go            Install folder lock (on every start), .old and update\ cleanup
  media.go nowplaying.go pc_notify.go presets.go activity.go awake.go battery.go   v1.2.0 features
  useraction.go usersession.go   Running user-action in the user session
  system_events.go          state.json, power.*/system.updated, service-side release check
  action/                   Shared rules for user-session actions (arguments, error codes, notification text checks)
  activity/                 Running-app detection scanner (opt-in)
  devstate/                 Last samples of playback device, media session, etc.
  power/                    Single schedule slot, keep-awake (SetThreadExecutionState)
  session/                  Finding the interactive user session (WTS) and running in it
  status/                   Wire format of the status block
  stapi/                    /st/v1 (auth, allow list, rate limit), push subscriptions, SSDP responder
  webui/ web/               5002 WebUI and /api: sessions, local login, CSRF, Host check
  tgcontrol/                Telegram commands and buttons, poller lifecycle
  telegram/                 Bot API client, template renderer (ko/en), sink, long poller
  notify/                   Event bus: queue, filter, security aggregation, quiet hours, digest, throttle, retry
  secret/                   DPAPI Protect/Unprotect (machine scope), masking, constant-time comparison
  wolscan/                  Adapters and WoL state, external IP
useraction/                 user-action subcommand: Core Audio, WinRT media session, toasts, preset runs, screen off/on
gui/                        Fyne desktop app (talks to the service only through the HTTP API)
  gui.go                    Assembles the window, top bar and 8 tabs; connection loop
  commands_tab.go schedule_tab.go presets_tab.go share_tab.go smartthings_tab.go notify_tab.go settings_tab.go logs_tab.go
  media_card.go awake.go activity_section.go notify_section.go st_section.go battery.go
  forms.go savebar.go async.go   Per-tab save bar, unsaved-changes prompt, async calls
  tray.go toast.go idle.go locallogin.go   Tray, stpc:// handling, heartbeat (idle, volume, playback), local login
  update.go selfupdate.go relaunch.go      Manifest fetch and verification, update-apply (re-verify, replace, rollback, gui.log)
  locales/{ko,en}.json      UI translations
internal/
  config/                   config.json types, defaults, validation, migration; tray.json; file permissions
  release/                  Release lookup, version comparison, signed manifest verification (built-in public key)
  secureacl/                DACLs for the install folder and private files
  appid/                    Notification AppUserModelID and Start menu shortcut
  httpx/ logx/ ratelimit/ systool/   HTTP helpers, service.log, rate limiting, running system tools
  tools/signmanifest/       genkey / sign / verify
testdata/st-v1/             Contract golden files for /st/v1, push and /api (shared by Go and Lua tests)
edge/                       SmartThings Edge driver (Lua 5.3, versioned and deployed separately)
  src/                      init, client(/st/v1), poll, push, discovery, wol, features, profiles, caps, i18n, state
  src/handlers/ device/ model/   Command handling, row emission and fields, pure mappings
  profiles/                 Profiles generated from templates by tools/gen-profiles.js (pc*.v10)
  capabilities/             Custom capability definitions, presentations, translations
  tests/ tools/             Lua tests; build, profile generation and capability deployment scripts
docs/design/                Design documents (section 10)
.github/workflows/          ci.yml, release.yml (v* tags), edge.yml (edge-v* tags), race.yml (weekly)
```

Dependency direction: `service` → its subpackages and `internal/*`. `notify` and `telegram` do not know about `service`. `gui` does not import the `service` core; it uses only `internal/*`, `useraction` and `service/notify` (event catalog).

## 2. Processes and ports

| Role | Entry | Account | Ports |
|---|---|---|---|
| Service | SCM → `service.RunService` | LocalSystem | TCP 5001, UDP 1900, TCP 5002 |
| App · tray | Double-click / `gui [--minimized]` | User | 5002 client |
| User-session helper | Service launches `user-action …` in the user session | Signed-in user | – (one line of JSON on stdout) |
| Elevation helper | `install --gui`, `uninstall`, `update-apply` | Administrator | – |
| Notification button handler | `toast stpc://…` | User | 5002 client |

Service start order: logger → check permissions on the install folder, `config.json` and `state.json` → load settings → write `tray.json` → notification bus and Telegram sink → Telegram control → 5001 and 5002 servers and SSDP → start hooks (system.updated, power.started, release check) → Running. On stop: `power.stopping` (push is synchronous) → shut down servers → stop poller → drain the bus (up to 5 seconds).

## 3. User-session channel

The service lives in session 0, so it cannot handle volume, media keys, toasts or presets itself. Instead it launches the same exe's `user-action` in the signed-in user's session (CreateProcessAsUser) and reads the result as one line of JSON on stdout. The limit is 3 seconds; arguments are pre-checked with the same parser and never go through a shell. The target session is an unlocked interactive session (console first); only screen off/on always uses the console with a physical monitor attached. The tray app reports idle time, volume and playback state with a 30-second heartbeat (3 seconds when something changes). Details in `docs/design/media-notify.md` §2.

## 4. Notification pipeline

```
service.emit(cat, kind, fields, actions...)
   └→ notify.Bus.Emit (non-blocking, queue 256)
        [1] Filter     notify settings (live settings per event)
        [2] Aggregate  security.unauthorized / unknown_chat: first one passes, 5-minute window summary
        [3] Quiet/paused  hold (up to 100) → one system.digest when it ends. grace_scheduled, force and digest always pass
        [4] Throttle   1 per second; above 50 waiting, merge items with the same key
        [5] Send       retry 1s/4s/16s on failure, honor retry_after on 429
              └→ telegram.Sink → renderer (templates) → sendMessage → remember grace message ID
```

The same events are also pushed to `/st/v1` subscribers, without the category filter or quiet hours (they are state, not notifications). When a schedule finishes, the remembered Telegram grace message is edited once into a result line.

## 5. Schedule slot and grace period

A single schedule slot in `service/power` holds `Command, ExecuteAt, Origin(ui|remote|telegram|smartthings), Replaced`. A new schedule stops the existing timer and emits `schedule.replaced`. Only when the origin is `remote` (grace) is the tray app launched in the user session. The schedule limit is 4320 minutes (3 days), the same for the app, WebUI, Telegram and `/st/v1`. Keep-awake is independent of this slot.

## 6. Telegram poller

It starts only when `enabled && control_enabled && token && chat_id`, and restarts after a settings save if the token, chat_id or lang changed. The first call is `getUpdates(offset=-1)` to discard the queued backlog, followed by 30-second long polling. Errors back off exponentially from 1s to 60s. Messages go through allow check → parse → reject if older than 10 minutes → handle → reply. A 409 conflict is reported to the app through `/api/telegram/state`.

## 7. GUI ↔ service

- `gui/client.go` connects to `http://127.0.0.1:5002` with a cookie session. On an administrator account it uses `/api/local-login`, otherwise a secret login. The port is read from `tray.json`.
- Polling: logs 3 s, schedule 2 s, reconnect 5 s, battery 1 min, heartbeat 30 s.
- Each tab registers a `formTab` and POSTs a shared baseline with only its own fields overwritten. Saves and commands are asynchronous, so the window does not freeze.
- Single instance: blocked with a named mutex; a second launch brings the existing window to the front (`gui/singleinstance.go`).
- Notification buttons `stpc://runnow|cancel` → `exe toast …` → local login → API call.

## 8. Build and test

Fyne requires cgo (MinGW-w64 gcc). Build and run on Windows only.

```bash
gofmt -l .
CGO_ENABLED=1 go vet ./... && CGO_ENABLED=1 go test ./...
golangci-lint run ./...
CGO_ENABLED=1 go build -ldflags="-s -w -H=windowsgui -X main.Version=v1.2.0" -o smartthings-pc-control.exe .
```

Without `main.Version` the version is `dev`, and update comparison, self-replacement and `state.json` writes are turned off. Setting `STPC_NOTIFY_DEBUG=1` for the service makes the bus log the events it would deliver even without a sink.

- If you change the `/st/v1` contract, rewrite `testdata/st-v1` with `go test ./service -run TestContract -update` and run the Lua tests too.
- The Telegram Bot API is replaced with an `httptest.Server`. No real bot calls are made.
- The bus, aggregation and quiet hours are tested deterministically with a fake clock.
- Edge driver: `cd edge && npm install && npm test`, `node tools/gen-profiles.js --check`. Testing, packaging and capability deployment are in the "Development" section of [`edge/README.md`](https://github.com/Protomothis/smartthings-pc-control/blob/main/edge/README.md).

## 9. Branches and releases

- `main` is released code, and tags are made only there. Work for a release is collected in `milestone/vX.Y.Z` and merged into `main` after user testing. `-rc` tags are pre-releases.
- **Service and app** (`release.yml`, `v*` tags): build → generate `update.json` and `.sig` with `signmanifest sign` → check against the built-in public key with `signmanifest verify` (fails on mismatch) → the matching section of `CHANGELOG.md` becomes the release notes → GitHub Release with three assets: the exe, `update.json` and `update.json.sig`.
- **Edge driver** (`edge.yml`, `edge-vX.Y.Z` tags): Lua tests → check that `src/driver_version.lua` matches the tag → build a comment-stripped package with `node tools/build.js` → assign to the Protomothis channel → attach as a release asset (does not become Latest). The changelog is `edge/CHANGELOG.md`.
- **The app goes first.** If the driver uses a new service feature, raise `RECOMMENDED_SERVICE_VERSION` in `edge/src/features.lua` to that version, and assign the driver to the public channel only after the app release has become GitHub Latest.

## 10. Design documents

| Document | Contents |
|---|---|
| [`docs/design/v1.0-notifications.md`](https://github.com/Protomothis/smartthings-pc-control/blob/main/docs/design/v1.0-notifications.md) | Notification and Telegram control contract: event catalog, interfaces, message layout, settings schema |
| [`docs/design/update-signing.md`](https://github.com/Protomothis/smartthings-pc-control/blob/main/docs/design/update-signing.md) | Signed manifest format, CI signing, app verification, key management and rotation |
| [`docs/design/edge-driver.md`](https://github.com/Protomothis/smartthings-pc-control/blob/main/docs/design/edge-driver.md) | Edge driver and the `/st/v1` contract, version pairing |
| [`docs/design/media-notify.md`](https://github.com/Protomothis/smartthings-pc-control/blob/main/docs/design/media-notify.md) | v1.2.0 features: user-session channel, media, PC notifications, presets, watch list, keep-awake, battery |
| [`docs/design/edge-platform-notes.md`](https://github.com/Protomothis/smartthings-pc-control/blob/main/docs/design/edge-platform-notes.md) | Measured notes on the SmartThings platform |
| [`docs/design/refactor-plan.md`](https://github.com/Protomothis/smartthings-pc-control/blob/main/docs/design/refactor-plan.md) | Plan for cleaning up code, tests, docs and CI after v1.2.0 development |
| [`docs/design/hub-agent.md`](https://github.com/Protomothis/smartthings-pc-control/blob/main/docs/design/hub-agent.md) | (In design) Hub agent that handles several PCs with one bot |

When contributing: branch off the milestone branch with a short-lived branch, and commit after passing `gofmt`, `go vet`, `go test` and `golangci-lint`. Add new UI strings to both `gui/locales/{ko,en}.json`; add new Telegram events to the `service/notify/config.go` and `gui/notify_tab.go` catalogs and to the `service/telegram/templates/{ko,en}/` templates together. Record user-visible changes under `[Unreleased]` in `CHANGELOG.md` or `edge/CHANGELOG.md`.
