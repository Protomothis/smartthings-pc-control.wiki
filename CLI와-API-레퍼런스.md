exe 하나가 서비스, 데스크톱 앱, 설치 도구 역할을 모두 합니다. 인자 없이 실행하면 서비스 컨텍스트에서는 서비스로, 더블클릭이면 앱으로 동작하고, 하위 명령으로 설치·상태 확인 등을 할 수 있습니다. 네트워크로는 두 개의 HTTP 서버가 열립니다: SmartThings 명령용 **5001**(레거시 `/{secret}/{command}` 경로와 v1.1.0에서 추가된 Edge 드라이버용 `/st/v1/*` API가 함께 붙습니다)과 앱·WebUI·API용 **5002**(= `port`+1). 자동 검색을 위해 UDP **1900**도 듣습니다. 이 페이지는 하위 명령 전부와 두 서버의 모든 경로를 정리합니다.

## 1. exe 하위 명령

```
smartthings-pc-control.exe <command>
```

| 명령 | 권한 | 동작 |
|---|---|---|
| (없음) | – | Windows 서비스로 실행 중이면 서비스, 그렇지 않으면 데스크톱 앱(트레이 포함) |
| `install` | 관리자 | 기본 `config.json` 생성(없을 때) → 서비스 `RemoteShutdownService` 등록(자동 시작, 실패 시 5/10/30초 후 재시작) → 방화벽 규칙 "SmartThings PC Control"(TCP `port`) → 서비스 시작. 이미 있으면 중지·삭제 후 재등록. 시크릿이 없으면 경고 출력 |
| `uninstall` | 관리자 | 서비스 중지·삭제, 방화벽 규칙 2개 제거. 설정·로그 파일은 남김 |
| `status` | – | `Service: Remote Shutdown Service` / `State: Running|Stopped|Starting...|Stopping...` / `Port:` / `Secret:`(평문!) 또는 `Status: Not installed` |
| `version` | – | `SmartThings PC Control v1.0.0` |
| `run` | 관리자 권장 | 콘솔 모드로 서비스 로직 실행(디버그). Ctrl+C로 종료. **설치된 서비스와 동시에 실행하지 마세요**(포트 충돌, 텔레그램 폴링 충돌) |
| `gui` | – | 데스크톱 앱 실행(더블클릭과 동일). 이미 실행 중이면 기존 창을 앞으로 |
| `gui --minimized` | – | 창 없이 트레이만. 로그인 자동 시작과 서비스의 트레이 앱 깨우기가 사용 |
| 그 외 | – | 사용법 출력 |

내부용(직접 실행하지 않음):

| 명령 | 누가 |
|---|---|
| `install --gui` | 앱의 [설치] 버튼이 승격 실행. 완료 후 메시지 상자 표시 |
| `toast stpc://runnow` / `toast stpc://cancel` | 토스트 버튼의 `stpc://` 프로토콜 핸들러. 로컬 API로 예약 취소/즉시 실행 후 종료 |
| `update-apply "<새exe>" <앱PID>` | 자동 업데이트의 승격된 교체 단계([[자동 업데이트와 서명]]) |

exe는 `-H=windowsgui`로 빌드되어 콘솔창을 만들지 않지만, 터미널에서 실행하면 출력은 그 터미널에 연결됩니다.

## 2. SmartThings 명령 엔드포인트 (포트 5001)

| 항목 | 값 |
|---|---|
| 바인드 | 모든 인터페이스, `port`(기본 5001) |
| 경로 | `/{secret}/{command}` — `secret`이 비어 있으면 `/{command}` |
| 메서드 | 제한 없음 |
| 인증 | 경로의 시크릿 문자열 비교만. 쿠키·헤더 없음 |

응답:

| 상황 | 상태 | 본문 |
|---|---|---|
| `ping` | 200 | `OK` |
| `shutdown` / `restart` / `hibernate` / `suspend` | 200 | `Shutting down...` / `Restarting...` / `Hibernating...` / `Suspending...` (유예 여부와 무관하게 즉시 응답) |
| `forceshutdown` | 200 | `Force shutting down...` |
| `lock` / `turnscreenoff` / `turnscreenon` | 200 | `Locking...` / `Screen off...` / `Screen on...` |
| 시크릿 불일치 또는 없음 | 401 | `Unauthorized` (+ 보안 알림 "잘못된 시크릿 요청") |
| 없는 명령 | 400 | `Unknown command: <이름>` (+ 보안 알림 "알 수 없는 명령") |

서비스 로그: `Request: GET /shutdown from 192.168.1.10:51234`, 실패 시 `Request: GET /***/shutdown from … (UNAUTHORIZED)`.

## 3. Edge 드라이버 API `/st/v1` (포트 5001)

v1.1.0에서 추가되었습니다. [[SmartThings Edge 드라이버]]가 쓰는 JSON API로, 레거시 명령 경로와 **같은 포트**에 붙어 있습니다.

| 항목 | 값 |
|---|---|
| 인증 | 시크릿이 설정돼 있으면 헤더 **`X-PC-Secret: <시크릿>`**. URL에는 넣지 않습니다. 불일치·누락은 `401` |
| 허용 목록 | `smartthings.allowed_hubs`가 비어 있지 않으면 목록 밖 출처는 `403`. 기본은 비어 있음(모두 허용) |
| 레이트 리밋 | 출처 IP별 초당 10회(버스트 10). 초과 시 `429` + `Retry-After: 1`. `/st/v1/description` 포함 모든 경로에 적용 |
| 본문 크기 | 8 KiB |

| 메서드 | 경로 | 인증 | 요청 | 응답 |
|---|---|:--:|---|---|
| GET | `/st/v1/status` | ✓ | | 전체 상태 한 덩어리 — `protocol`, `service_version`, `machine_id`, `hostname`, `power`, `uptime_seconds`, `last_shutdown_clean`, `secret_set`, `grace{enabled,seconds}`, `schedule{active,command,origin,remaining_seconds,execute_at}`, `last_command`, `update{available,latest}`, `wol{ready,selected{name,mac,ip,wol_enabled,wol_capable,source},adapters[{name,mac,ip,wol_enabled,wol_capable,selected}]}`(v1.1.1: `selected`가 서비스가 고른 WoL 어댑터이고 `ready`도 그 어댑터 기준입니다), `display`, `session{exposed,locked,idle_seconds,user}`. 예약이 없으면 `schedule`은 `{"active":false}`, 실행한 명령이 없으면 `last_command`는 `null`. `session`은 `smartthings.expose_session`을 켠 경우에만 값이 채워집니다 |
| POST | `/st/v1/command` | ✓ | `{"command":"shutdown","mode":"default","minutes":0}` | `{"accepted":true,"executed":false,"schedule":{…}}`. `command`는 레거시 경로와 같은 9종(`shutdown` `forceshutdown` `restart` `hibernate` `suspend` `lock` `turnscreenoff` `turnscreenon` `ping`), `mode`는 `default`/`immediate`/`grace`, `minutes`는 0~1440(0보다 크면 예약, 출처 `smartthings`). 400: `invalid JSON` / `unknown command` / `unknown mode` / `minutes must be between 0 and 1440` |
| DELETE | `/st/v1/schedule` | ✓ | | `{"cancelled":true}` 또는 예약이 없으면 `{"cancelled":false}` |
| POST | `/st/v1/subscribe` | ✓ | `{"callback":"http://192.168.1.20:41234/pc/evt","ttl_seconds":600,"driver_version":"1.0.0"}` | `{"id":"sub-1","expires_at":RFC3339}`. **콜백 호스트는 요청 출처 IP와 같아야** 하고 사설 대역이어야 합니다(아니면 `400`). TTL 60~3600초 |
| DELETE | `/st/v1/subscribe/{id}` | ✓ | | `{"removed":true|false}` |
| GET | `/st/v1/description` | **–** | | 자동 검색(SSDP)의 `LOCATION` 대상. **인증 없이** `{"protocol":1,"machine_id":…,"hostname":…,"service_version":…,"port":5001,"secret_set":true}` 만 반환 |
| — | 그 밖의 `/st/v1/*` | | | `404 {"error":"not found"}`. 메서드가 틀리면 `405` |

**푸시** — 구독이 있으면 서비스가 허브의 콜백 주소로 이벤트를 `POST` 합니다.

```json
{ "protocol": 1, "machine_id": "9f3c…", "type": "schedule.created",
  "at": "2026-09-17T23:05:00+09:00",
  "data": { "command": "shutdown", "origin": "smartthings", "remaining_seconds": 300 },
  "status": { … GET /st/v1/status 와 동일 … } }
```

- `type`: `power.stopping`(`data.reason` = shutdown/restart/suspend/hibernate/unknown) · `power.started` · `power.resumed` · `schedule.*` · `remote.*` · `system.updated` · `system.update_available` · `display.changed` · `session.locked`/`session.unlocked`(세션 노출을 켠 경우만).
- 매 이벤트에 전체 `status`를 실어 드라이버가 차이를 계산하지 않아도 되게 합니다.
- 2초 타임아웃, 실패 시 1회 재시도, 연속 3회 실패하면 구독을 제거합니다. `power.stopping`만 종료 직전에 동기로(최대 1.5초) 보냅니다.
- 구독은 메모리에만 있습니다. 서비스를 재시작하면 드라이버가 폴링 실패를 감지하고 다시 구독합니다.
- 알림 카테고리 필터와 조용한 시간대는 여기에 적용되지 않습니다(장치 상태이지 알림이 아니므로). `display.changed`·`session.*`는 텔레그램에는 가지 않습니다.

**SSDP** — `239.255.255.250:1900`의 `M-SEARCH` 중 `ST: urn:smartthings-pc-control:device:pc:1`(또는 `ssdp:all`)에 응답합니다. `LOCATION`은 요청을 받은 인터페이스의 주소로 만들고, `USN`은 `uuid:<machine_id>::urn:smartthings-pc-control:device:pc:1`입니다. 응답기는 **서비스가 도는 동안 항상 켜져 있습니다**(v1.1.1에서 `smartthings.discovery` 설정이 없어졌습니다). 마지막으로 응답한 M-SEARCH의 출처 IP와 시각은 앱 네트워크 탭의 **검색 상태**에 표시됩니다.

## 4. WebUI / 로컬 API (포트 5002)

| 항목 | 값 |
|---|---|
| 바인드 | 기본 **127.0.0.1**만. `webui_remote: true` + 시크릿이 있으면 모든 인터페이스 + 방화벽 규칙 |
| HTML 페이지 (`/`, `/login`) | `webui_remote`가 켜져 있고 시크릿이 있을 때만 제공. 아니면 403 "WebUI is disabled" 안내 페이지(로컬 브라우저 포함) |
| JSON API (`/api/*`) | 항상 제공(앱이 사용). 바인드 규칙에 따라 로컬 또는 LAN |

### 인증

- 시크릿이 **비어 있으면** 모든 API가 인증 없이 동작합니다.
- 시크릿이 있으면 `POST /api/login`으로 세션 쿠키(`session`, HttpOnly, SameSite=Strict)를 받아야 합니다. 세션 토큰은 서비스 프로세스에 하나만 있어 **새 로그인은 이전 세션을 무효화**하고, 서비스 재시작 시 사라집니다.
- 인증 실패는 `401 Unauthorized`(HTML 페이지는 `/login`으로 리다이렉트).

### CSRF

모든 `POST`(그리고 `/api/schedule`의 `DELETE`)는 헤더 **`X-Requested-With: XMLHttpRequest`** 가 있어야 하며, 없으면 `403 Forbidden`. `GET`은 헤더가 필요 없습니다. `POST /api/login`도 이 헤더를 요구합니다.

### 로그인 rate limit

IP별로 로그인 실패 **5회**가 쌓이면 **60초** 동안 `429 Too Many Requests` `{"status":"error","message":"Too many attempts. Try again later."}`. 잠금이 풀리면 카운터가 초기화되고, 성공하면 즉시 초기화. 발동 시 보안 알림 "로그인 실패 제한".

### 경로 표

| 메서드 | 경로 | 인증 | CSRF | 요청 | 응답 |
|---|---|:--:|:--:|---|---|
| GET | `/` | 세션 | – | | 설정 페이지(HTML). 꺼져 있으면 403 안내 |
| GET | `/login` | – | – | | 로그인 페이지. 시크릿이 없으면 `/`로 리다이렉트 |
| POST | `/api/login` | – | ✓ | `{"secret":"…"}` | 200 `{"status":"ok"}` + 쿠키 / 401 `Invalid secret` / 429 |
| GET | `/api/config` | ✓ | – | | 전체 설정. `telegram.bot_token`은 마스킹(`****1234` 또는 `****`), `telegram.bot_token_set: true|false` 추가 |
| POST | `/api/config` | ✓ | ✓ | 설정 JSON(부분 가능) | `{"status":"ok","message":"Settings saved."}` 또는 `"… Restart service to apply port/remote-access changes."`. 400: 잘못된 포트, 시크릿 없이 `webui_remote`, `grace_seconds` 범위 밖. 규칙은 [[설정 파일 레퍼런스]] §3 |
| any | `/api/test/{command}` | ✓ | – | | `{"status":"ok","command":"lock","message":"Command sent"}` / `{"status":"error",…,"message":"Unknown command"}`. **즉시 실행, 유예 없음** |
| POST | `/api/restart-service` | ✓ | ✓ | | `{"status":"ok","message":"Service restarting..."}` 후 0.5초 뒤 `sc stop/start` |
| GET | `/api/logs` | ✓ | – | | `{"lines":[…]}` 마지막 100줄. 실패 시 `"error"` 필드 |
| GET | `/api/wol-status` | ✓ | – | | `{"adapters":[{"name","mac","ips":[],"status":"Up|Down","wolEnabled","wolCapable"}],"externalIP","ready","warning?","error?"}` |
| GET | `/api/schedule` | ✓ | – | | `{"active":false}` 또는 `{"active":true,"command","origin":"ui|remote|telegram","executeAt":RFC3339,"remainingSec",“replaced”:{"command","origin"}?}` |
| POST | `/api/schedule` | ✓ | ✓ | `{"command":"shutdown","minutes":30}` (1~1440) | `{"status":"ok","message":"shutdown scheduled in 30 minutes"}`(대체 시 ` (replaced ui schedule: restart)` 덧붙음). 출처는 `ui` |
| DELETE | `/api/schedule` | ✓ | ✓ | | `{"status":"ok","message":"Schedule cancelled"}` / `"No active schedule"` |
| POST | `/api/telegram/test` | ✓ | ✓ | 선택 `{"bot_token":"…","chat_id":"…"}` (없으면 저장값, 마스킹 토큰은 저장값 사용) | `{"status":"ok","message":"sent"}` / 400 미설정 / 429 텔레그램 rate limit / 502 API 오류(`Telegram API error 401: Unauthorized` 등). `enabled`·조용한 시간대 무시 |
| GET | `/api/telegram/me` | ✓ | – | | `{"status":"ok","username":"my_bot","name":"집 PC"}` |
| GET / POST | `/api/telegram/chats` | ✓ | POST만 ✓ | POST 선택 `{"bot_token":"…"}` | `{"status":"ok","chats":[{"chat_id","title","username","type"}]}` — 봇이 최근 받은 업데이트의 채팅(중복 제거, 처음 본 순서) |
| GET | `/api/telegram/state` | ✓ | – | | `{"status":"ok","polling":true,"conflict":false}`. 다른 PC가 같은 봇 토큰으로 롱 폴링 중이면 `"conflict":true`와 감지 시각 `"since"`(RFC3339). 알림 탭의 409 경고가 이 값을 씁니다 — [[여러 PC 설정]] |
| GET | `/api/st/hub` | ✓ | – | | `{"connected":true,"ip":"192.168.1.20","driver_version":"1.0.0","last_seen":RFC3339}`. 마지막 연락이 **10분**을 넘으면 `connected:false`. 네트워크 탭의 SmartThings 연결 상태가 이 값을 씁니다 |
| POST | `/api/session/heartbeat` | ✓ | ✓ | `{"idle_seconds":120}` | `{"status":"ok"}`. **트레이 앱이 30초마다** 호출합니다. 서비스는 세션 0에 있어 사용자 유휴 시간을 직접 잴 수 없으므로, 사용자 세션의 앱이 `GetLastInputInfo` 값을 올려 줍니다. 마지막 값이 **90초** 이내일 때만 `/st/v1/status`의 `session.idle_seconds`에 실립니다(아니면 null). 400: `invalid JSON` / `idle_seconds out of range`(0 ~ 1년) |

`/api/telegram/*`의 토큰은 항상 요청 **본문**으로만 받고 URL에는 넣지 않습니다.

### 예시 (PowerShell, 시크릿 `mysecret`)

```powershell
$s = New-Object Microsoft.PowerShell.Commands.WebRequestSession
Invoke-RestMethod -Uri http://127.0.0.1:5002/api/login -Method Post -WebSession $s `
  -Headers @{ 'X-Requested-With' = 'XMLHttpRequest' } -ContentType 'application/json' -Body '{"secret":"mysecret"}'

Invoke-RestMethod -Uri http://127.0.0.1:5002/api/schedule -WebSession $s                      # 예약 조회
Invoke-RestMethod -Uri http://127.0.0.1:5002/api/schedule -Method Post -WebSession $s `
  -Headers @{ 'X-Requested-With' = 'XMLHttpRequest' } -ContentType 'application/json' -Body '{"command":"shutdown","minutes":15}'
Invoke-RestMethod -Uri http://127.0.0.1:5002/api/schedule -Method Delete -WebSession $s `
  -Headers @{ 'X-Requested-With' = 'XMLHttpRequest' }                                          # 예약 취소
Invoke-RestMethod -Uri http://127.0.0.1:5002/api/config -Method Post -WebSession $s `
  -Headers @{ 'X-Requested-With' = 'XMLHttpRequest' } -ContentType 'application/json' -Body '{"grace_seconds":600}'
```

`curl.exe`로는 `-c cookies.txt -b cookies.txt`와 `-H "X-Requested-With: XMLHttpRequest"`를 붙이면 됩니다. 시크릿이 없으면 로그인 단계와 쿠키를 생략할 수 있습니다.

## 5. 포트 요약

| 포트 | 용도 | 바인드 | 방화벽 규칙 |
|---|---|---|---|
| `port` (5001) | SmartThings 명령 (`/{secret}/{command}`) + Edge 드라이버 API (`/st/v1/*`) | 모든 인터페이스 | "SmartThings PC Control" (설치 시) |
| UDP 1900 | SSDP 자동 검색 응답 | 모든 인터페이스 | "SmartThings PC Control SSDP" (설치 시, 그리고 서비스가 시작할 때마다 조건 없이 확인·복구) |
| `port`+1 (5002) | 앱 · WebUI · API | 127.0.0.1 (기본) / 모든 인터페이스(`webui_remote`) | "SmartThings PC Control WebUI" (`webui_remote` 시 서비스가 관리) |

데스크톱 앱은 서비스와 **127.0.0.1:5002**로 통신합니다. `port`를 5001 이외로 바꾸면 API 포트도 함께 바뀌므로, 앱이 서비스를 찾지 못할 수 있습니다 — [[문제 해결과 FAQ]] 참고.
