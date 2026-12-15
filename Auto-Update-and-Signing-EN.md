> [한국어](자동-업데이트와-서명) · **English**

> This page covers the Windows app. Linux servers are updated with `sudo smartthings-pc-control update`. It checks the signature (`update-linux.json`) and SHA-256 the same way, then installs and restarts the service ([[Install on Linux|Linux-Install-EN]]).

The desktop app checks GitHub Releases for new versions, and a single **[Update now]** handles download → verification → UAC approval → service stop → exe replacement → service restart → app relaunch. Automatic installation proceeds only when the release's **ed25519-signed manifest** verifies against the public key built into the app; otherwise the app only opens the release page.

The SmartThings Edge driver is separate: the hub updates it automatically through the channel. If the driver gets ahead of the PC app, `Update app` is appended to the device's status row — when that happens, update the PC app as described on this page.

## 1. When updates are checked

| Who | When | Result |
|---|---|---|
| App (`Check for updates on startup`, on by default) | At app startup | The update dialog if the window is visible; a tray notification if the app started in the tray |
| App | Every 24 hours after that | Tray notification (once per version) |
| App | Settings tab → App → **[Check for updates]** | Dialog / "You are on the latest version (v1.2.0)." / "Update check failed: …" |
| Service | 10 minutes after start, then every 24 hours | Telegram "Update available" notification (once per version) |

- The check looks only at Windows app releases (`vX.Y.Z`). Edge driver releases in the same repository (`edge-v…`) are ignored.
- A PC running a pre-release (`-rc`) treats the final release with the same number as a new version.
- A `dev` version built directly without a tag does not check automatically.

## 2. The update process

The **"Update Available"** dialog shows **[Update now]** for a release that passed verification, and otherwise **[Open download page]** with the reason.

When you click [Update now], the app does the following.

1. Downloads `update.json` and `update.json.sig` and **verifies the signature**. It does not read the contents until the signature checks out.
2. Checks that the manifest's `version` is **exactly the same** as the release tag.
3. If `min_version` is set, checks that the current version is at least that.
4. Downloads the exe for this architecture (`amd64`) to `%LOCALAPPDATA%\SmartThings PC Control\update\` and checks its SHA-256 and size.
5. After UAC approval, an elevated helper **copies the three files into an admin-only folder (`update\` in the install folder) and checks the signature and hash again**. This is because files in the user's folder could be swapped by another process in the meantime.
6. Waits for the app to exit → stops the service → renames the existing exe to `.old` → copies the verified copy into place → starts the service → relaunches the app with user rights.
7. If the copy fails, it restores `.old` and starts the service again.

The service cleans up `.old` and leftover temporary files the next time it starts. When it starts with the new version, the service sends an "Updated" notification.

> Right after updating from v1.1.x to v1.2.0, the old tray that was still running may show **a login window once**. Exit that tray and launch the app again, and the new version's tray comes up. When updating from v1.1.x, the replacement step is done by the old version's update helper, so that one record still goes to `gui.log` next to the exe, as before.

## 3. What happens on failure

| Dialog text | Cause | Result |
|---|---|---|
| "This release has no signed update manifest…" | The release has no `update.json`/`.sig` | [Open download page] |
| "The update manifest's signature is invalid…" | Signature mismatch, corruption, `version` ≠ tag, or a signing key change | [Open download page] |
| "This version cannot update directly. Please update to … or later first." | `min_version` restriction | [Open download page] |
| "This release has no auto-update exe…" | No asset for this architecture | [Open download page] |
| "Update check failed: …" | Network | [Open download page] |
| "The downloaded file's hash does not match the manifest…" | File corrupted or tampered with | File deleted, the app keeps running |
| "Update failed: …" | UAC declined, re-verification failed, error in the replacement step | The installed exe is unchanged or rolled back to the previous exe, and the app relaunches |

A release with a changed signing key shows as "signature is invalid" in the previous app version. In that case, replace it manually once, and automatic updates work again from then on.

## 4. gui.log

The replacement step is logged with the `[update]` prefix to `%LOCALAPPDATA%\SmartThings PC Control\gui.log` (or `%TEMP%\smartthings-pc-control-gui.log` if that cannot be written). The file is cleared when it exceeds 1 MB. Up to v1.1.x it was next to the exe.

```
[update] update-apply start: new=…\AppData\Local\SmartThings PC Control\update\… target=…\smartthings-pc-control.exe waitPid=4321
[update] copied staged files into C:\Program Files\SmartThings PC Control\update
[update] verified … against the signed manifest v1.2.1
[update] GUI pid 4321 exited
[update] stopping service RemoteShutdownService
[update] service stopped
[update] renamed smartthings-pc-control.exe -> smartthings-pc-control.exe.old
[update] copied new exe into place
[update] service started
[update] update-apply done
[update] relaunched GUI with the desktop user's token
```

(Each line is prefixed with a timestamp.)

## 5. Manual replacement

1. Download the new `smartthings-pc-control.exe` from [Releases](https://github.com/Protomothis/smartthings-pc-control/releases).
2. Exit the tray app and run `sc stop RemoteShutdownService` in an administrator terminal. (Do **not uninstall** the service.)
3. Overwrite the existing exe with the same path and name. The install folder is admin-only, so you need **administrator rights**.
4. Run `sc start RemoteShutdownService` and launch the app again. `config.json` is used as is.

To verify the downloaded files yourself, clone the repository and run `go run ./internal/tools/signmanifest verify update.json update.json.sig`, then compare the exe's SHA-256 with the value in `update.json`.

## 6. Signing key

The signing key (ed25519 seed) exists only in a GitHub Actions secret and an offline backup; the public key is built into the app. The release workflow signs the manifest and then verifies it again against the built-in public key, so a release that does not verify is never published. For key management and rotation see `docs/design/update-signing.md` in the repository; for the build flow see [[Architecture|Architecture-EN]].
