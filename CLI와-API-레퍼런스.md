exe 하나가 서비스, 데스크톱 앱, 설치 도구를 모두 맡습니다. 네트워크로는 TCP **5001**(`port`, SmartThings용 `/st/v1` API), TCP **5002**(`port`+1, 앱·WebUI용 로컬 API), UDP **1900**(자동 검색)을 씁니다.

## 1. 하위 명령

```
smartthings-pc-control.exe <command>
```

| 명령 | 권한 | 동작 |
|---|---|---|
| (없음) | – | 서비스로 실행 중이면 서비스, 아니면 데스크톱 앱 |
| `install` | 관리자 | 기본 `config.json` 생성(없을 때) → 서비스 `RemoteShutdownService` 등록 → 방화벽 규칙 → 서비스 시작. 이미 있으면 지우고 다시 등록 |
| `uninstall` | 관리자 | 서비스와 방화벽 규칙 제거. 설정·로그 파일은 남김 |
| `status` | – | 서비스 상태, 포트, 시크릿(**평문**) 또는 `Status: Not installed` |
| `version` | – | `SmartThings PC Control v1.1.1` |
| `run` | 관리자 권장 | 콘솔 모드(디버그). **설치된 서비스와 동시에 실행하지 마세요**(포트·텔레그램 폴링 충돌) |
| `gui [--minimized]` | – | 데스크톱 앱. `--minimized`는 창 없이 트레이만 |

내부용(직접 실행하지 않음): `install --gui`(앱의 [설치] 버튼), `toast stpc://runnow|cancel`(토스트 버튼), `update-apply "<새exe>" <앱PID>`(자동 업데이트 교체 단계).

## 2. `/st/v1` API (포트 5001)

[[SmartThings Edge 드라이버]]가 쓰는 JSON API입니다.

| 항목 | 값 |
|---|---|
| 인증 | 시크릿이 있으면 헤더 **`X-PC-Secret: <시크릿>`**. 불일치·누락은 `401` |
| 허용 목록 | `smartthings.allowed_hubs`가 비어 있지 않으면 목록 밖 출처는 `403` |
| 레이트 리밋 | 출처 IP별 초당 10회. 초과 시 `429` + `Retry-After: 1` |
| 본문 크기 | 8 KiB |

| 메서드 | 경로 | 요청 | 응답 |
|---|---|---|---|
| GET | `/st/v1/status` | | 전체 상태 — `protocol`, `service_version`, `machine_id`, `hostname`, `power`, `uptime_seconds`, `secret_set`, `grace{enabled,seconds}`, `schedule{active,command,origin,remaining_seconds,execute_at}`, `last_command`, `update{available,latest}`, `wol{ready,selected{…},adapters[…]}`, `display`, `session{exposed,locked,idle_seconds,user}` |
| POST | `/st/v1/command` | `{"command":"shutdown","mode":"default","minutes":0}` | `{"accepted":true,"executed":false,"schedule":{…}}`. `mode`는 `default`/`immediate`/`grace`, `minutes`는 0~4320(0보다 크면 예약, 출처 `smartthings`) |
| DELETE | `/st/v1/schedule` | | `{"cancelled":true|false}` |
| POST | `/st/v1/subscribe` | `{"callback":"http://<허브IP>:<포트>/pc/evt","ttl_seconds":600,"driver_version":"1.0.0"}` | `{"id":"sub-1","expires_at":…}`. 콜백 호스트는 요청 출처 IP와 같은 사설 주소여야 함. TTL 60~3600초 |
| DELETE | `/st/v1/subscribe/{id}` | | `{"removed":true|false}` |
| GET | `/st/v1/description` | | **인증 없음.** 검색 응답의 `LOCATION` 대상. `protocol`·`machine_id`·`hostname`·`service_version`·`port`·`secret_set`만 반환 |

명령은 `shutdown` `forceshutdown` `restart` `hibernate` `suspend` `lock` `turnscreenoff` `turnscreenon` `ping`입니다.

**푸시** — 구독이 있으면 서비스가 콜백으로 `{"protocol":1,"machine_id":…,"type":…,"at":…,"data":{…},"status":{…}}`를 `POST`합니다. `type`은 `power.stopping`·`power.started`·`power.resumed`·`schedule.*`·`remote.*`·`system.updated`·`system.update_available`·`display.changed`·`session.locked`/`unlocked`. 매번 전체 `status`를 싣고, 2초 타임아웃·1회 재시도, 연속 3회 실패하면 구독을 지웁니다. `power.stopping`은 종료 직전에 동기로(최대 1.5초) 보냅니다. 구독은 메모리에만 있어 서비스가 재시작하면 드라이버가 다시 구독합니다.

**SSDP** — `239.255.255.250:1900`의 `M-SEARCH` 중 `ST: urn:smartthings-pc-control:device:pc:1`(또는 `ssdp:all`)에 응답합니다. `LOCATION`은 요청을 받은 인터페이스의 주소, `USN`은 `uuid:<machine_id>::urn:smartthings-pc-control:device:pc:1`입니다.

**호환 엔드포인트** — 같은 포트는 `/{secret}/{command}`(시크릿이 비어 있으면 `/{command}`) 형식의 단순 HTTP 명령도 받습니다. 메서드 제한이 없고, 성공하면 200과 `OK`·`Shutting down...` 같은 짧은 본문을, 시크릿이 틀리면 `401`, 없는 명령이면 `400`을 돌려줍니다. 유예가 걸린 명령도 응답은 즉시 옵니다.

## 3. 로컬 API (포트 5002)

| 항목 | 값 |
|---|---|
| 바인드 | 기본 **127.0.0.1**. `webui_remote: true` + 시크릿이면 모든 인터페이스 |
| HTML (`/`, `/login`) | `webui_remote`가 켜져 있을 때만. 아니면 403 "WebUI is disabled" |
| 인증 | 시크릿이 있으면 `POST /api/login`으로 세션 쿠키(`session`, HttpOnly, SameSite=Strict). 새 로그인은 이전 세션을 끊음 |
| CSRF | 모든 `POST`와 `DELETE /api/schedule`에 헤더 **`X-Requested-With: XMLHttpRequest`** 필수. 없으면 403 |
| 로그인 제한 | IP별 5회 실패 → 60초 동안 429 |

| 메서드 | 경로 | 요청 | 응답 |
|---|---|---|---|
| POST | `/api/login` | `{"secret":"…"}` | 200 + 쿠키 / 401 / 429 |
| GET | `/api/config` | | 전체 설정. `bot_token`은 마스킹, `bot_token_set` 추가 |
| POST | `/api/config` | 설정 JSON(부분 가능) | `{"status":"ok",…}`. 규칙은 [[설정 파일 레퍼런스]] §3 |
| any | `/api/test/{command}` | | 명령을 **유예 없이 즉시** 실행 |
| POST | `/api/restart-service` | | 서비스 재시작 |
| GET | `/api/logs` | | `{"lines":[…]}` 마지막 100줄 |
| GET | `/api/wol-status` | | 어댑터 목록(`name`, `mac`, `ips`, `status`, `wolEnabled`, `wolCapable`), `externalIP`, `ready` |
| GET | `/api/schedule` | | `{"active":false}` 또는 `{"active":true,"command","origin","executeAt","remainingSec","replaced"?}` |
| POST | `/api/schedule` | `{"command":"shutdown","minutes":30}` (1~4320) | 예약(출처 `ui`). 기존 예약은 대체 |
| DELETE | `/api/schedule` | 선택 `?by=tray` 등 | 예약 취소 |
| POST | `/api/telegram/test` | 선택 `{"bot_token","chat_id"}` | 테스트 메시지. 알림 사용·조용한 시간대 무시 |
| GET | `/api/telegram/me` | | 봇 사용자 이름과 표시 이름 |
| GET·POST | `/api/telegram/chats` | POST 선택 `{"bot_token"}` | 봇이 최근 받은 채팅 목록 |
| GET | `/api/telegram/state` | | `{"polling","conflict","since"?}` — 다른 PC와의 409 충돌 여부 |
| GET | `/api/st/hub` | | 연결된 허브(`connected`, `ip`, `driver_version`, `last_seen`), `machine_id`, `ssdp{running,firewall_rule,last_search}`, `wol{selected,auto,adapters}` |
| POST | `/api/session/heartbeat` | `{"idle_seconds":120}` | 트레이 앱이 30초마다 유휴 시간을 올림 |

텔레그램 토큰은 항상 요청 **본문**으로만 받고 URL에는 넣지 않습니다.

### 예시 (PowerShell, 시크릿 `mysecret`)

```powershell
$h = @{ 'X-Requested-With' = 'XMLHttpRequest' }
$s = New-Object Microsoft.PowerShell.Commands.WebRequestSession
Invoke-RestMethod http://127.0.0.1:5002/api/login -Method Post -WebSession $s -Headers $h -ContentType 'application/json' -Body '{"secret":"mysecret"}'
Invoke-RestMethod http://127.0.0.1:5002/api/schedule -WebSession $s                                   # 예약 조회
Invoke-RestMethod http://127.0.0.1:5002/api/schedule -Method Post -WebSession $s -Headers $h -ContentType 'application/json' -Body '{"command":"shutdown","minutes":15}'
Invoke-RestMethod http://127.0.0.1:5002/api/schedule -Method Delete -WebSession $s -Headers $h        # 예약 취소
```

`curl.exe`로는 `-c cookies.txt -b cookies.txt -H "X-Requested-With: XMLHttpRequest"`를 붙이면 됩니다.

## 4. 포트 요약

| 포트 | 용도 | 바인드 | 방화벽 규칙 |
|---|---|---|---|
| TCP `port` (5001) | `/st/v1/*` API | 모든 인터페이스 | "SmartThings PC Control" |
| UDP 1900 | SSDP 검색 응답 | 모든 인터페이스 | "SmartThings PC Control SSDP" |
| TCP `port`+1 (5002) | 앱 · WebUI · 로컬 API | 127.0.0.1 (기본) / 모든 인터페이스(`webui_remote`) | "SmartThings PC Control WebUI" (`webui_remote`일 때만) |

`port`를 바꾸면 로컬 API 포트도 함께 바뀝니다. 서비스를 재시작한 뒤 앱도 다시 실행하세요.
