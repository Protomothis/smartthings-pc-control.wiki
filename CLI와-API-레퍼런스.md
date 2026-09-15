exe 하나가 서비스, 데스크톱 앱, 설치 도구 역할을 모두 합니다. 인자 없이 실행하면 서비스 컨텍스트에서는 서비스로, 더블클릭이면 앱으로 동작하고, 하위 명령으로 설치·상태 확인 등을 할 수 있습니다. 네트워크로는 두 개의 HTTP 서버가 열립니다: SmartThings 명령용 **5001**과 앱·WebUI·API용 **5002**(= `port`+1). 이 페이지는 하위 명령 전부와 두 서버의 모든 경로를 정리합니다.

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
| `lock` / `turnscreenoff` | 200 | `Locking...` / `Screen off...` |
| 시크릿 불일치 또는 없음 | 401 | `Unauthorized` (+ 보안 알림 "잘못된 시크릿 요청") |
| 없는 명령 | 400 | `Unknown command: <이름>` (+ 보안 알림 "알 수 없는 명령") |

서비스 로그: `Request: GET /shutdown from 192.168.1.10:51234`, 실패 시 `Request: GET /***/shutdown from … (UNAUTHORIZED)`.

## 3. WebUI / 로컬 API (포트 5002)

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

## 4. 포트 요약

| 포트 | 용도 | 바인드 | 방화벽 규칙 |
|---|---|---|---|
| `port` (5001) | SmartThings 명령 | 모든 인터페이스 | "SmartThings PC Control" (설치 시) |
| `port`+1 (5002) | 앱 · WebUI · API | 127.0.0.1 (기본) / 모든 인터페이스(`webui_remote`) | "SmartThings PC Control WebUI" (`webui_remote` 시 서비스가 관리) |

데스크톱 앱은 서비스와 **127.0.0.1:5002**로 통신합니다. `port`를 5001 이외로 바꾸면 API 포트도 함께 바뀌므로, 앱이 서비스를 찾지 못할 수 있습니다 — [[문제 해결과 FAQ]] 참고.
