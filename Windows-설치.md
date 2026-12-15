> **한국어** · [English](Windows-Install-EN)

Windows PC에 PC Control을 설치하고 SmartThings에 연결하는 방법입니다. Linux 서버는 [[Linux 설치]]를 보세요.

## 준비물

- Windows 10 · 11 PC (64비트)
- Edge 드라이버를 돌릴 수 있는 SmartThings 허브. 허브와 PC는 **같은 서브넷**(보통 같은 공유기 아래)에 있어야 합니다
- PC의 관리자 계정 (설치할 때 UAC 승인)

## 1. 설치

[Releases](https://github.com/Protomothis/smartthings-pc-control/releases/latest)에서 둘 중 하나를 받습니다.

| | 설치 프로그램 (추천) | exe 하나 |
|---|---|---|
| 파일 | `SmartThingsPCControl-Setup-<버전>.exe` | `smartthings-pc-control.exe` |
| 설치 | 실행 → 마법사를 따라감(UAC 승인) | 전용 폴더에 두고 실행 → **설정 → 서비스 관리 → [서비스 설치]** |
| 위치 | `C:\Program Files\SmartThings PC Control\` | 직접 고른 폴더 |

어느 쪽이든 Windows 서비스(로그인 전에도 동작, 자동 시작), 방화벽 규칙(TCP 5001, UDP 1900), 시작 메뉴 항목, 로그인 시 트레이 자동 시작이 함께 만들어집니다. 설치 폴더는 관리자 전용으로 잠깁니다.

- exe로 설치할 때는 **exe만 든 전용 폴더**에 두세요. 서비스가 그 경로를 가리키므로 설치 뒤에는 옮기지 마세요. 다운로드 · 바탕 화면 같은 폴더면 앱이 먼저 경고합니다.
- 코드 서명이 아직 없어 SmartScreen이 경고하면 **추가 정보 → 실행**을 누르세요. Defender가 지웠다면 [[문제 해결과 FAQ]]를 보세요.
- 명령줄로는 관리자 터미널에서 `smartthings-pc-control.exe install` ([[CLI와 API 레퍼런스]]).

## 2. 시크릿 정하기

앱 홈의 **설정 → 서비스 설정 → 시크릿**에 길고 무작위한 문자열을 넣고 [저장]합니다. 허브가 명령을 보낼 때 쓰는 비밀번호이고, 다음 단계에서 SmartThings 장치 설정에도 같은 값을 넣습니다.

> [!WARNING]
> 시크릿이 비어 있으면 같은 네트워크의 누구나 이 PC를 끌 수 있습니다. 꼭 정하세요. ([[보안]])

## 3. SmartThings에 장치 추가

1. 채널 초대 링크를 열고 **[Enroll]** → 허브를 고릅니다: <https://bestow-regional.api.smartthings.com/invite/Kr2zNWYgpp2A> (채널 이름 **Protomothis**)
2. 채널의 **SmartThings PC Control** 드라이버를 **[Install]** 합니다. 이후 드라이버 업데이트는 허브가 알아서 받습니다.
3. PC가 켜져 있고 PC Control이 도는 상태에서 SmartThings 앱 **[+] → 기기 추가 → 주변 기기 검색**을 누릅니다. 장치는 이 검색으로만 추가됩니다.
4. 새 장치의 **설정**에 2단계의 **시크릿**을 넣습니다.

장치 모델 `PC Control · <8자리>`는 앱 **연결 → SmartThings** 화면의 **이 PC의 ID**와 같습니다. PC가 여러 대면 이 값으로 구분하세요([[여러 PC 설정]]). 장치 화면과 설정은 [[SmartThings Edge 드라이버]]에 있습니다.

## 4. 동작 확인

- 앱 홈의 **연결** 카드에 `허브 연결됨`이 보이면 연결된 것입니다.
- SmartThings 앱에서 장치가 `켜짐`으로 보이고, 화면 끄기 같은 명령이 듣는지 봅니다.
- 원격 종료 · 재시작 · 절전은 기본 **5분 유예** 뒤에 실행되고, 그동안 Windows 알림 · 트레이 · 앱 · 텔레그램 · SmartThings에서 취소할 수 있습니다([[원격 명령 유예와 예약]]).
- Wake-on-LAN으로 깨우려면 BIOS와 랜카드 드라이버에서 WoL을 켜고, 앱 **연결 → SmartThings → WoL 어댑터**에서 상태를 확인하세요.

텔레그램 알림과 명령은 선택입니다: [[텔레그램]].

## 업데이트

앱이 서명을 확인한 새 버전을 알려 주고, **설정 → 업데이트**에서 설치합니다. 설치 프로그램으로 깐 PC는 새 설치 프로그램으로, exe로 깐 PC는 exe를 바꿔 끼워 올라갑니다. 설정은 그대로 남습니다. 자세한 내용: [[자동 업데이트와 서명]].

## 제거

- 설치 프로그램: **Windows 설정 → 앱**에서 SmartThings PC Control을 제거합니다. 설정과 로그를 지울지 묻습니다(기본은 남김).
- exe: 앱 **설정 → 서비스 관리 → [서비스 제거]**(또는 관리자 터미널에서 `smartthings-pc-control.exe uninstall`). 서비스 · 방화벽 규칙 · 바로가기가 지워지고, 설치 폴더의 `config.json` · 로그는 남으니 필요하면 폴더째 지우세요.

SmartThings 앱의 장치도 함께 지우세요.

## 문제 해결

| 증상 | 확인 |
|---|---|
| 주변 기기 검색에 PC가 안 나옴 | 허브와 PC가 같은 서브넷인지, Windows 네트워크 프로필이 **개인**인지, 백신 · 다른 방화벽이 **TCP 5001**과 **UDP 1900**을 막지 않는지. 앱 **연결 → SmartThings**의 **마지막 검색 요청** 시각이 그대로면 허브의 검색이 PC까지 오지 않는 것입니다 |
| 장치 상태가 `시크릿 불일치` | 장치 설정의 시크릿과 PC의 시크릿이 같은지 |
| 앱이 서비스에 연결되지 않음 | **설정 → 서비스 관리**에서 서비스가 설치 · 실행 중인지. 설치 뒤 exe를 옮겼다면 다시 설치 |
| WoL로 안 깨어남 | BIOS · 랜카드 WoL 설정, **WoL 어댑터**에서 고른 랜카드 |

로그는 설치 폴더의 `service.log`(앱 홈 맨 아래 **로그**)와 `%LOCALAPPDATA%\SmartThings PC Control\gui.log`에 있습니다. 더 많은 사례: [[문제 해결과 FAQ]].
