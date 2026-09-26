자주 만나는 문제를 증상 → 원인 → 확인 방법 → 해결 순으로 정리했습니다. 거의 모든 진단은 앱의 **로그 탭**(또는 exe 옆 `service.log`)에서 시작하니, 먼저 마지막 절 "로그 보는 법"을 훑어 두면 좋습니다.

## 1. 앱이 "서비스 연결 안 됨 (포트 5002)"

| 확인 | 해결 |
|---|---|
| 설정 탭이 "✗ 서비스가 설치되지 않았습니다" | [설치] ([[설치와 첫 설정]]) |
| "■ 서비스 중지됨" | [시작]. 반복해서 멈추면 `service.log` 마지막 줄 확인 |
| 설치 후 exe를 옮겼거나 이름을 바꿈 | 서비스가 옛 경로를 가리킴. 원래 위치로 되돌리거나 새 위치에서 [설치]를 다시 실행 |
| `port`를 바꾼 직후 | API는 `port`+1에서 열립니다. 앱은 시작할 때 exe 옆 `config.json`의 `port`를 읽어 같은 규칙으로 찾으므로, 포트를 바꿨다면 서비스를 재시작한 뒤 앱도 한 번 다시 실행하세요 |
| API 포트(기본 5002)를 다른 프로그램이 사용 | `netstat -ano | findstr :5002`로 확인 후 그 프로그램 종료 |
| "로그인" 대화상자가 반복 | 시크릿이 틀림. 5회 실패 시 60초 잠금(429) |
| `run` 콘솔 모드와 설치된 서비스를 동시에 실행 | 포트 충돌. 하나만 |

## 2. 유예 토스트가 안 뜸 / 버튼이 동작하지 않음

- **트레이 앱이 꺼져 있음**: 토스트는 트레이 앱이 그립니다. 서비스가 깨우기를 시도하지만 로그인된 사용자가 없으면 실패합니다. 로그: `Tray app wake failed for shutdown (grace toast may not appear): no explorer.exe process found (no user logged in?)` → 로그인 자동 시작(설정 탭 → 앱)을 켜 두세요.
- **Windows 알림이 꺼짐**: 설정 → 시스템 → 알림에서 "SmartThings PC Control" 허용, 집중 모드(방해 금지) 확인.
- **버튼을 눌러도 아무 일 없음**: `stpc://` 프로토콜이 exe를 가리켜야 합니다. 앱을 한 번 실행하면 다시 등록됩니다(exe를 옮긴 직후 흔함). 시크릿이 있으면 버튼 핸들러가 `config.json`의 시크릿으로 로그인하므로 exe 옆에 `config.json`이 있어야 합니다.
- **토스트 대신 단순 알림만**: 토스트 API가 실패하면 버튼 없는 알림으로 대체됩니다. 이 경우 트레이 메뉴 → 예약 취소를 쓰세요.
- 텔레그램을 쓰면 토스트와 무관하게 [바로 실행]/[취소] 버튼이 달린 메시지가 오므로 대안이 됩니다.

## 3. WoL로 켜지지 않음

- 네트워크 탭이 "…에서 WoL이 꺼져 있습니다"라고 하면 **거기 적힌 어댑터**의 전원 관리·BIOS·빠른 시작을 확인 — [[SmartThings 연동]] §5.
- 엉뚱한 랜카드를 고른 것 같으면 네트워크 탭 → SmartThings → **WoL 어댑터** 드롭다운에서 바꾸세요([[SmartThings Edge 드라이버]]).
- "…에서 WoL이 켜져 있습니다"인데도 안 켜지면: 드라이버에 넣은 MAC이 **켜진 유선 어댑터**의 것인지, 종료 후 어댑터 LED가 살아 있는지, 라우터가 브로드캐스트를 막지 않는지 확인. 절전(S3)에서는 되고 완전 종료(S5)에서는 안 되면 BIOS의 "ErP/EuP" 절전 옵션을 끄세요.
- 경고 "WoL status unavailable (requires admin privileges)"는 콘솔 모드(`run`)를 비관리자로 띄웠을 때 나옵니다. 설치된 서비스에서는 나오지 않습니다.

## 4. 텔레그램 메시지가 안 옴

순서대로 확인:

1. 알림 탭 **[테스트 발송]** 이 "✓ 전송됨"인가? 실패 메시지별 원인은 [[텔레그램 알림 설정]] §3.
2. **"텔레그램 알림 사용"** 이 켜져 있고 저장했는가? 로그에 `Telegram notifications are off or incomplete (enabled/bot_token/chat_id); events are dropped`가 있으면 셋 중 하나가 빠진 것.
3. 그 이벤트의 **체크**가 켜져 있는가? 예약 생성·취소, 서비스 중지는 기본 꺼짐.
4. **조용한 시간대 / 뮤트** 중인가? `/status`에 "알림 일시 중지: …"가 보이거나 조용한 시간이면 요약으로 묶여 나중에 옵니다. 유예 시작·강제 종료는 예외.
5. 보안 알림이 안 오면 **5분 집계** 중일 수 있습니다(같은 출처의 반복은 창이 닫힐 때 한 번).
6. 로그에 `Telegram sink ready (chat_id=…, lang=ko, detail=full)`가 있으면 발송 경로는 정상. `notify: … send failed` 류가 있으면 네트워크/토큰 문제.
7. `Telegram API error 401: Unauthorized` → 토큰 재발급됨(BotFather `/revoke` 등). 새 토큰 입력.
8. `chat not found` → 그 채팅에서 봇에게 먼저 메시지를 보낸 적이 없음. 그룹이면 봇이 그룹에 있어야 함.

## 5. 텔레그램 명령에 반응이 없음

| 로그 | 원인·해결 |
|---|---|
| `Telegram control: polling started`가 없음 | 제어 토글 꺼짐, 또는 알림 사용·토큰·Chat ID 중 하나가 비어 있음. 모두 채우고 저장 |
| `Telegram: ignored message from unknown chat 987654321 (@me): /status` | 보낸 채팅이 허용 목록에 없음. 그 ID를 **허용 Chat ID**에 추가하거나 Chat ID와 같은 채팅에서 보내기 |
| `telegram: poller: getUpdates failed: Telegram API error 409: Conflict …` | 같은 토큰으로 **다른 곳에서도 폴링** 중(다른 PC에 같은 토큰, 또는 `run` 콘솔과 서비스 동시 실행). 한 봇은 한 곳에서만 |
| `telegram: poller: getUpdates failed: … (retry in 4s)` 반복 | 네트워크·프록시·방화벽이 `api.telegram.org` 아웃바운드 443을 막음 |
| `Telegram control: cannot read bot token (…); control stays off` | 다른 PC의 config.json → 토큰 재입력 |
| `telegram: poller: ignoring /shutdown from … sent 25m0s ago (older than 10m0s)` | 아래 §6 |
| 로그에 아무것도 없음 | 봇에게 보낸 것이 맞는지(사용자 이름 `…_bot`), `/`로 시작하는지 확인. 일반 텍스트는 `/help`로 답함 |

명령 메뉴(`/` 입력 시 목록)가 안 뜨면 `setMyCommands failed` 로그를 확인하세요. 메뉴가 없어도 명령은 동작합니다.

## 6. "오래된 명령이라 실행하지 않았습니다" 답장이 오는 이유

메시지를 **보낸 시각**이 서비스가 받은 시각보다 10분 이상 이전이면 실행하지 않습니다. PC가 절전 중이거나 네트워크가 끊긴 동안 보낸 명령이 복귀 후 한꺼번에 도착해 예상치 못한 시점에 PC가 꺼지는 것을 막기 위한 것입니다. 지금도 실행하고 싶으면 명령을 다시 보내세요. PC가 완전히 꺼져 있던 동안의 명령은 부팅 시 답장 없이 폐기됩니다.

## 7. 업데이트가 릴리스 페이지만 여는 경우

대화상자의 문구를 보면 원인이 나옵니다 — [[자동 업데이트와 서명]] §4.

| 문구 | 원인 |
|---|---|
| "이 릴리스에는 서명된 업데이트 정보가 없어…" | 릴리스에 `update.json`/`.sig`가 없음(서명 도입 전 릴리스 또는 수동 릴리스) |
| "업데이트 정보의 서명이 올바르지 않습니다…" | 서명 키가 회전됨 또는 자산 손상. 릴리스 페이지에서 한 번 수동 교체 |
| "현재 버전에서는 바로 업데이트할 수 없습니다. 먼저 … 이상으로…" | `min_version` 제한. 안내된 버전을 먼저 설치 |
| "이 릴리스에는 자동 업데이트용 exe가 없습니다…" | 아키텍처 불일치 또는 자산 누락 |
| "업데이트 확인 실패: …" | 네트워크. GitHub(`api.github.com`, `github.com`, `objects.githubusercontent.com`) 아웃바운드 확인 |
| 버튼이 항상 [다운로드 페이지 열기]이고 버전이 `dev` | 태그 없이 빌드한 개발 빌드. 자동 교체 없음 |

교체 단계에서 실패했다면 exe 옆 `gui.log`를 보세요. `.old` 파일이 남아 있으면 롤백된 것입니다.

## 8. 다른 PC로 config.json을 복사했더니 토큰이 사라짐

정상 동작입니다. 토큰은 DPAPI 머신 키로 암호화되어 다른 PC에서는 풀 수 없고, 서비스가 `telegram.bot_token cannot be decrypted on this machine (config copied from another PC?); token cleared, enter it again`을 남기며 비웁니다. 알림 탭에서 토큰을 다시 넣고 저장하세요. 나머지 설정은 그대로 쓰입니다.

## 9. 그 밖의 증상

| 증상 | 원인·해결 |
|---|---|
| `turnscreenoff`가 안 됨 | 로그인된 사용자 세션이 있어야 함. 잠금 화면·로그아웃 상태에서는 동작하지 않음 |
| `hibernate`가 안 됨 | Windows에서 최대 절전이 꺼짐 → 관리자 터미널 `powercfg /h on`. 로그 `exec [shutdown [/h]] error` + 알림 "명령 실행 실패" |
| 원격 명령이 5분 뒤에 실행됨 | 유예 기본값. 설정 탭 → 원격 명령 유예 → "사용 안 함 (즉시 실행)" |
| 앱 명령 탭의 종료가 바로 꺼짐 | 의도된 동작 — 앱/WebUI/텔레그램 [확인]의 명령은 유예 없이 즉시 |
| WebUI 주소가 403 "WebUI is disabled" | 설정 탭 → "WebUI 브라우저 접속 허용" 켬 + 시크릿 + 서비스 재시작 |
| LAN 다른 기기에서 5001 접속 불가 | 방화벽 규칙 "SmartThings PC Control" 확인(`install` 재실행으로 재생성), 서드파티 방화벽, 공용 네트워크 프로필 |
| 설정 저장 시 "Restart service to apply port/remote-access changes." | 포트·WebUI 접속 변경은 재시작 필요. 도구 → [서비스 재시작] |
| 예약 탭 라벨이 "이 앱 / WebUI에서 예약"인데 내가 건 예약이 아님 | 텔레그램 `/shutdown 30`으로 건 예약도 같은 라벨. `/status`나 로그(`origin telegram`)로 확인 |
| 언어를 바꿨는데 텔레그램 메시지는 옛 언어 | 메시지 언어는 **알림 탭을 저장할 때** 앱 언어로 기록됨. 알림 탭에서 아무 값이나 바꿨다 되돌린 뒤 저장, 또는 `config.json`의 `telegram.lang` 수정 |
| `state.json`·`gui.log`가 생겼다 | 정상 파일 — [[설정 파일 레퍼런스]] |

## 10. 로그 보는 법

- **앱 로그 탭**: 마지막 100줄, 3초 자동 새로고침, **필터…** 에 키워드 입력(대소문자 무시). [로그 파일 열기]로 전체, [폴더 열기]로 exe 폴더.
- **파일**: exe 옆 `service.log`(512KB마다 `.1`~`.3`으로 회전), 업데이트는 `gui.log`.
- 유용한 필터:

| 필터 | 보이는 것 |
|---|---|
| `Request:` | SmartThings 요청 전부(`UNAUTHORIZED` 포함) |
| `Command:` / `Scheduled` / `Schedule` | 명령 실행, 유예·예약 생성/취소/대체 |
| `Telegram` | 발송·폴링·명령·미허용 채팅 |
| `WARNING` | 설정 파싱, 포트, 토큰, 방화벽 문제 |
| `exec` | shutdown.exe/PowerShell 실행 결과 |
| `Update` / `Version changed` | 서비스 측 릴리스 확인, 버전 변경 |
| `Power:` | 절전 진입/해제 |

로그 예:

```
2026/09/15 14:30:01 Request: GET /shutdown from 192.168.1.10:51234
2026/09/15 14:30:01 Scheduled: shutdown in 5 min (at 14:35:01, origin remote)
2026/09/15 14:30:01 Command: shutdown deferred 5 min (grace period — cancel from the app or tray)
2026/09/15 14:30:01 Tray app launched in user session for shutdown grace toast
2026/09/15 14:31:40 Schedule cancelled: shutdown
2026/09/15 14:31:41 Telegram: grace message 512 updated (✅ 취소됨 · 14:31 · API)
```

서비스 로그의 시각은 로컬 시간이며, 시크릿은 `/***/`로 마스킹되지만 **텔레그램 Chat ID와 IP는 그대로** 남으니 로그를 공유할 때 주의하세요.

## 11. 이슈 제기

[GitHub Issues](https://github.com/Protomothis/smartthings-pc-control/issues)에 다음을 함께 적어 주세요.

1. 버전(`smartthings-pc-control.exe version` 또는 앱 상단), Windows 버전
2. 무엇을 했고 무엇을 기대했으며 실제로 무엇이 일어났는지
3. `service.log`의 관련 부분(시크릿·Chat ID·IP는 가려서), 업데이트 문제면 `gui.log`
4. `config.json`에서 관련 키(토큰·시크릿 제외)
5. 재현 단계와 빈도(항상/가끔)

기능 제안도 같은 곳에 남겨 주세요. 개발 참고는 [[아키텍처]].
