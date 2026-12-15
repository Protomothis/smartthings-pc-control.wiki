> [한국어](Windows-설치) · **English**

How to install PC Control on a Windows PC and connect it to SmartThings. For a Linux server, see [[Install on Linux|Linux-Install-EN]].

## What you need

- A Windows 10 or 11 PC (64-bit)
- A SmartThings hub that runs Edge drivers. The hub and the PC must be on the **same subnet** (usually behind the same router)
- An administrator account on the PC (to approve UAC during install)

## 1. Install

Download one of these from [Releases](https://github.com/Protomothis/smartthings-pc-control/releases/latest).

| | Installer (recommended) | Single exe |
|---|---|---|
| File | `SmartThingsPCControl-Setup-<version>.exe` | `smartthings-pc-control.exe` |
| Install | Run it and follow the wizard (approve UAC) | Put it in a folder of its own, run it → **Settings → Service Management → [Install service]** |
| Location | `C:\Program Files\SmartThings PC Control\` | The folder you chose |

Either way you get the Windows service (runs before anyone signs in, starts automatically), firewall rules (TCP 5001, UDP 1900), a Start menu entry and the tray app starting at sign-in. The install folder is locked to administrators.

- With the exe, use a **folder that holds only the exe**. The service points at that path, so do not move it after installing. The app warns you first if it sits in Downloads, the Desktop or a similar folder.
- The app is not code-signed yet, so SmartScreen may warn: click **More info → Run anyway**. If Defender removed it, see [[Troubleshooting and FAQ|Troubleshooting-and-FAQ-EN]].
- From the command line: `smartthings-pc-control.exe install` in an administrator terminal ([[CLI and API Reference|CLI-and-API-Reference-EN]]).

## 2. Set a secret

On the app's home screen open **Settings → Service Settings → Secret**, enter a long random string and press [Save]. The hub uses it as a password for its commands, and you will enter the same value in the SmartThings device settings in the next step.

> [!WARNING]
> Without a secret anyone on the same network can shut this PC down. Always set one. ([[Security|Security-EN]])

## 3. Add the device in SmartThings

1. Open the channel invite and press **[Enroll]**, then pick your hub: <https://bestow-regional.api.smartthings.com/invite/Kr2zNWYgpp2A> (channel **Protomothis**)
2. **[Install]** the **SmartThings PC Control** driver from the channel. The hub keeps the driver up to date from then on.
3. With the PC on and PC Control running, open the SmartThings app → **[+] → Add device → Scan nearby**. Discovery is the only way to add the device.
4. Enter the **secret** from step 2 in the new device's **settings**.

The device model `PC Control · <8 characters>` matches **This PC's ID** on the app's **Connections → SmartThings** screen; use it to tell PCs apart ([[Multiple PCs|Multiple-PCs-EN]]). The driver's texts are Korean by default: set the device setting `문구 언어 (Language)` to English if you prefer. Device screens and settings: [[SmartThings Edge Driver|SmartThings-Edge-Driver-EN]].

## 4. Check that it works

- The **Connections** card on the app's home screen shows `Hub connected`.
- In the SmartThings app the device shows as on, and a command such as screen off works.
- Remote shutdown, restart and sleep run after a **5-minute grace period** by default; until then you can cancel from the Windows notification, the tray, the app, Telegram or SmartThings ([[Grace Period and Schedules|Grace-Period-and-Schedules-EN]]).
- To wake the PC with Wake-on-LAN, enable WoL in the BIOS and the network driver, and check the state under **Connections → SmartThings → WoL adapter**.

Telegram notifications and commands are optional: [[Telegram|Telegram-EN]].

## Update

The app tells you about a new, signature-verified release; install it under **Settings → Update**. A PC installed with the installer updates with the new installer, an exe install by swapping the exe. Settings are kept. Details: [[Auto-Update and Signing|Auto-Update-and-Signing-EN]].

## Uninstall

- Installer: remove SmartThings PC Control under **Windows Settings → Apps**. It asks whether to delete the settings and logs (kept by default).
- Exe: in the app **Settings → Service Management → [Uninstall service]** (or `smartthings-pc-control.exe uninstall` in an administrator terminal). This removes the service, firewall rules and shortcuts; `config.json` and the logs stay in the install folder, so delete the folder if you want them gone.

Also delete the device in the SmartThings app.

## Troubleshooting

| Symptom | Check |
|---|---|
| The PC does not show up in Scan nearby | The hub and PC are on the same subnet, the Windows network profile is **Private**, and no antivirus or other firewall blocks **TCP 5001** and **UDP 1900**. If **Last search** on **Connections → SmartThings** does not change, the hub's discovery is not reaching the PC |
| The device says `Secret mismatch` | The secret in the device settings matches the PC's |
| The app cannot reach the service | Under **Settings → Service Management** check that the service is installed and running. If you moved the exe after installing, install again |
| WoL does not wake the PC | BIOS and network driver WoL settings, the adapter chosen under **WoL adapter** |

Logs: `service.log` in the install folder (**Logs** at the bottom of the home screen) and `%LOCALAPPDATA%\SmartThings PC Control\gui.log`. More cases: [[Troubleshooting and FAQ|Troubleshooting-and-FAQ-EN]].
