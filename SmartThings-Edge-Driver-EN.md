> [한국어](SmartThings-Edge-드라이버) · **English**

> Linux servers (the Linux client in v1.3.0) are added through the same channel, the same driver and the same [Scan nearby]. When the driver recognizes a Linux server, it shows a server view with only power, schedules, WoL and connection state. The app tab and firewall notes below are for Windows; for Linux setup see [[Install on Linux|Linux-Install-EN]].

SmartThings integration is handled by this project's **SmartThings Edge driver**. The driver runs locally on the hub, talks to the PC service through the `/st/v1` API, and is distributed through the **Protomothis** channel. This page covers driver **1.1.0** and PC app **v1.2.0**.

---

# Installation

## 1. Check the requirements

| | |
|---|---|
| **Hub** | A SmartThings hub that can run Edge drivers |
| **PC app** | **v1.1.0 or later** is required to connect (if older, the status row shows `Version mismatch` and the notice says `Requires PC app v1.1.0 or newer`). The new features in driver 1.1 (media, presets, messages, watch list, keep awake, battery) need **v1.2.0** |
| **Network** | The hub and the PC on the **same subnet/VLAN**. Required for auto-discovery and Wake-on-LAN |
| **Firewall** | Inbound TCP 5001 and inbound **UDP 1900**. `install` creates both, and the service checks and repairs the UDP 1900 rule every time it starts |
| **Secret** | Not required but recommended. If empty, anyone on the LAN can control the PC and the driver shows a warning ([[Security|Security-EN]]) |

The network profile must be **Private**. On Public, Windows blocks inbound multicast regardless of the rules. Routers do not forward `239.255.255.250` between segments and Wi-Fi AP isolation blocks it too, so discovery cannot reach the PC if the hub and the PC are on different subnets — and **discovery is the only way to add a device.** As long as you finish adding the device on the same subnet, you can pin the address afterwards with the `PC IP 주소 (IP address)` device setting ([[Multiple PCs|Multiple-PCs-EN]]).

Virtual adapters such as Hyper-V, WSL or VPN can leave `SSDP: <name> did not join 239.255.255.250` in the startup log. This is normal — the responder skips those adapters and uses only the real LAN adapters.

## 2. Enroll in the channel

The channel name is **Protomothis**.

> **Channel invitation link:** <https://bestow-regional.api.smartthings.com/invite/Kr2zNWYgpp2A>

Open the link → [Enroll] → select your hub to join the channel.

## 3. Install the driver

[Install] **SmartThings PC Control** (currently **1.1.0**) from the **Protomothis** channel you joined. You can see installed drivers in the SmartThings app under *Menu → Settings → Linked services → Hub → Drivers*. After that, the hub receives updates automatically through the channel.

> **Update the PC app to v1.2.0 first.** The hub gets the driver on its own, but you have to update the PC app yourself. If the app is out of date, ` · Update app` is appended to the status row, the notice row says `Update the PC app to v1.2.0 or newer` (with something like ` (latest v1.2.1)` added when the driver knows of a newer release), and the new rows show `Needs PC app v1.2.0` and send no commands. Existing features such as power and schedules keep working. Pre-releases such as `v1.2.0-rc…` count as v1.2.0.

## 4. Prepare the PC

1. Set a secret on the desktop app's **Settings tab** and click [Save].
2. Check that the **discovery status** row on the **SmartThings tab** reads `Discovery responder on · Firewall rule OK`. The SSDP responder is always on; there is no setting to turn it on.
3. If you plan to wake the PC with Wake-on-LAN, use **WoL adapter** on the same tab to check which network card wakes the PC and that adapter's WoL state ([Wake-on-LAN setup](#wake-on-lan-setup)).

## 5. Add the device

> **Before you tap [Scan nearby], the PC must be on and PC Control must be running.** This scan is **the only way** to add a device — a PC that is off cannot answer, and if nothing answers, the driver **creates no device at all.**

In the SmartThings app: **[+] → Add device → Scan nearby**. The driver sends an `M-SEARCH` on the LAN and creates one device for each PC that answers. Devices are created **with the IP, port and host name already filled in**, so all you have to enter in the device settings is **the secret**.

| Value on the device | Example | Where to match it |
|---|---|---|
| Name | `DESKTOP-ABC PC` | The PC's host name |
| Model | `PC Control · 58bff996` | The app's *device information* screen. The first 8 characters are the same value as **This PC's ID** on the desktop app's **SmartThings tab** |

With several PCs, this **model name** tells you which device is which PC — [[Multiple PCs|Multiple-PCs-EN]].

## 6. When discovery finds nothing

If no PC answers, no device is created. The driver log gets a single line: `No PC answered · the PC and PC Control must be running and UDP 1900 reachable`. Check the following in order.

1. **Are the PC and PC Control running?** Check the tray icon, or run `smartthings-pc-control.exe status`.
2. **Is inbound UDP 1900 open?** Check that the **discovery status** on the app's SmartThings tab says `Firewall rule OK`. If it says `No firewall rule`, restart the service (each start checks and repairs the *SmartThings PC Control SSDP* rule). Also check that the network profile is **Private**.
3. **Did the hub's scan reach the PC?** Look at the **last search request** time on the same row (`Last search from 192.168.1.105, 12s ago`). If you started a scan and this time does not change, the problem is not the PC but the network in between.
4. **Hub allow list.** If the scan arrives but no device is created, check whether this hub is missing from `smartthings.allowed_hubs`. Click [Add current hub to the allow list] or empty the list.
5. **Same subnet?** If everything above is fine but no last search request is recorded, the hub and the PC are on different segments, or Wi-Fi AP/client isolation is on.

## 7. After moving to 1.2.0 — icons

- The device becomes a **switch** type, so you can pick any icon yourself with **Change icon** in the SmartThings app's device editor. With the old default type, Others, the app did not offer this menu.
- That is why the `아이콘` (icon) item in the device preferences is gone. The icon changes to a switch after the update, so if you want the icon you chose before (TV, plug and so on), pick it again in the device editor.
- You do not need to add the device again, and the battery card on laptops stays.

## 8. After moving from 1.0.x

- Existing devices **move to the new view automatically.** You do not need to add them again.
- Right after the move, some rows may show `-` for a short while (**up to about 10 minutes**). The driver resends all rows periodically, so they fill in by themselves. You can also tap [Refresh].
- Laptops move to the view with a battery card. Desktops do not get an empty battery card.
- The channel invitation link and the driver name stay the same.

---

# Usage

## Reading the screen

The **dashboard** shows the switch and the power state. When you open the device, the **status card** and the **control card** are at the top, followed by the v1.2.0 features.

| Status card | What it shows |
|---|---|
| Power state | On · Sleeping · Hibernated · Off · Waking up · Shutting down |
| Last run | `Shut down · SmartThings · 23:05`. If nothing has run yet, `None` |
| Schedule | `Shut down · in 4 min`. Over an hour, `Shut down · in 2 h`; over a day, `Shut down · in 1 d 3 h`. If none, `None` |
| Session | `In use` · `Locked · 20 min` (idle from 1 minute) · ` · kim` when the user name is sent. If exposure is off, `Off` |
| Status | `Connected · 3d 2h` (uptime). Without a response, `No reply · seen 12m ago`; if the PC is on and only the PC app has stopped, `PC app not responding`; otherwise the reason, such as `Not connected · Secret mismatch`. If the PC app is out of date, ` · Update app` at the end |
| Versions | `v1.2.0 · Driver 1.1`. If a new PC app version exists, ` · Update v1.2.1` |

| Control card | What it does |
|---|---|
| Command | Wake · Sleep · Hibernate · Restart · Shut down · Lock · Screen off · Screen on |
| Command to schedule | What a time-only schedule runs: Shut down · Restart · Sleep · Hibernate |
| Delay | 5 · 10 · 15 · 30 · 45 minutes, 1 · 1.5 · 2 · 3 · 4 · 6 · 8 · 12 hours, 1 · 2 · 3 days, and **Cancel schedule** |

| v1.2.0 features (need PC app v1.2.0) | What it shows / does |
|---|---|
| Media group | Track info · play/pause/stop · previous/next track · volume slider · mute (SmartThings standard rows) |
| Presets | The list `Preset 1`…`Preset 10` and the **Presets** row (`1 Game mode · 2 Start stream`) |
| Send a message to the PC | Enter text and a Windows notification appears on the PC screen. The row keeps the last text sent |
| **Watch list** card | Running apps (`Steam +1`, or `Detection off` when detection is off) · Watch 1…Watch 5 (`Running` / `Stopped` / `Empty`) · Watch names (`1 Steam · 3 OBS`) |
| **Keep awake** card | Switch |
| **Battery** card | Laptops only. Charge (%) and power source |

<img src="images/phone-watch-card.png" alt="The watch list card in the SmartThings app" width="50%">

*Watch list card: the first three cells (running apps · Watch 1 · Watch 2) appear first on the device screen; tap the card to see Watch 1–5 and the watch names.*

- **The version row stays even when the PC is off.** It shows the PC app version last seen; `v?` is used only for a PC that has never answered.
- Value texts are **written in both Korean and English** (`종료 (Shut down)`), because the app does not translate value labels. Row titles follow the hub language.
- **Lists rest on a "nothing selected" value** — `명령 선택… (Select a command)` for commands, `시간 선택… (Pick a delay)` for the delay, `프리셋 선택… (Pick a preset)` for presets. Opening a list and closing it without picking anything does nothing.
- **The Presets and Watch names rows show up to 12 characters per name** (longer names end in `…`). Even with long names, every number stays on the row.

How the v1.2.0 features work and the PC-side settings are in [[PC Remote Features|PC-Remote-Features-EN]].

## Turning on and off

- **Switch on** → sends the Wake-on-LAN magic packet three times — immediately, after 2 seconds and after 5 seconds — to both port 7 and port 9. The state becomes `Waking up`, and `On` once the PC answers. If there is no answer within 90 seconds, it returns to the previous state and shows "Wake failed".
- **Switch off** → sends the command in the `Off action` preference. The default is shut down, and if the PC has a grace period set, it follows that grace period.

The switch shows as on while the power state is `On` · `Waking up` · `Shutting down`. If you cancel the grace period on the PC, the switch goes back to on.

> **The device never goes offline.** Even when the PC is off, the device stays alive in the SmartThings app; the `Power state` and the switch tell you the PC is off. If the app greyed out an offline device, you could not use Wake-on-LAN exactly when you need it.

## When the PC is off and when only the PC app stops

The driver distinguishes **the PC being off** from **the PC being on with only the PC app stopped**.

| Situation | Power state | Status row | Notice row |
|---|---|---|---|
| PC off · network lost | Unchanged after the first failure; `Off` after **two failures in a row** (about 1 minute at the default interval) | `No reply · seen 3m ago` | `The PC is off or offline` |
| No response after sleep · hibernate | Stays `Sleeping` / `Hibernated` | Same as above | Same as above |
| Only the PC app stopped (update · uninstall · service restart · stopped by hand) | **Stays `On`** | `PC app not responding` | `The PC is on but the PC app isn't responding · restart the app on the PC` |

- **PC app not responding** appears when the PC app (v1.2.0 and later) says "only the app is stopping" just before it stops. For the next **10 minutes** the driver does not switch to off even if the PC does not answer (this carries over even if the driver restarts in the meantime). As soon as the PC app answers again or the PC reports a shutdown or sleep, it goes back to normal; if there is still no answer after 10 minutes, it becomes `Off` after two failures as usual.
- A PC app that stops without saying so (force-killed, old versions) cannot be told apart from a PC that is off, so the hub shows `Off`.

**Rows are handled differently.**

- **Display-only rows** — running apps on the watch list, track info (title), session — show `PC off` · `PC asleep` · `PC hibernated` · `PC app not responding` instead of the last value, and come back when the PC answers.
- **Values that routines use** — Watch 1–5, volume · mute, playback state, keep awake, watch names — **keep their last value.** This stops "when it turns off" or "when it stops" routines from firing every time the PC turns off.
- **Exception: an actual shutdown or restart.** When the PC reports a shutdown or restart, watch cells that were running become `Stopped` right away (because the apps really did close). Sleep · hibernate · PC app stopped · network lost leave the cells as they are.

## Wake-on-LAN setup

**The PC decides which network card it is woken through.** That choice is **SmartThings tab → WoL adapter** in the desktop app (the first item, `Automatic (Ethernet · B4-2E-99-45-B4-F5)`, shows the adapter picked automatically right now). The driver receives that value with the status query and remembers it — it stays even while the PC is off, so it can be used to wake it. If you fill in the device's `MAC 주소 (MAC address)` preference, **that value always wins.**

If WoL is off on the chosen adapter, the status row **names the adapter**, as in `Connected · WoL off (Ethernet)`, and the notice row says `Wake-on-LAN is off on Ethernet · check the SmartThings tab`. Check the following on that adapter.

1. **Device Manager → Network adapters → Properties → Power Management**: check "Allow this device to wake the computer" and "Only allow a magic packet to wake the computer". Also set "Wake on Magic Packet" on the **Advanced** tab to Enabled.
2. **BIOS/UEFI**: enable Wake on LAN / Power On by PCI-E. If the PC does not wake from full shutdown (S5), turn off the "ErP/EuP" power-saving option.
3. **Turn off Fast Startup** (Control Panel → Power Options → Choose what the power buttons do): on many boards WoL does not work after a shutdown while it is on.
4. **Wired connection**: most Wi-Fi adapters do not support WoL from full shutdown.
5. After making changes, check again with **[Refresh]** on the SmartThings tab.

If your router blocks `255.255.255.255`, change the device's `WoL 브로드캐스트 (Broadcast)` to the subnet broadcast address (for example `192.168.1.255`).

## Sending commands

Picking an item in the **Command** list sends it immediately. Whether it follows the grace period is decided by the `Button mode` preference (the default follows the grace period set on the PC). The **Last run** row tells you what was run.

> Screen on/off **needs a logged-in session** (it also works on the lock screen).

If volume, media, messages or presets cannot be sent, the status row or the notice row gives the reason: `Needs PC app v1.2.0` · `No user signed in` · `Media control is off` · `PC notifications are off` · `Try again shortly` · `Not supported on this PC` · `Failed on the PC`.

## While the PC is turning off or on

While a shutdown grace period is running, a shutdown, restart or sleep is in progress, or a wake has been sent and the driver is waiting for an answer, the command list shows what is happening right now.

| Now | What the command list reads |
|---|---|
| Waking | `켜는 중… (Waking…)` |
| Restarting | `재시작 진행 중… (Restarting…)` |
| Going to sleep / hibernating | `절전 진행 중… (Going to sleep…)` / `최대 절전 진행 중… (Hibernating…)` |
| Any other shutdown | `종료 진행 중… (Shutting down…)` |

Commands that come in during this time are **not sent** to the PC. The status row briefly shows `Shutting down · try again after` and returns to its usual text on the next refresh; once the transition is over, the list opens again by itself.

What is not blocked: **Refresh**, **cancelling the schedule** (`Cancel schedule` in the delay list), and **switch on**. Turning the switch on during a shutdown grace period cancels the grace period and the PC stays on.

> **A long schedule is not a transition.** Even with a shutdown set for 3 days from now, you can use the PC as usual and the command list stays open. Only a schedule that will run **within the grace period length set on the PC** is blocked. If the grace period is 5 minutes, that means the last 5 minutes.

## Scheduling

In **Command to schedule**, pick what to schedule (Shut down · Restart · Sleep · Hibernate), and in **Delay**, pick how long from now. There are 16 presets **from 5 minutes to 3 days (72 hours)**, and **Cancel schedule** in the list clears the schedule.

There is **one** schedule per PC, and a new schedule replaces the existing one. Cancelling from the app, the tray notification or Telegram is reflected immediately, and the reverse is true too. For details see [[Grace Period and Schedules|Grace-Period-and-Schedules-EN]].

> In automations the delay is a **string** — write the list value as is, `minutes: "30"`, not `minutes: 30`.

## Getting notifications

The driver itself does not send phone notifications. To get notifications in the SmartThings app, create a **routine (automation)** with the device state as the condition and [Send notification] as the action. For example, notify when the power state becomes `Off` or the connection becomes `No response`. Telegram notifications are sent separately by the Windows service — [[Telegram|Telegram-EN]].

To show a notification **on the PC screen** instead, choose the PC device's **Send a message to the PC** as the routine action.

## Session info (optional)

Turn on *Expose session info (lock, idle)* on the desktop app's **Sharing tab** to show the lock state and idle time on the device and use them as automation conditions. It is off by default.

> **Idle time appears only while the tray app is running.** The service runs in session 0 and cannot know the last input time, so the tray app in the user session reports the value every 30 seconds and the service uses only values from the last 90 seconds. The lock state and the user name do not depend on the tray app. Idle changes are not pushed; they update every poll interval.

## Building automations

### Bedtime schedule at midnight

Shut down a PC left on by mistake 30 minutes later, with room to cancel.

```
If  : time is 00:00 and the PC's power state is On
Then: PC pcDefer.schedule (minutes: "30", command: shutdown)
```

The 30-minute countdown appears on the SmartThings device, in a Windows notification, in the tray and in Telegram at the same time; cancel it anywhere and it disappears everywhere.

### Lock when everyone leaves

```
If  : all members leave home
Then: PC pcRemote.execute (command: lock, mode: immediate)
```

### Desk peripherals follow the PC's power

```
If  : the PC's power state changes to Waking up or On
Then: turn on the desk plug

If  : the PC's power state changes to Off or Sleeping
Then: turn off the desk plug
```

Including `Waking up` in the condition turns the monitor on early while the PC is being woken with WoL, so you do not miss the boot screen.

### Change the lights when a game starts

```
If  : the PC's Watch 1 is Running   (watch list 1 = Steam)
Then: living room lights scene "Game"
```

### Notify the PC when the front door opens

```
If  : the front door opens
Then: PC Send a message to the PC ("The front door opened")
```

### Stay awake during a movie

```
If  : the TV turns on
Then: turn on the PC's Keep awake
```

Other things you can use as conditions: power state, a schedule being set or cleared and the command to schedule, connection lost (`No response`), lock state (if session exposure is on), Watch 1–5 (Running / Stopped), the keep-awake switch, volume · mute · playback state, battery level (laptops).

---

# Reference

## Device preferences

**⋮ → Settings** at the top right of the device screen. Titles are written in both Korean and English.

| Setting | Description | Default |
|---|---|---|
| PC IP 주소 (IP address) | The PC's IPv4 address. **If left empty**, the address found by auto-discovery is used. If filled in, this value always wins | `""` |
| 검색 따라가기 (Follow discovery) | Follows the PC when auto-discovery reports it at a different IP. Turn it off to pin the current address | On |
| 서비스 포트 (Service port) | The service's command port | `5001` |
| 시크릿 (Secret) | The secret from the Settings tab, sent in the `X-PC-Secret` header. **Edge has no password input type, so the value is visible on screen while you type it** | `""` |
| MAC 주소 (MAC address) | MAC for Wake-on-LAN. **Usually left empty** — then the MAC of the WoL adapter the PC picked is used. If filled in, this value always wins | `""` |
| WoL 브로드캐스트 (Broadcast) | Address the magic packet is sent to | `255.255.255.255` |
| 상태 확인 주기 (Poll interval) | 10 seconds / 30 seconds / 1 minute / 5 minutes. Push handles immediate updates; polling is the safety net | 30 seconds |
| 스위치 끄기 동작 (Off action) | Command sent when the switch is turned off | Shut down |
| 버튼 실행 방식 (Button mode) | Whether the command list follows the PC's grace period or runs immediately. An automation's `execute` has its own `mode` | 설정된 유예 따름 (Grace) |
| 문구 언어 (Language) | Language of the status and schedule texts. The driver cannot read the hub locale, so automatic means Korean | 자동 (한국어) (automatic, Korean) |
| 잠들지 않기 시간 (Keep-awake min) | How long keep awake lasts when its switch is turned on (minutes, up to 1440). 0 means until turned off | 60 |

## Service-side settings

Desktop app **SmartThings tab**:

| Item | Description |
|---|---|
| Connection state | `Hub 192.168.1.20 · Driver v1.1.0 · Last seen 3s ago`. With no contact for more than 10 minutes, "No hub connected" |
| This PC's ID | 8-character short form and [Copy]. Same as the value shown as `PC Control · <8 characters>` in the device information in the SmartThings app |
| Discovery status | `Discovery responder on · Firewall rule OK · Last search from 192.168.1.105, 12s ago`. If none yet, `No search yet` |
| WoL adapter | The network card that receives the magic packet. With `Automatic` the service picks one; if you pick one yourself, that value is passed to the driver |
| Allowed hubs | Empty means all hubs are allowed. [Add current hub to the allow list] allows only the hub connected now |

Desktop app **Sharing tab**: Expose session info (lock, idle) · Include user name · Share what is playing · Detect running apps and the watch list. All are off by default.

Desktop app **Settings tab → Media & notifications**: Volume and media control · PC notifications (both on by default).

Access to `/st/v1` is controlled by the secret and the allowed hubs. For `config.json` keys see [[Config File Reference|Config-File-Reference-EN]]; for API paths see [[CLI and API Reference|CLI-and-API-Reference-EN]].

## Power state

| Value | Meaning |
|---|---|
| On | On and the service is responding. Also On while only the PC app has stopped (`PC app not responding`) |
| Sleeping / Hibernated | In sleep / hibernation |
| Shutting down | A shutdown or restart command has run and the PC is going down |
| Off | Off (no response twice in a row) |
| Waking up | WoL magic packet sent, waiting |
| Unknown | Has never answered yet |

The service sends a push **just before** shutdown or sleep, so the state changes without waiting for the poll interval, and a PC that went to sleep shows as "Sleeping", not "Off". When only the service stops, it sends the reason `app_stop`, so the power state stays and the status becomes `PC app not responding` ([above](#when-the-pc-is-off-and-when-only-the-pc-app-stops)).

## Commands for automations

| Command | Arguments |
|---|---|
| `pcRemote.execute` | `command` (wake · shut down · force shut down · restart · hibernate · sleep · lock · screen off · screen on), `mode` (`default`/`immediate`/`grace`), `minutes` (0–1440; greater than 0 schedules) |
| `pcDefer.schedule` | `minutes` — a **string** preset (`"5"`…`"4320"`), **`"0"` cancels**; `command` (shut down · restart · sleep · hibernate, optional) |
| `pcDefer.setPlanCommand` | `command` — the command a time-only schedule runs |
| Presets (`pcPreset`) | Slot `Preset 1`…`Preset 10` |
| Send a message to the PC (`pcToast`) | Text, 1–200 characters |
| Volume · mute · playback | SmartThings standard actions (`audioVolume` · `audioMute` · `mediaPlayback` · `mediaTrackControl`) |
| Keep awake | The standard switch on/off of the `Keep awake` card |

# Troubleshooting

| Symptom | What to check |
|---|---|
| **The scan finds nothing** | Follow [When discovery finds nothing](#6-when-discovery-finds-nothing) in order |
| **Rows show only "-" after a driver update** | The device has just moved to the new view. The rows fill in by themselves within about 10 minutes. You can also tap [Refresh]. If it persists, delete the device and add it again |
| **` · Update app` at the end of the status row, `Needs PC app v1.2.0` on the new rows** | The PC app is older than v1.2.0. App Settings tab → [Check for updates] ([[Auto-Update and Signing|Auto-Update-and-Signing-EN]]). Power and schedules keep working. v1.2.0 pre-releases (rc) count as v1.2.0 |
| **`Secret mismatch`** | Whether the secret in the device settings matches the secret on the PC's Settings tab. If the message says "Hub not in allow-list", the problem is **Allowed hubs** on the SmartThings tab |
| **`No response` / `The PC is off or offline`** | Whether the PC is on and the service is running (`smartthings-pc-control.exe status`). Whether the IP and port are right. The TCP 5001 firewall rule. If the IP changed, clear `PC IP 주소 (IP address)` and turn on `Follow discovery` |
| **`PC app not responding`** | The PC is on and only the PC app (service) has stopped. During an update or service restart it comes back shortly. If it persists, open the app on the PC and click [Start] on the Settings tab, or restart the service |
| **`Version mismatch` / `Requires PC app v1.1.0 or newer`** | The PC app is older than v1.1.0. If it says "Driver update required (hub)" instead, update the driver from the channel |
| **Switch on does nothing** | The WoL settings of the adapter named in the status row — [Wake-on-LAN setup](#wake-on-lan-setup). If it is the wrong network card, change it with **WoL adapter** on the SmartThings tab |
| **Picking a command only shows a notice** | The PC is turning off or on. The list opens again when the transition is over. To cancel a grace period, turn the switch on or use [Cancel schedule] in the delay list |
| **Volume, media, messages or presets say `No user signed in`** | No user is logged in on the PC (the lock screen is fine), or the audio of that user's session could not be read (no default playback device, for example). For a session without the tray app the service reads it directly, so right after login or a service restart it clears after a moment |
| **`Media control is off` / `PC notifications are off`** | The switches under PC app Settings tab → Media & notifications |
| **Track info says `Now playing is off`** | Turn on Share what is playing on the PC app's Sharing tab |
| **The running apps row says `Detection off`** | Turn on Detect running apps on the PC app's Sharing tab and save the watch list. While detection is off, the watch cells keep their last value |
| **Track info, session or running apps show `PC off` / `PC app not responding`** | This is what they show while the PC is off or the PC app has stopped. They come back when the PC answers again — [When the PC is off and when only the PC app stops](#when-the-pc-is-off-and-when-only-the-pc-app-stops) |
| **Per-app devices created by an old pre-release remain** | Only if you used a Dev channel pre-release. The driver deletes them; if it cannot, delete them in the SmartThings app |
| **The state updates slowly** | The push subscription may have failed, leaving only polling. Check `service.log` for a subscribe `400` and try a shorter poll interval |
| **The same PC shows up as two devices** | Keep the one that connected successfully after you entered the secret and delete the other. Tell which device is which PC by the **model** in the *device information* |
| **Two PCs merged into one device** | Disk-image cloning gave them the same MachineGuid — [[Multiple PCs|Multiple-PCs-EN]] |
| **None of the custom rows appear** | The driver's custom capabilities were not created in your account. Even then, the switch and refresh work |
| **Screen on does nothing** | A logged-in session is required |

Where to find the logs:

- Service: `service.log` next to the exe, or the desktop app's **Logs tab**
- Driver: `smartthings edge:drivers:logcat <driverId> --hub-address <hub IP>` (requires the SmartThings CLI)

For other problems see [[Troubleshooting and FAQ|Troubleshooting-and-FAQ-EN]].

# See also

- [[PC Remote Features|PC-Remote-Features-EN]] — media · messages · presets · watch list · keep awake · battery
- [[Multiple PCs|Multiple-PCs-EN]] — when you have two or more PCs
- [[Grace Period and Schedules|Grace-Period-and-Schedules-EN]] — how grace periods and schedules work
- In the repo: [`edge/README.md`](https://github.com/Protomothis/smartthings-pc-control/blob/main/edge/README.md) (development and packaging), [`edge/CHANGELOG.md`](https://github.com/Protomothis/smartthings-pc-control/blob/main/edge/CHANGELOG.md) (driver change history), [`docs/design/edge-driver.md`](https://github.com/Protomothis/smartthings-pc-control/blob/main/docs/design/edge-driver.md) (design contract)
