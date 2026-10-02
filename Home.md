**SmartThings PC Control**은 SmartThings와 텔레그램으로 Windows PC를 제어하는 Windows 서비스 + 트레이 앱입니다. 전원·예약·Wake-on-LAN에 더해 볼륨·미디어, PC에 메시지 띄우기, 프리셋 실행, 실행 중 앱 감지, 잠들지 않기, 노트북 배터리를 다룹니다. SmartThings 쪽은 이 프로젝트의 전용 Edge 드라이버가 맡습니다.

> English readers: see [[Home-EN]].

이 Wiki는 **PC 앱 v1.2.0**과 **드라이버 1.1.0** 기준입니다.

## 5분 시작하기

1. **설치** — [Releases](https://github.com/Protomothis/smartthings-pc-control/releases)에서 `smartthings-pc-control.exe`를 받아 `C:\Program Files\SmartThings PC Control\`에 두고 실행 → **설정 탭 → 서비스 관리 → [설치]** → UAC 승인. ([[설치와 첫 설정]])
2. **시크릿** — 설정 탭에서 시크릿을 정하고 **[저장]**합니다.
3. **SmartThings** — **Protomothis** 채널([초대 링크](https://bestow-regional.api.smartthings.com/invite/Kr2zNWYgpp2A))에 가입해 드라이버 **SmartThings PC Control**을 설치합니다. PC와 PC Control이 켜진 상태에서 SmartThings 앱의 **[주변 기기 검색]**으로 장치를 추가하고, 장치 설정에 시크릿을 넣습니다. ([[SmartThings Edge 드라이버]])
4. **텔레그램(선택)** — @BotFather로 봇을 만들고 **텔레그램 탭**에 토큰과 Chat ID를 넣습니다. ([[텔레그램]])

SmartThings에서 온 종료·재시작·절전·최대 절전은 기본 **5분 유예** 뒤 실행되며, 그동안 Windows 알림·트레이·예약 탭·텔레그램·SmartThings 앱에서 취소할 수 있습니다. ([[원격 명령 유예와 예약]])

<img src="images/gui-commands.png" alt="명령 탭" width="49%"> <img src="images/gui-share.png" alt="공유 탭" width="49%">

## 문서

| 페이지 | 내용 |
|---|---|
| [[설치와 첫 설정]] | 다운로드, 설치 위치(관리자 전용 폴더), 서비스 설치, 시크릿, 방화벽, 제거 |
| [[데스크톱 앱 가이드]] | 8개 탭(명령 · 예약 · 프리셋 · 공유 · SmartThings · 텔레그램 · 설정 · 로그), 저장 바, 트레이 |
| [[PC 원격 기능]] | 볼륨·미디어, 재생 정보, PC에 메시지 보내기, 프리셋, 감시 목록, 잠들지 않기, 배터리 |
| [[SmartThings Edge 드라이버]] | 채널 가입, 장치 추가, 화면·명령·예약, 자동화, 환경설정, Wake-on-LAN |
| [[여러 PC 설정]] | PC가 두 대 이상일 때 — 장치 구분, MachineGuid 복제, 봇 하나 = PC 하나 |
| [[원격 명령 유예와 예약]] | 유예 시간, 취소 경로, 예약 탭, 단일 예약 슬롯 |
| [[텔레그램]] | 봇 연결, 명령과 버튼, 절전·재부팅 시 동작 |
| [[알림 카테고리와 조용한 시간대]] | 21개 이벤트, 보안 집계, 조용한 시간대와 요약, `/quiet` |
| [[설정 파일 레퍼런스]] | `config.json` 전체 키, `state.json`·`tray.json`, 로그 파일 |
| [[CLI와 API 레퍼런스]] | exe 하위 명령, `/st/v1` API(5001), 로컬 API(5002) |
| [[자동 업데이트와 서명]] | 확인 주기, 서명 검증, 실패 시 동작, 수동 교체 |
| [[보안]] | 시크릿, 설치 폴더 권한, WebUI 노출, 텔레그램 허용 목록, 토큰 암호화 |
| [[문제 해결과 FAQ]] | 연결·검색·WoL·알림·텔레그램·업데이트 문제와 로그 |
| [[아키텍처]] | (개발자용) 패키지 배치, 이벤트 버스, 빌드·릴리스 |

v1.1.x에서 올라왔다면 [[문제 해결과 FAQ]]의 "v1.2.0으로 올린 뒤"를 먼저 보세요.
