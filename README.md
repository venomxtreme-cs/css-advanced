<p align="center">
  <img src="https://cdn.akamai.steamstatic.com/steam/apps/240/logo.png" width="460" alt="Counter-Strike: Source">
</p>

<h1 align="center">CS:S Android + Steam Auth</h1>

<p align="center">
  <strong>Counter-Strike: Source for Android, rebuilt and packaged from <code>source-engine-advanced</code>, with an on-device Steam login companion.</strong>
</p>

<p align="center">
  <a href="https://github.com/venomxtreme-cs/css-advanced/releases/latest"><img src="https://img.shields.io/github/v/release/venomxtreme-cs/css-advanced?label=latest%20release&color=3FE6FF" alt="Latest release"></a>
  <a href="https://github.com/venomxtreme-cs/css-advanced/actions/workflows/vx-client.yml"><img src="https://img.shields.io/github/actions/workflow/status/venomxtreme-cs/css-advanced/vx-client.yml?label=Build%20VX%20Client" alt="Build VX Client"></a>
  <a href="https://github.com/venomxtreme-cs/css-advanced/actions/workflows/steam-auth-companion.yml"><img src="https://img.shields.io/github/actions/workflow/status/venomxtreme-cs/css-advanced/steam-auth-companion.yml?label=Build%20Steam%20Auth" alt="Build Steam Auth"></a>
  <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white" alt="Android 8.0+">
  <img src="https://img.shields.io/badge/ABI-arm64--v8a%20%7C%20armeabi--v7a-FF9F1C" alt="ABI arm64-v8a and armeabi-v7a">
</p>

<p align="center">
  <img src="https://cdn.akamai.steamstatic.com/steam/apps/240/library_hero.jpg" width="100%" alt="Counter-Strike: Source hero">
</p>

---

## What this is

This repository publishes the Android apps built from
[`venomxtreme-cs/source-engine-advanced`](https://github.com/venomxtreme-cs/source-engine-advanced):

- **CS:S Android (VX Client)** — Counter-Strike: Source engine + launcher in one
  universal Android APK. Runs a local listen server offline with bots, loads
  Metamod:Source and SourceMod on arm64, and joins PC protocol-24 no-Steam
  servers online.
- **Steam Auth Companion** — on-device Steam sign-in with Steam Guard that serves
  a live CS:S session ticket and Steam profile to the game over loopback.

Both apps live in **one release, tag `latest`**, together with their update
manifests. The build workflows in this repository compile, sign and publish both
apps; the game source stays in `source-engine-advanced`.

<p align="center">
  <img src="https://cdn.akamai.steamstatic.com/steam/apps/240/header.jpg" width="100%" alt="Counter-Strike: Source header">
</p>

## Download

| App | Package | Download | Update manifest |
| --- | --- | --- | --- |
| **CS:S Android (VX Client)** | `com.venomxtreme.valvesource` | [`VXClient-universal.apk`](https://github.com/venomxtreme-cs/css-advanced/releases/download/latest/VXClient-universal.apk) | [`launcher.json`](https://github.com/venomxtreme-cs/css-advanced/releases/download/latest/launcher.json) |
| **Steam Auth Companion** | `com.venomxtreme.steamauth` | [`SteamAuthCompanion.apk`](https://github.com/venomxtreme-cs/css-advanced/releases/download/latest/SteamAuthCompanion.apk) | [`steam-auth.json`](https://github.com/venomxtreme-cs/css-advanced/releases/download/latest/steam-auth.json) |

- **Latest release:** [github.com/venomxtreme-cs/css-advanced/releases/latest](https://github.com/venomxtreme-cs/css-advanced/releases/latest)
- **All release assets:** `VXClient-universal.apk`, `SteamAuthCompanion.apk`, `launcher.json`, `steam-auth.json`
- **Release notes:** [latest release notes](https://github.com/venomxtreme-cs/css-advanced/releases/tag/latest)

## Current builds

| App | Version | Version code | Package |
| --- | --- | --- | --- |
| **CS:S Android (VX Client)** | 1.10 | 1399 | com.venomxtreme.valvesource |
| **Steam Auth Companion** | 1.17 | 19 | com.venomxtreme.steamauth |

Verified APK size and SHA-256 values are recorded in the [latest release notes](https://github.com/venomxtreme-cs/css-advanced/releases/tag/latest) and in each app's update manifest.


## What we built

### CS:S Android — VX Client

- **Source engine + VX launcher in one signed APK** — native libraries for both
  `arm64-v8a` and `armeabi-v7a`, with no root, no `/system` writes and no
  separate engine download.
- **Offline play with a local listen server** — bots, Metamod:Source and
  SourceMod plugins on arm64 work without a network or Steam connection. The
  armv7 build is the vanilla engine (Metamod/SourceMod target arm64).
- **Online play** — joins unmodified PC protocol-24 no-Steam servers using the
  no-Steam ticket path from `source-engine-advanced`.
- **Neon VX HUD launcher** — game directory picker, command-line arguments,
  renderer readout (`GLES 3.2`), Steam companion status, game-file status card
  and launch/deploy status.
- **Tap-to-check System Update card** — the System Check row is a real action
  card with a sync badge, live status chip (`CHECKING`, `LATEST`, `OFFLINE`,
  version or download progress), chevron and ripple feedback. Tap it to re-run
  the live channel check.
- **Redesigned release gate** — hero orb, `RELEASE VERIFICATION` header,
  installed vs published version comparison, `WHAT'S NEW` release notes,
  `RELEASE INFO` (package, size, publish time, SHA-256), cyan download progress
  with percentage/bytes and full-width `EXIT` / `DOWNLOAD & INSTALL` actions.
- **Verified updates** — downloads the APK over HTTPS, checks `sizeBytes` and
  `sha256`, then hands it to the Android system installer. If install permission
  is missing, the button switches to `ALLOW INSTALLS` and resumes after the
  permission is granted.
- **Universal compatibility** — one APK for arm64 and 32-bit ARM devices.

### Steam Auth Companion

- **On-device Steam sign-in** — account name, password and optional Steam Guard
  code, with mobile-app confirmation supported.
- **Session stays on the phone** — the Steam refresh token is encrypted with an
  AES-GCM key stored in the Android Keystore. The password is never stored.
- **Foreground companion service** — keeps the Steam connection alive and can
  resume automatically after a reboot.
- **Self-healing connection** — reconnects with backoff over Steam WebSocket
  Connection Managers discovered through the Steam Directory; rejects bad
  tokens cleanly and asks for a fresh sign-in.
- **Live ticket server** — the game asks `127.0.0.1:27099` for a CS:S (AppID
  240) session ticket, which is minted fresh for each connection.
- **Live Steam profile** — the same loopback server provides SteamID64, persona,
  clan tag and avatar hash, so the game and companion show the real signed-in
  profile. The companion UI has a live header/avatar, connection status,
  activity log, scrollable layout and sign-out control.
- **Its own update gate** — reads `steam-auth.json` from the shared `latest`
  release, locks offline builds with `CONNECTION REQUIRED`, locks outdated
  builds with `UPDATE REQUIRED`, and updates through the same verified
  download + system-installer flow.

### Release gate (both apps)

Both apps verify themselves against the live manifest on every cold start and
resume:

| Situation | Result |
| --- | --- |
| No Wi-Fi and no mobile data | **CONNECTION REQUIRED** — app locked, `RETRY` only |
| Manifest newer than installed (`versionCode`, `buildStamp` for VX Client, or `minimumVersionCode`) | **UPDATE REQUIRED** — app locked until the verified update is installed |
| Manifest reachable and matching | App unlocks and launches |
| Manifest unreachable and cached state does not say outdated | Fail-open so a GitHub outage never bricks a working install |

There is no skip/bypass button. VX Client refuses to deploy to the game
activity while locked, and Steam Auth stops its ticket service while locked.

---

## Install tutorial

### 1. Install both APKs

1. On your Android phone, open the [latest release](https://github.com/venomxtreme-cs/css-advanced/releases/latest).
2. Download **`VXClient-universal.apk`** and **`SteamAuthCompanion.apk`**.
3. Open each downloaded APK. When Android asks, allow your browser or file
   manager to install unknown apps.
4. If Google Play Protect shows a prompt for the sideloaded APK, choose the
   option to continue without sending it for a security check (`Don't send`),
   then finish the install.
5. Keep an internet connection for the first launch of each app so the release
   gate can verify the build. Both apps need Android 8.0 (API 24) or newer.
6. Install **Steam Auth first** if you want to play with your real Steam
   identity, then install **VX Client**.

Updates use the same app signature, so newer builds install over older ones and
your settings and saved Steam session are preserved.

### 2. Prepare Counter-Strike: Source game files

VX Client launches the engine — it does not bundle Valve's game assets. Use
game files from your own legally owned copy of Counter-Strike: Source.

1. Copy the game data to your phone so the folder contains `cstrike/` with
   `cstrike/gameinfo.txt` inside it. The default launcher path is
   `/sdcard/srceng` (on modern Android this is usually
   `/storage/emulated/0/srceng`).
2. The layout should look like:

   ```text
   /sdcard/srceng/
     cstrike/
       gameinfo.txt
       maps/
       materials/
       models/
       sound/
       ...
   ```

3. Grant storage permission when VX Client asks on first launch. If it is
   denied, the launcher cannot read the game path and will not work.

### 3. First launch and setup — CS:S Android (VX Client)

1. Open **CS:S Android**. The update gate checks `launcher.json` from the
   `latest` release.
2. If a newer build exists, tap **DOWNLOAD & INSTALL**. Grant `ALLOW INSTALLS`
   if asked, confirm the Android system installer prompt, and reopen the app.
3. After the gate unlocks, check the launcher HUD:
   - **GAME DIRECTORY** shows the path. Tap **SET** (or edit the path) to choose
     the folder that contains `cstrike/gameinfo.txt`.
   - **SYSTEM CHECK** shows `READY TO DEPLOY` / `Game files found` when the path
     is correct, or `GAME PATH REQUIRED` when `cstrike/gameinfo.txt` is missing.
   - **SYSTEM UPDATE** card shows the live channel status. Tap it any time to
     re-check; `LATEST` means the install matches the published manifest.
4. Optional: edit **COMMAND LINE** arguments (the default is
   `-gameuiproportionality`). Settings save automatically.
5. Tap **DEPLOY** to start the engine. Offline, use the in-game server/map
   controls to start a local listen server with bots. Online, connect to a
   protocol-24 no-Steam server.
6. To use a fixed custom identity on no-Steam servers, put a SteamID64 or
   `STEAM_0:0:...` value on the first line of
   `/sdcard/srceng/custom_steamid.txt`. VX Client writes it into
   `cstrike/autoexec.cfg` on launch.

### 4. Sign in and use Steam Auth

1. Open **Steam Auth Companion**. If the gate asks for an update, run
   **DOWNLOAD & INSTALL** and confirm the system installer prompt.
2. In **STEAM SIGN-IN**, enter:
   - **ACCOUNT NAME** — your Steam account name (not your display name),
   - **PASSWORD** — your Steam password,
   - **STEAM GUARD CODE (OPTIONAL)** — leave empty if you will approve the login
     in the Steam mobile app, or type the current code.
3. Tap **SIGN IN TO STEAM**. Approve the prompt in your Steam mobile app, or
   enter/submit the Steam Guard code when the field changes to
   `STEAM GUARD CODE`. The password field is cleared once Steam accepts the
   login and the password is never saved.
4. When connected, the companion shows the live **STEAM ACCOUNT / PROFILE**
   header with your avatar, persona, clan tag, SteamID and `ONLINE` / `LIVE`
   status. Leave the foreground notification running; Android may stop the
   service if you force-stop the app. Enable the boot option to restore it
   automatically after a reboot.
5. In VX Client, make sure **Steam companion** shows `AUTO` (it is detected
   automatically). After the game starts, open the console and run:

   ```text
   vx_auth_mode live
   ```

6. Connect to a server. The game requests a ticket from `127.0.0.1:27099` and
   logs:

   ```text
   [logon] live Steam ticket from 127.0.0.1:27099, N bytes
   ```

   Your real Steam name, avatar and clan tag are used on the scoreboard/profile.
7. If the companion is not signed in or not running, VX Client falls back to
   the no-Steam/RevEmu identity so no-Steam servers keep working.
8. To remove the saved session from the phone, tap **SIGN OUT** in Steam Auth.
   You will need to sign in again to mint fresh tickets.

### 5. Updating the apps later

- Open each app and use the update gate when it shows `UPDATE REQUIRED`; or
  tap the **SYSTEM UPDATE** card in VX Client to check manually.
- The app downloads the APK from the `latest` release, verifies its size and
  SHA-256, then opens the Android system installer. Confirm the prompt to
  replace the app.
- If the launcher shows **CONNECTION REQUIRED**, enable Wi-Fi or mobile data
  and tap **RETRY** (or tap the System Update card).
- You can also download the newest APKs directly from
  [releases/latest](https://github.com/venomxtreme-cs/css-advanced/releases/latest).

---

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `CONNECTION REQUIRED` on launch | Connect to Wi-Fi or mobile data; the gate must reach GitHub to verify the build. Tap `RETRY`. |
| `UPDATE REQUIRED` keeps appearing | Tap `DOWNLOAD & INSTALL`, allow install permission if prompted (`ALLOW INSTALLS`), then confirm the Android system installer. If Play Protect interrupts, choose `Don't send` to continue the local install. |
| `GAME PATH REQUIRED` / `Couldn't find game resources` | Set **GAME DIRECTORY** to the folder containing `cstrike/gameinfo.txt` (default `/sdcard/srceng`) and grant storage permission. |
| Game closes on launch | Verify `cstrike/gameinfo.txt` and the full `cstrike` asset tree are present in the selected directory. |
| Steam Auth stays on `Not signed in` | Open Steam Auth, complete sign-in and any Steam Guard prompt, and keep its notification service alive. |
| Game connects without your Steam profile | Run `vx_auth_mode live` in the console and confirm the companion shows `ONLINE` / `LIVE` before connecting. |
| Server rejects the connection | VAC-secured servers are not supported by a native Android client. Use a no-Steam / non-VAC server. |
| Steam Auth falls back to no-Steam identity | The companion is signed out, stopped or unreachable on `127.0.0.1:27099`; sign in and relaunch the game. |

---

## How builds and releases work

This repository contains no game source. It holds the README and two GitHub
Actions workflows that build from `venomxtreme-cs/source-engine-advanced`:

| Workflow | File | What it does |
| --- | --- | --- |
| **Build VX Client** | `.github/workflows/vx-client.yml` | Builds engine libraries for arm64-v8a and armeabi-v7a, clones the launcher, overlays the built engine + touch assets, builds and signs `VXClient-universal.apk`. |
| **Build Steam Auth Companion** | `.github/workflows/steam-auth-companion.yml` | Builds and signs `SteamAuthCompanion.apk` from the companion project. |

Each workflow publishes to the **same single release**:

- Release tag: **`latest`**
- Title: `CS:S Android + Steam Auth - Latest Release`
- Assets: `VXClient-universal.apk`, `SteamAuthCompanion.apk`, `launcher.json`, `steam-auth.json`
- The launcher workflow only replaces `VXClient-universal.apk` + `launcher.json`.
- The companion workflow only replaces `SteamAuthCompanion.apk` + `steam-auth.json`.
- Per-build releases and private release copies are no longer created.

Run a build from **Actions → Build VX Client → Run workflow** or
**Actions → Build Steam Auth Companion → Run workflow** on `main`.

### Update manifest URLs

```text
https://github.com/venomxtreme-cs/css-advanced/releases/download/latest/launcher.json
https://github.com/venomxtreme-cs/css-advanced/releases/download/latest/steam-auth.json
```

### Versioning

- **VX Client:** `versionCode` is the date-based build number from
  `app/build.gradle`; `buildStamp` changes on every build (even same-day
  rebuilds). `versionName` is the display version (`1.10` in this release).
- **Steam Auth:** `ApplicationVersion` is the integer version code (`19`) and
  `ApplicationDisplayVersion` is the display version (`1.17`) in
  `companion/SteamAuthCompanion.csproj`. The UI and user-agent strings are kept
  in sync.

### Release source

- Source code: [`venomxtreme-cs/source-engine-advanced`](https://github.com/venomxtreme-cs/source-engine-advanced)
- Public builds + releases: [`venomxtreme-cs/css-advanced`](https://github.com/venomxtreme-cs/css-advanced)

---

## Notes and limits

- Requires a Steam account that owns Counter-Strike: Source for the Steam Auth
  companion to mint tickets.
- VAC-secured servers cannot be joined from this native Android client (no VAC
  module); use non-VAC / no-Steam servers.
- Using a third-party client with your Steam account carries account risk under
  the Steam Subscriber Agreement.
- Counter-Strike: Source game assets are not included; use your own legally
  owned game files.
- This project is not affiliated with or endorsed by Valve Corporation.
  Counter-Strike and Steam are trademarks of Valve Corporation.
