> **한국어** · [English](CLI-and-API-Reference-EN)

exe 하나가 서비스, 데스크톱 앱, 설치 도구를 모두 맡습니다. 네트워크로는 TCP **5001**(`port`, SmartThings용 `/st/v1` API), TCP **5002**(`port`+1, 앱·WebUI용 로컬 API), UDP **1900**(자동 검색)을 씁니다. 계약의 정본은 저장소의 `docs/design/edge-driver.md` · `docs/design/media-notify.md`와 golden 파일 `testdata/st-v1/`입니다.

## 1. 하위 명령

```
smartthings-pc-control.exe <command>
```

| 명령 | 권한 | 동작 |
|---|---|---|
| (없음) | – | 서비스로 실행 중이면 서비스, 아니면 데스크톱 앱 |
| `install` | 관리자 | 기본 `config.json` 생성(없을 때) → 서비스 `RemoteShutdownService` 등록 → 설치 폴더 잠금 → 방화벽 규칙 → 서비스 시작. 이미 있으면 지우고 다시 등록 |
| `uninstall` | 관리자 | 서비스, 방화벽 규칙, 시작 메뉴 바로가기 제거. 설정·로그 파일은 남김 |
| `status` | 관리자 권장 | 서비스 상태, 포트, 시크릿(**평문**) 또는 `Status: Not installed`. `config.json`은 관리자만 읽으므로 일반 터미널에서는 포트·시크릿이 기본값으로 보입니다 |
| `version` | – | `SmartThings PC Control v1.2.0` |
| `run` | 관리자 권장 | 콘솔 모드(디버그). **설치된 서비스와 동시에 실행하지 마세요**(포트·텔레그램 폴링 충돌) |
| `gui [--minimized]` | – | 데스크톱 앱. `--minimized`는 창 없이 트레이만 |

내부용(직접 실행하지 않음): `install --gui`(앱의 [설치] 버튼), `toast stpc://runnow|cancel`(알림 버튼), `user-action …`(서비스가 로그인한 사용자 세션에서 볼륨·미디어·알림·프리셋·화면 명령을 실행할 때), `update-apply "<새exe>" <앱PID> "<update.json>" "<update.json.sig>"`(자동 업데이트 교체 단계).

## 2. `/st/v1` API (포트 5001)

[[SmartThings Edge 드라이버]]가 쓰는 JSON API입니다. 프로토콜 번호는 `1` 그대로이고, v1.2.0 기능은 `features` 목록과 새 블록·명령으로 더해졌습니다.

| 항목 | 값 |
|---|---|
| 인증 | 시크릿이 있으면 헤더 **`X-PC-Secret: <시크릿>`**(상수 시간 비교). 불일치·누락은 `401` |
| 허용 목록 | `smartthings.allowed_hubs`가 비어 있지 않으면 목록 밖 출처는 `403` |
| 레이트 리밋 | 출처 IP별 초당 10회. 초과 시 `429` + `Retry-After: 1` |
| 본문 크기 | 8 KiB |

| 메서드 | 경로 | 요청 | 응답 |
|---|---|---|---|
| GET | `/st/v1/status` | | 전체 상태 (아래) |
| POST | `/st/v1/command` | `{"command":"shutdown","mode":"default","minutes":0}` · `{"command":"volume","value":30}` | `{"accepted":true,"executed":false,"schedule":{…}}`, 명령에 따라 `audio` · `awake` · `preset` 블록 |
| DELETE | `/st/v1/schedule` | | `{"cancelled":true|false}` |
| POST | `/st/v1/notify` | `{"text":"현관문이 열렸습니다","title"?:"…"}` | `{"ok":true,"toast":"shown"|"pending"}`. 1–200자, 제목 기본 "SmartThings", 출처별 분당 10회 |
| POST | `/st/v1/subscribe` | `{"callback":"http://<허브IP>:<포트>/pc/evt","ttl_seconds":600,"driver_version":"1.1.0"}` | `{"id":"sub-1","expires_at":…}`. 콜백 호스트는 요청 출처 IP와 같은 사설 주소여야 함. TTL 60~3600초 |
| DELETE | `/st/v1/subscribe/{id}` | | `{"removed":true|false}` |
| GET | `/st/v1/description` | | **인증 없음.** 검색 응답의 `LOCATION` 대상. `protocol`·`machine_id`·`hostname`·`service_version`·`port`·`secret_set`만 반환 |

**status 필드** — `protocol`, `service_version`, `machine_id`, `hostname`, `power`, `uptime_seconds`, `secret_set`, `last_shutdown_clean`, `grace{enabled,seconds}`, `schedule{active,command,origin,remaining_seconds,execute_at}`, `last_command`, `update{available,latest}`, `wol{ready,selected{…},adapters[…]}`, `display`, `session{exposed,locked,idle_seconds,user}`, 그리고 v1.2.0의 `features`, `audio{available,volume,muted,device,updated_at}`, `media{status,title,artist,album,app,updated_at}`, `awake{on,until}`, `battery{present,percent,charging,ac}`, `activity{enabled,apps[{slot,id,label,running}],top,scanned}`, `presets[{slot,name}]`.

`activity.scanned`는 지금 설정(목록 · 칸 · 라벨 · 켜기)으로 첫 스캔이 끝났으면 `true`입니다. 설정을 바꾸거나 켠 직후 그 전까지는 `false`이고 모든 `running`이 `false`라, 드라이버는 그동안 실행 중이던 칸을 꺼짐으로 바꾸지 않습니다. 꺼져 있으면 `{enabled:false, apps:[], top:"", scanned:false}`.

`features`에는 지금 쓸 수 있는 기능만 들어갑니다: `audio` · `media`(`media.enabled`일 때), `nowplaying`(거기에 `media.now_playing`도 켰을 때), `notify`(늘), `presets`(늘), `awake`(늘), `battery`(배터리가 있을 때), `activity`(감지를 켰을 때). 키가 없으면 v1.2.0 전 서비스입니다.

**명령** — 전원: `shutdown` `forceshutdown` `restart` `hibernate` `suspend` `lock` `turnscreenoff` `turnscreenon` `ping`(`mode`는 `default`/`immediate`/`grace`, `minutes`는 0~4320이고 0보다 크면 예약, 출처 `smartthings`).

| v1.2.0 명령 | `value` | 비고 |
|---|---|---|
| `volume` | 0–100, 필수 | |
| `volumeup` / `volumedown` | 1–100, 기본 5 | |
| `mute` / `unmute` | – | |
| `play` `pause` `playpause` `stop` `next` `prev` | – | 재생 중인 앱의 미디어 세션, 없으면 미디어 키 |
| `preset` | 슬롯 번호, 필수 | 없는 슬롯은 `404 no_such_preset` |
| `awake` / `awakeoff` | 분 0–1440(0 = 끌 때까지), 없으면 `awake.default_minutes` | |

v1.2.0 명령은 유예·예약과 무관하게 즉시 실행되고 `minutes`를 주면 `400`입니다. 오류: `403 media_disabled` · `403 notify_disabled`, `409 no_user_session`, `429 rate_limited`, `400 bad_text`, `501 unsupported`, `502 failed`, `504 timeout`.

**푸시** — 구독이 있으면 서비스가 콜백으로 `{"protocol":1,"machine_id":…,"type":…,"at":…,"data":{…},"status":{…}}`를 `POST`합니다. `type`은 `power.stopping`·`power.started`·`power.resumed`·`schedule.*`·`remote.*`·`system.updated`·`system.update_available`·`display.changed`·`session.locked`/`unlocked`, 그리고 v1.2.0의 `audio.changed`·`media.changed`·`awake.changed`·`battery.changed`·`activity.changed`. 매번 전체 `status`를 싣고, 2초 타임아웃·1회 재시도, 연속 3회 실패하면 구독을 지웁니다. 구독은 메모리에만 있어 서비스가 재시작하면 드라이버가 다시 구독합니다.

`power.stopping`은 서비스가 내려가기 전에 동기로 보내고, `data.reason`이 무엇이 멈추는지 말합니다.

| `reason` | 뜻 | 마감 | 드라이버 |
|---|---|---|---|
| `shutdown` / `restart` | PC 종료 · 재시작 | 1.5초 | `종료 대기`, 실행 중이던 감시 칸 → `꺼짐` |
| `suspend` / `hibernate` | 절전 · 최대 절전 | 1.5초 | `절전` / `최대 절전` |
| `app_stop` | **서비스만** 멈춤(업데이트 · 제거 · 서비스 재시작 · 직접 중지). PC는 켜져 있음 | 4초 | 전원 `켜짐` 그대로, `PC 앱 응답 없음`(10분 동안 유지) |

멈춘 서비스의 포트는 거부(RST) 없이 침묵하므로, 허브가 "PC 앱만 멈춤"을 알 수 있는 것은 이 `app_stop` 푸시뿐입니다. `unknown`은 프로토콜에 남아 있지만 지금 서비스는 보내지 않습니다.

**SSDP** — `239.255.255.250:1900`의 `M-SEARCH` 중 `ST: urn:smartthings-pc-control:device:pc:1`(또는 `ssdp:all`)에 응답합니다. `LOCATION`은 요청을 받은 인터페이스의 주소, `USN`은 `uuid:<machine_id>::urn:smartthings-pc-control:device:pc:1`입니다.

**호환 엔드포인트** — 같은 포트는 `/{secret}/{command}`(시크릿이 비어 있으면 `/{command}`) 형식의 단순 HTTP 명령도 받습니다. 성공하면 200과 `OK`·`Shutting down...` 같은 짧은 본문을, 시크릿이 틀리면 `401`, 없는 명령이면 `400`을 돌려줍니다. 시크릿을 **5번 틀리면 그 주소는 1분 동안 `429`** 입니다. 유예가 걸린 명령도 응답은 즉시 옵니다.

## 3. 로컬 API (포트 5002)

| 항목 | 값 |
|---|---|
| 바인드 | 기본 **127.0.0.1**. `webui_remote: true` + 시크릿이면 모든 인터페이스 |
| Host 검사 | 원격 접속이 꺼져 있으면 `Host`가 `127.0.0.1` · `localhost` · `[::1]`일 때만 답합니다(DNS 리바인딩 차단) |
| HTML (`/`, `/login`) | `webui_remote`가 켜져 있을 때만. 아니면 403 "WebUI is disabled" |
| 인증 | 시크릿이 있으면 `POST /api/login`으로 세션 쿠키(`session`, HttpOnly, SameSite=Strict). 새 로그인은 이전 세션을 끊음. 이 PC의 앱 · 트레이는 `POST /api/local-login`(루프백 전용, 시크릿이 없어도) |
| CSRF | 모든 `POST`에 헤더 **`X-Requested-With: XMLHttpRequest`** 필수. 없으면 403 |
| 로그인 제한 | IP별 5회 실패 → 60초 동안 429 |

| 메서드 | 경로 | 요청 | 응답 |
|---|---|---|---|
| POST | `/api/login` | `{"secret":"…"}` | 200 + 쿠키 / 401 / 429 |
| POST | `/api/local-login` | | **로컬 신뢰 세션.** 연결한 프로세스가 서비스와 같은 exe이고, 세션 0이 아닌 대화형 세션의 그 사용자 본인이며, **관리자 계정**일 때만 200 + 쿠키. 아니면 403 `{"status":"error","code":…}`. 시크릿이 없는 PC에서도 동작(로컬 전용 API의 열쇠이므로 앱은 늘 여기로 로그인). 분당 10회 |
| GET | `/api/status` | | WebUI 상태 카드용 요약 |
| GET | `/api/config` | | 전체 설정. `bot_token`은 마스킹, `bot_token_set` 추가. 로컬 신뢰 세션이 아니면 프리셋의 `path`가 `""`, `args`가 빠짐 |
| POST | `/api/config` | 설정 JSON(부분 가능) | `{"status":"ok","message":…}`. 프리셋을 바꾼 저장이면 `warnings`가 붙을 수 있음(아래). 프리셋이나 `activity.watch`를 바꾸는 저장은 **로컬 전용**. 규칙은 [[설정 파일 레퍼런스]] §3 |
| POST | `/api/command` | `{"command":"lock","by":"app"}` | 명령을 **유예 없이 즉시** 실행. 없는 명령은 404 |
| POST | `/api/restart-service` | | 서비스 재시작 |
| GET | `/api/logs` | | `{"lines":[…]}` 마지막 100줄 |
| GET | `/api/wol-status` | | 어댑터 목록(`name`, `mac`, `ips`, `status`, `wolEnabled`, `wolCapable`), `externalIP`, `ready` |
| GET | `/api/schedule` | | `{"active":false}` 또는 `{"active":true,"command","origin","executeAt","remainingSec","replaced"?}` |
| POST | `/api/schedule` | `{"command":"shutdown","minutes":30}` (1~4320) | 예약(출처 `ui`). 기존 예약은 대체 |
| DELETE | `/api/schedule` | 선택 `?by=app|tray|toast|webui|smartthings` | 예약 취소 |
| GET·POST·DELETE | `/api/awake` | POST `{"minutes":n}`(0 = 끌 때까지, 생략 = 기본 길이) | 잠들지 않기 상태 / 켜기 / 끄기 |
| GET | `/api/battery` | | 배터리 상태 |
| GET·POST | `/api/media` | POST `{"command":"next"}` · `{"command":"volume","value":30}` | 미디어 상태 / 명령 하나 뒤의 상태 |
| POST | `/api/notify/test` | | [테스트 알림]. 켬/끔 스위치는 무시, 속도 제한은 적용 |
| POST | `/api/presets/run` | `{"slot":3}` | 저장된 프리셋 실행. 실패 문구에는 파일 이름만 |
| POST | `/api/presets/test` | 프리셋 한 줄 `{"slot","name","type","path","args"}` | 저장 전 행을 시험 실행. **로컬 전용**. `warnings`가 붙을 수 있음 |
| GET | `/api/processes` | | 실행 중인 프로그램 이름(감시 목록 고르기). **로컬 전용** |
| POST | `/api/telegram/test` | 선택 `{"bot_token","chat_id"}` | 테스트 메시지. 알림 사용·조용한 시간대 무시 |
| GET | `/api/telegram/me` | | 봇 사용자 이름과 표시 이름 |
| GET·POST | `/api/telegram/chats` | POST 선택 `{"bot_token"}` | 봇이 최근 받은 채팅 목록 |
| GET | `/api/telegram/state` | | `{"polling","conflict","since"?}` — 다른 PC와의 409 충돌 여부 |
| GET | `/api/st/hub` | | 연결된 허브(`connected`, `ip`, `driver_version`, `last_seen`), `machine_id`, `ssdp{running,firewall_rule,last_search}`, `wol{selected,auto,adapters}` |
| POST | `/api/session/heartbeat` | `{"idle_seconds":120,"audio"?:{…},"media"?:{…},"session_id"?:1}` | 트레이 앱이 유휴 시간·볼륨·재생 상태를 올림 |

**로컬 전용** — `POST /api/presets/test`, `GET /api/processes`, 프리셋이나 `activity.watch`를 바꾸는 `POST /api/config`는 `/api/local-login`으로 받은 로컬 신뢰 세션만 쓸 수 있습니다. 시크릿 로그인(브라우저 WebUI, 관리자가 아닌 계정의 앱)이나 세션 없음은 `403 {"error":"local_only"}`입니다(시크릿이 있는데 세션이 아예 없으면 먼저 `401`). 본문에 `presets`·`activity.watch`가 없거나 값이 그대로면 바뀐 것으로 보지 않으므로, 다른 설정의 저장은 시크릿 로그인으로도 됩니다.

**`warnings`** — 프리셋을 바꾼 저장과 [테스트]에서 `program`·`script` 파일이나 그 폴더를 SYSTEM · Administrators · TrustedInstaller · 파일 소유자 · 실행 사용자 말고도 고칠 수 있으면, 저장(실행)은 하되 `"warnings":[{"slot":1,"code":"writable_by_others","path":"…"}]`를 돌려줍니다. UNC 경로는 검사하지 않습니다.

> v1.1.x의 `GET /api/test/{command}`는 **없어졌습니다**(웹 페이지 하나가 PC를 강제 종료할 수 있었기 때문). `POST /api/command`를 쓰세요.

텔레그램 토큰은 항상 요청 **본문**으로만 받고 URL에는 넣지 않습니다.

### 예시 (PowerShell, 시크릿 `mysecret`)

```powershell
$h = @{ 'X-Requested-With' = 'XMLHttpRequest' }
$s = New-Object Microsoft.PowerShell.Commands.WebRequestSession
Invoke-RestMethod http://127.0.0.1:5002/api/login -Method Post -WebSession $s -Headers $h -ContentType 'application/json' -Body '{"secret":"mysecret"}'
Invoke-RestMethod http://127.0.0.1:5002/api/schedule -WebSession $s                                   # 예약 조회
Invoke-RestMethod http://127.0.0.1:5002/api/schedule -Method Post -WebSession $s -Headers $h -ContentType 'application/json' -Body '{"command":"shutdown","minutes":15}'
Invoke-RestMethod http://127.0.0.1:5002/api/schedule -Method Delete -WebSession $s -Headers $h        # 예약 취소
Invoke-RestMethod http://127.0.0.1:5002/api/command -Method Post -WebSession $s -Headers $h -ContentType 'application/json' -Body '{"command":"lock"}'
```

`curl.exe`로는 `-c cookies.txt -b cookies.txt -H "X-Requested-With: XMLHttpRequest"`를 붙이면 됩니다.

## 4. 포트 요약

| 포트 | 용도 | 바인드 | 방화벽 규칙 |
|---|---|---|---|
| TCP `port` (5001) | `/st/v1/*` API, 호환 엔드포인트 | 모든 인터페이스 | "SmartThings PC Control" |
| UDP 1900 | SSDP 검색 응답 | 모든 인터페이스 | "SmartThings PC Control SSDP" |
| TCP `port`+1 (5002) | 앱 · WebUI · 로컬 API | 127.0.0.1 (기본) / 모든 인터페이스(`webui_remote`) | "SmartThings PC Control WebUI" (`webui_remote`일 때만) |

`port`를 바꾸면 로컬 API 포트도 함께 바뀝니다. 서비스를 재시작하면 앱은 새 포트로 다시 붙습니다.

## 5. Linux 명령

Linux 서버의 `smartthings-pc-control`은 같은 `/st/v1` API와 WebUI(포트+1)를 쓰고, 하위 명령은 다릅니다.

| 명령 | 권한 | 동작 |
|---|---|---|
| `run` | – | 서비스 본체(systemd가 실행) |
| `setup [옵션]` | root | 시크릿 · WebUI 원격 접속 · 텔레그램 · 사용률. 옵션 없이 실행하면 대화형. `--secret`, `--generate-secret`, `--remote-webui[=false]`, `--telegram-token`(`-`는 지움), `--telegram-chat-id`, `--telegram-control[=false]`, `--port`, `--telemetry on\|off` |
| `status` | (설정을 다 보려면 root) | 서비스 응답, 설정, Wake-on-LAN 상태 |
| `open` | – | 이 컴퓨터의 브라우저로 WebUI 열기(앱 메뉴 항목) |
| `update [--check\|--pre\|--version vX.Y.Z\|--force]` | root(`--check` 제외) | 서명을 확인하고 새 릴리스 설치 · 재시작. `--check`는 새 버전이 있으면 종료 코드 10 |
| `version` | – | 버전 출력 |

설치 · 설정 순서는 [[Linux 설치]].
