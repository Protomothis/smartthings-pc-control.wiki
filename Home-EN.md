> [한국어](Home) · **English**

**SmartThings PC Control** turns PCs and servers on and off from SmartThings and Telegram.

- **Windows PC**: a service plus a tray app. Power, schedules and Wake-on-LAN, plus volume and media, messages on the PC screen, presets, running-app detection, keep awake and laptop battery.
- **Linux server** (from v1.3.0): a headless agent. Power off, restart, schedules, Wake-on-LAN, status, Telegram and a browser WebUI.

The SmartThings side is this project's own Edge driver, running locally on the hub.

## Getting started

1. **Install**: [[Install on Windows|Windows-Install-EN]] or [[Install on Linux|Linux-Install-EN]]
2. Set a **secret** (Windows: in the app's settings; Linux: `sudo smartthings-pc-control setup`).
3. **SmartThings**: enroll in the **Protomothis** channel ([invite link](https://bestow-regional.api.smartthings.com/invite/Kr2zNWYgpp2A)), install the driver, add the device with **Scan nearby**, and enter the secret in the device settings.
4. **Telegram (optional)**: [[Telegram|Telegram-EN]]

Remote shutdown, restart and sleep wait a **5-minute grace period** by default and can be cancelled meanwhile ([[Grace Period and Schedules|Grace-Period-and-Schedules-EN]]).

## Pages

| Page | Contents |
|---|---|
| [[Install on Windows|Windows-Install-EN]] | Installer or exe, secret, adding the device, update, uninstall, troubleshooting |
| [[Install on Linux|Linux-Install-EN]] | One-line install, .deb, tar.gz, `setup`, adding the device, WoL, Proxmox, update, uninstall |
| [[Desktop App Guide|Desktop-App-Guide-EN]] | (Windows) app screens and tray |
| [[PC Remote Features|PC-Remote-Features-EN]] | (Windows) volume and media, now playing, messages to the PC, presets, watch list, keep awake, battery |
| [[SmartThings Edge Driver|SmartThings-Edge-Driver-EN]] | Channel, adding the device, screens, commands, schedules, automations, preferences, Wake-on-LAN |
| [[Multiple PCs|Multiple-PCs-EN]] | Two or more PCs: telling devices apart, cloned MachineGuid, one bot per PC |
| [[Grace Period and Schedules|Grace-Period-and-Schedules-EN]] | Grace time, ways to cancel, schedules |
| [[Telegram|Telegram-EN]] | Connecting a bot, commands and buttons, behaviour around sleep and reboot |
| [[Notification Categories and Quiet Hours|Notification-Categories-and-Quiet-Hours-EN]] | Notification events, security digest, quiet hours, `/quiet` |
| [[Config File Reference|Config-File-Reference-EN]] | Every `config.json` key, `state.json`, `tray.json`, log files |
| [[CLI and API Reference|CLI-and-API-Reference-EN]] | Subcommands, `/st/v1` API (5001), local API (5002) |
| [[Auto-Update and Signing|Auto-Update-and-Signing-EN]] | Check interval, signature verification, failures, manual replacement |
| [[Security|Security-EN]] | Secret, install folder permissions, WebUI exposure, Telegram allow list, token encryption |
| [[Troubleshooting and FAQ|Troubleshooting-and-FAQ-EN]] | Connection, discovery, WoL, notification, Telegram and update problems; logs |
| [[Architecture|Architecture-EN]] | (developers) package layout, event bus, build and release |

Some detail pages were written for PC app v1.2.0 and driver 1.1.0. If an app screen name differs, see the mapping table at the top of the [[Desktop App Guide|Desktop-App-Guide-EN]].

The driver's status texts are Korean by default. To see them in English, set the device setting `문구 언어 (Language)` to English.
