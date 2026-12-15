> [한국어](Linux-설치) · **English**

How to install PC Control on a headless Linux server (Proxmox host, home server, NAS and so on) and connect it to SmartThings. The Linux client exists from **v1.3.0**. For a Windows PC, see [[Install on Windows|Windows-Install-EN]].

## What it does

- Power off and restart, a grace period (5 minutes by default) with cancel, schedules
- Wake-on-LAN, status (on, off, uptime)
- Telegram notifications and commands, a browser WebUI
- Suspend and hibernate only where the OS supports them
- On a Linux PC with a desktop session, also lock and keep awake

Desktop features such as the tray app, volume and media, on-screen messages, presets and app detection are not there. The SmartThings app shows a server screen with just these features.

## What you need

- Linux with systemd, amd64 or arm64 (.deb for Debian, Ubuntu and Proxmox VE; tar.gz for the rest)
- root (`sudo`)
- A SmartThings hub that runs Edge drivers. The hub and the server must be on the **same subnet**

## 1. Install

One line (downloads the newest stable release, checks its SHA-256, installs the .deb on Debian-family systems and the tar.gz elsewhere):

```sh
curl -fsSL https://raw.githubusercontent.com/Protomothis/smartthings-pc-control/main/packaging/linux/get.sh | sudo sh
```

For a given version: `... | sudo sh -s -- --version v1.3.0`. Running it again upgrades in place.

To install by hand, download from [Releases](https://github.com/Protomothis/smartthings-pc-control/releases/latest).

```sh
# .deb (amd64, arm64)
wget https://github.com/Protomothis/smartthings-pc-control/releases/latest/download/smartthings-pc-control_linux_amd64.deb
sudo apt install ./smartthings-pc-control_linux_amd64.deb

# tar.gz
tar -xzf smartthings-pc-control_linux_amd64.tar.gz
cd smartthings-pc-control_*/ && sudo ./install.sh
```

Installing enables and starts the systemd service `smartthings-pc-control`, which also starts at every boot. The service runs as root (to run it as a dedicated user, use `sudo ./install.sh --user stpc` from the tar.gz; needs polkit 0.106 or later).

> [!NOTE]
> **Prerelease**: until v1.3.0 is final there are only release candidates (rc). Install one with `--version v1.3.0-rcN` (`N` is the newest rc on [Releases](https://github.com/Protomothis/smartthings-pc-control/releases)); if it is already installed, upgrade with `sudo smartthings-pc-control update --pre`.

## 2. Set a secret

```sh
sudo smartthings-pc-control setup
```

It asks for the secret (Enter generates one), whether to open the WebUI to the LAN, Telegram, and whether to send usage (CPU, GPU, power). Scripts can pass flags instead.

```sh
sudo smartthings-pc-control setup --generate-secret        # random secret, printed once
sudo smartthings-pc-control setup --secret '<secret>'
sudo smartthings-pc-control setup --telemetry on            # usage card (off by default)
sudo smartthings-pc-control setup --telegram-token '<token>' --telegram-chat-id '<chat id>'   # add --telegram-control to accept commands
sudo smartthings-pc-control setup --remote-webui            # open the WebUI to the LAN as well
```

Apply the saved settings with `sudo systemctl restart smartthings-pc-control`. Without a secret the service runs but keeps the hub API closed (open without a secret, anyone on the LAN could shut the server down).

Once a secret is set the WebUI is at `http://127.0.0.1:5002` (sign in with the secret). With `--remote-webui` it is also reachable from the LAN at `http://<server address>:5002`.

## 3. Add the device in SmartThings

1. Open the channel invite and press **[Enroll]**, then pick your hub: <https://bestow-regional.api.smartthings.com/invite/Kr2zNWYgpp2A> (channel **Protomothis**)
2. **[Install]** the **SmartThings PC Control** driver from the channel.
3. With the server on, open the SmartThings app → **[+] → Add device → Scan nearby**.
4. Enter the **secret** from step 2 in the new device's **settings**.

The driver's texts are Korean by default: set the device setting `문구 언어 (Language)` to English if you prefer.

## 4. Check that it works

```sh
smartthings-pc-control status
```

`Daemon: answering` means the service responds; it also shows the secret, WebUI and Telegram settings and the Wake-on-LAN state (use `sudo` to see all settings). When the device shows as on in the SmartThings app, you are done.

### Wake-on-LAN

It has to be on in both the BIOS and the network card.

- **BIOS**: turn on Wake on LAN (or Power On by PCIe) and turn off ErP.
- **Network card**: `sudo ethtool -s <nic> wol g`. Many drivers reset it at boot, so keep it in the network configuration. For example, with ifupdown (Proxmox included), in that NIC's `iface` stanza in `/etc/network/interfaces`:
  ```
  post-up /usr/sbin/ethtool -s <nic> wol g
  ```
  On Proxmox this is the physical NIC behind `vmbr0`, not `vmbr0` itself. With systemd-networkd use `WakeOnLan=magic` in a `.link` file; with NetworkManager, the connection's Wake-on-LAN setting.

When the `WoL:` line of `smartthings-pc-control status` says `ready`, it is set up. `state unknown` means ethtool is missing or may not read the setting (`apt install ethtool`; a `--user` install cannot read it, so it always shows unknown).

### Proxmox host tips

- Powering off from the app lets Proxmox shut the guests down itself.
- Block sleep so nobody suspends the hypervisor by mistake.
  ```sh
  sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
  ```
- If the Proxmox firewall is on, open the ports below.

## Update

```sh
sudo smartthings-pc-control update            # verify the signature, install the newest stable release, restart
smartthings-pc-control update --check         # only check
sudo smartthings-pc-control update --pre      # include release candidates
sudo smartthings-pc-control update --version v1.3.0   # that version (--force: reinstall the same or an older one)
```

A newer release also shows in `status` and, on distributions with update-motd, at SSH login. Re-running the one-line installer works too.

## Uninstall

```sh
sudo apt remove smartthings-pc-control    # .deb (apt purge also deletes config and state)
sudo ./uninstall.sh                       # tar.gz, from the extracted folder (--purge also deletes config and state)
```

The config is `/etc/smartthings-pc-control/config.json` and the state is in `/var/lib/smartthings-pc-control/`. Also delete the device in the SmartThings app.

## Troubleshooting

| Symptom | Check |
|---|---|
| The server does not show up in Scan nearby | It is on the hub's subnet and multicast (`239.255.255.250`) is not blocked in between. If a firewall is on, open **TCP 5001** and **UDP 1900** to the LAN (the installers do not touch the firewall) |
| `status` says `hub API off until a secret is set` | Set a secret with `sudo smartthings-pc-control setup` and restart the service |
| `status` says `not answering` | `systemctl status smartthings-pc-control`, `journalctl -u smartthings-pc-control -b` |
| The device says `Secret mismatch` | The secret in the device settings matches the one from `setup` |
| WoL does not wake the server | The `WoL:` line of `status`, the BIOS settings, and whether `ethtool <nic>` still shows `Wake-on: g` after a reboot |
| The WebUI does not open from the LAN | `setup --remote-webui`, restart the service, TCP 5002 in the firewall |

Logs: `journalctl -u smartthings-pc-control -f`. More cases: [[Troubleshooting and FAQ|Troubleshooting-and-FAQ-EN]].
