> **한국어** · [English](Linux-Install-EN)

화면 없는 Linux 서버(Proxmox 호스트, 홈 서버, NAS 등)에 PC Control을 설치하고 SmartThings에 연결하는 방법입니다. Linux 클라이언트는 **v1.3.0**부터 있습니다. Windows PC는 [[Windows 설치]]를 보세요.

## 되는 것

- 끄기 · 재시작, 유예(기본 5분)와 취소, 예약
- Wake-on-LAN으로 깨우기, 상태(켜짐 · 꺼짐 · 가동 시간)
- 텔레그램 알림과 명령, 브라우저 WebUI
- 절전 · 최대 절전은 OS가 지원할 때만
- 데스크톱 세션이 있는 Linux PC는 잠금과 잠들지 않기도 됩니다

트레이 앱, 볼륨 · 미디어, 화면 알림, 프리셋, 앱 감지 같은 데스크톱 기능은 없습니다. SmartThings 앱에서는 이 기능만 있는 서버 화면으로 보입니다.

## 준비물

- systemd를 쓰는 Linux, amd64 또는 arm64 (Debian · Ubuntu · Proxmox VE는 .deb, 그 밖은 tar.gz)
- root 권한(`sudo`)
- Edge 드라이버를 돌릴 수 있는 SmartThings 허브. 허브와 서버는 **같은 서브넷**에 있어야 합니다

## 1. 설치

한 줄 설치(가장 새 정식 릴리스를 받아 SHA-256을 확인하고, Debian 계열은 .deb, 나머지는 tar.gz로 설치):

```sh
curl -fsSL https://raw.githubusercontent.com/Protomothis/smartthings-pc-control/main/packaging/linux/get.sh | sudo sh
```

특정 버전은 `... | sudo sh -s -- --version v1.3.0`. 다시 실행하면 그 자리에서 업그레이드됩니다.

직접 설치하려면 [Releases](https://github.com/Protomothis/smartthings-pc-control/releases/latest)에서 받습니다.

```sh
# .deb (amd64 · arm64)
wget https://github.com/Protomothis/smartthings-pc-control/releases/latest/download/smartthings-pc-control_linux_amd64.deb
sudo apt install ./smartthings-pc-control_linux_amd64.deb

# tar.gz
tar -xzf smartthings-pc-control_linux_amd64.tar.gz
cd smartthings-pc-control_*/ && sudo ./install.sh
```

설치하면 systemd 서비스 `smartthings-pc-control`가 켜지고 부팅 때마다 시작됩니다. 서비스는 root로 돕니다(전용 사용자로 돌리려면 tar.gz에서 `sudo ./install.sh --user stpc`, polkit 0.106 이상 필요).

> [!NOTE]
> **시험판 설치**: 정식 v1.3.0 전에는 시험판(rc)만 있습니다. `--version v1.3.0-rcN`으로 설치하고(`N`은 [Releases](https://github.com/Protomothis/smartthings-pc-control/releases)의 최신 rc 번호), 이미 깔았으면 `sudo smartthings-pc-control update --pre`로 올립니다.

## 2. 시크릿 정하기

```sh
sudo smartthings-pc-control setup
```

대화형으로 시크릿(Enter면 새로 만들어 줌), LAN에서 WebUI 열기, 텔레그램, 사용률(CPU · GPU · 전력) 보내기를 묻습니다. 스크립트에서는 옵션으로 줄 수 있습니다.

```sh
sudo smartthings-pc-control setup --generate-secret        # 무작위 시크릿을 만들어 한 번만 보여 줌
sudo smartthings-pc-control setup --secret '<시크릿>'
sudo smartthings-pc-control setup --telemetry on            # 사용률 카드 (기본 꺼짐)
sudo smartthings-pc-control setup --telegram-token '<토큰>' --telegram-chat-id '<chat id>'   # 명령도 받으려면 --telegram-control
sudo smartthings-pc-control setup --remote-webui            # WebUI를 LAN에도 열기
```

저장한 뒤 `sudo systemctl restart smartthings-pc-control`로 적용합니다. 시크릿이 없으면 서비스는 떠 있어도 허브 API를 닫아 둡니다(시크릿 없이 열면 LAN의 누구나 서버를 끌 수 있기 때문).

시크릿을 정하면 WebUI가 `http://127.0.0.1:5002`에 열립니다(로그인은 시크릿). `--remote-webui`를 켜면 `http://<서버 주소>:5002`로 LAN에서도 열 수 있습니다.

## 3. SmartThings에 장치 추가

1. 채널 초대 링크를 열고 **[Enroll]** → 허브를 고릅니다: <https://bestow-regional.api.smartthings.com/invite/Kr2zNWYgpp2A> (채널 이름 **Protomothis**)
2. 채널의 **SmartThings PC Control** 드라이버를 **[Install]** 합니다.
3. 서버가 켜져 있는 상태에서 SmartThings 앱 **[+] → 기기 추가 → 주변 기기 검색**을 누릅니다.
4. 새 장치의 **설정**에 2단계의 **시크릿**을 넣습니다.

## 4. 동작 확인

```sh
smartthings-pc-control status
```

`Daemon: answering`이면 서비스가 응답하는 것이고, 시크릿 · WebUI · 텔레그램 설정과 Wake-on-LAN 상태도 함께 나옵니다(설정을 다 보려면 `sudo`). SmartThings 앱에서 장치가 `켜짐`으로 보이면 끝입니다.

### Wake-on-LAN

BIOS와 랜카드 둘 다에서 켜야 합니다.

- **BIOS**: Wake on LAN(또는 Power On by PCIe) 켜기, ErP 끄기.
- **랜카드**: `sudo ethtool -s <랜카드> wol g`. 많은 드라이버가 부팅 때 되돌리므로 네트워크 설정에 남기세요. 예: ifupdown(Proxmox 포함)은 `/etc/network/interfaces`의 그 랜카드 `iface` 블록에
  ```
  post-up /usr/sbin/ethtool -s <랜카드> wol g
  ```
  Proxmox에서는 `vmbr0`가 아니라 그 뒤의 실제 랜카드입니다. systemd-networkd는 `.link` 파일의 `WakeOnLan=magic`, NetworkManager는 연결의 Wake-on-LAN 설정을 쓰세요.

`smartthings-pc-control status`의 `WoL:` 줄이 `ready`면 준비된 것입니다. `state unknown`이면 ethtool이 없거나 상태를 읽을 권한이 없는 것입니다(`apt install ethtool`; `--user` 설치는 읽지 못해 늘 모름으로 보입니다).

### Proxmox 호스트 팁

- 앱에서 끄면 Proxmox가 게스트를 스스로 정리하고 끕니다.
- 하이퍼바이저가 실수로 절전에 들어가지 않게 절전을 막아 두세요.
  ```sh
  sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
  ```
- Proxmox 방화벽을 켜 두었다면 아래 포트를 여세요.

## 업데이트

```sh
sudo smartthings-pc-control update            # 서명을 확인하고 최신 정식 릴리스 설치 · 재시작
smartthings-pc-control update --check         # 확인만
sudo smartthings-pc-control update --pre      # 시험판(rc)까지
sudo smartthings-pc-control update --version v1.3.0   # 그 버전 (--force: 같거나 낮은 버전 다시 설치)
```

새 버전이 있으면 `status`와 (update-motd가 있는 배포판에서) SSH 로그인 화면에도 알립니다. 한 줄 설치를 다시 실행해도 됩니다.

## 제거

```sh
sudo apt remove smartthings-pc-control    # .deb (apt purge 는 설정 · 상태까지 삭제)
sudo ./uninstall.sh                       # tar.gz, 풀었던 폴더에서 (--purge 는 설정 · 상태까지 삭제)
```

설정은 `/etc/smartthings-pc-control/config.json`, 상태는 `/var/lib/smartthings-pc-control/`에 있습니다. SmartThings 앱의 장치도 함께 지우세요.

## 문제 해결

| 증상 | 확인 |
|---|---|
| 주변 기기 검색에 서버가 안 나옴 | 허브와 같은 서브넷인지, 그 사이에서 멀티캐스트(`239.255.255.250`)가 막히지 않는지. 방화벽이 켜져 있으면 **TCP 5001**과 **UDP 1900**을 LAN에 여세요(설치 스크립트는 방화벽을 건드리지 않습니다) |
| `status`가 `hub API off until a secret is set` | `sudo smartthings-pc-control setup`으로 시크릿을 정하고 서비스 재시작 |
| `status`가 `not answering` | `systemctl status smartthings-pc-control`, `journalctl -u smartthings-pc-control -b` |
| 장치 상태가 `시크릿 불일치` | 장치 설정의 시크릿과 `setup`의 시크릿이 같은지 |
| WoL로 안 깨어남 | `status`의 `WoL:` 줄, BIOS 설정, 재부팅 뒤에도 `ethtool <랜카드>`가 `Wake-on: g`인지 |
| WebUI가 LAN에서 안 열림 | `setup --remote-webui`, 서비스 재시작, 방화벽에서 TCP 5002 |

로그: `journalctl -u smartthings-pc-control -f`. 더 많은 사례: [[문제 해결과 FAQ]].
