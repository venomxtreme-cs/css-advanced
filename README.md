<p align="center">
  <img src="https://cdn.akamai.steamstatic.com/steam/apps/240/logo.png" width="460" alt="Counter-Strike: Source">
</p>

<h1 align="center">CS:S Android + Steam Auth</h1>

<p align="center">
  <strong>Counter-Strike: Source for Android with an on-device Steam login companion.</strong>
</p>

<p align="center">
  <a href="https://github.com/venomxtreme-cs/css-advanced/releases/latest"><img src="https://img.shields.io/github/v/release/venomxtreme-cs/css-advanced?label=latest%20release&color=3FE6FF" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white" alt="Android 8.0+">
  <img src="https://img.shields.io/badge/ABI-arm64--v8a%20%7C%20armeabi--v7a-FF9F1C" alt="ABI arm64-v8a and armeabi-v7a">
</p>

<p align="center">
  <img src="https://cdn.akamai.steamstatic.com/steam/apps/240/library_hero.jpg" width="100%" alt="Counter-Strike: Source hero">
</p>

---

## What this is

Two Android apps for Counter-Strike: Source, published together in one release:

- **CS:S Android (VX Client)** — the game on Android with the VX launcher and
  native engine.
- **Steam Auth Companion** — on-device Steam sign-in that gives the game a live
  CS:S session ticket and your real Steam profile.

<p align="center">
  <img src="https://cdn.akamai.steamstatic.com/steam/apps/240/header.jpg" width="100%" alt="Counter-Strike: Source header">
</p>

## Download

| App | Package | APK |
| --- | --- | --- |
| **CS:S Android (VX Client)** | `com.venomxtreme.valvesource` | [`VXClient-universal.apk`](https://github.com/venomxtreme-cs/css-advanced/releases/download/latest/VXClient-universal.apk) |
| **Steam Auth Companion** | `com.venomxtreme.steamauth` | [`SteamAuthCompanion.apk`](https://github.com/venomxtreme-cs/css-advanced/releases/download/latest/SteamAuthCompanion.apk) |

Both APKs are signed and built for Android 8.0+. Open the
[latest release](https://github.com/venomxtreme-cs/css-advanced/releases/latest)
to download both apps.

## Game support and features

### CS:S Android — VX Client

- **Counter-Strike: Source on Android** — engine and launcher in one universal
  APK.
- **Offline play** — local listen server with bots, no network required.
- **Online play** — joins PC protocol-24 no-Steam servers.
- **Device support** — native libraries for `arm64-v8a` and `armeabi-v7a`.
- **Game directory picker** — detects `cstrike/gameinfo.txt` and shows
  `READY TO DEPLOY` when the files are valid.
- **Launch controls** — command-line arguments, renderer readout (`GLES 3.2`),
  release status and Steam companion status.
- **Steam identity support** — works with the Steam Auth Companion for live
  tickets and Steam profile in-game.
- **Neon VX HUD** — dark launcher with live status card, tap-to-check release
  status and deploy controls.
- **Release verification** — signed release check before the app unlocks.

### Steam Auth Companion

- **On-device Steam sign-in** — account name, password and optional Steam Guard
  code, with mobile-app confirmation supported.
- **Live CS:S session tickets** — served to the game on `127.0.0.1:27099`
  (AppID 240).
- **Live Steam profile** — avatar, persona, clan tag and SteamID64 in-game and
  in the companion header.
- **Encrypted session** — refresh token protected with Android Keystore
  AES-GCM; the password is never stored.
- **Always-on companion** — foreground notification service keeps the session
  alive, reconnects automatically and can resume after reboot.
- **Live UI** — profile header, connection status, activity log, scrollable
  layout and sign-out control.
- **Release verification** — signed release check before the service starts.

### Using both together

1. Sign in to **Steam Auth Companion** and wait for `ONLINE` / `LIVE`.
2. Open **CS:S Android** — the launcher shows **Steam companion: AUTO**.
3. Start the game, open the console and run:

   ```text
   vx_auth_mode live
   ```

4. Join a server. The game receives a fresh ticket and your real Steam profile.
   If the companion is not running, VX Client falls back to the no-Steam
   identity automatically.

---

## Install and use tutorial

### 1. Install both APKs

1. Open the [latest release](https://github.com/venomxtreme-cs/css-advanced/releases/latest)
   on your phone.
2. Download **`VXClient-universal.apk`** and **`SteamAuthCompanion.apk`**.
3. Open each file. When Android asks, allow your browser or file manager to
   install unknown apps.
4. If Play Protect shows a prompt for a sideloaded app, choose `Don't send` to
   continue the local install.
5. Keep Wi-Fi or mobile data on for the first launch so each app can verify its
   release.
6. Install **Steam Auth Companion** first if you want to play with your real
   Steam identity, then install **CS:S Android**.

### 2. Prepare Counter-Strike: Source game files

VX Client runs the engine; it does not include Valve's game assets. Use game
files from your own legally owned copy of Counter-Strike: Source.

1. Copy the game data to your phone so the folder contains `cstrike/` with
   `cstrike/gameinfo.txt` inside it. The default path is `/sdcard/srceng`
   (usually `/storage/emulated/0/srceng`).
2. Expected layout:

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

3. Allow storage permission when VX Client asks. Without it the launcher
   cannot read the game files.

### 3. First launch — CS:S Android (VX Client)

1. Open **CS:S Android** while online so it can verify its release.
2. Check **GAME DIRECTORY**:
   - Tap **SET** or edit the path to choose the folder that contains
     `cstrike/gameinfo.txt`.
   - The default is `/sdcard/srceng`.
3. Wait for **SYSTEM CHECK** to show `READY TO DEPLOY` / `Game files found`.
   `GAME PATH REQUIRED` means `cstrike/gameinfo.txt` was not found at the
   selected path.
4. Optional: edit **COMMAND LINE** arguments. The default is
   `-gameuiproportionality` for touch play. Settings save automatically.
5. Tap **DEPLOY** to start the game.
6. Offline: start a local listen server with bots from the in-game server and
   map controls.
7. Online: join a PC protocol-24 no-Steam server.
8. Optional custom no-Steam identity: put a SteamID64 or `STEAM_0:0:...` on the
   first line of `/sdcard/srceng/custom_steamid.txt`. VX Client writes it into
   `cstrike/autoexec.cfg` on launch.

### 4. First launch — Steam Auth Companion

1. Open **Steam Auth Companion** while online so it can verify its release.
2. In **STEAM SIGN-IN**, fill in:
   - **ACCOUNT NAME** — your Steam account name (not your display name),
   - **PASSWORD** — your Steam password,
   - **STEAM GUARD CODE (OPTIONAL)** — leave empty to approve in the Steam
     mobile app, or type the current code.
3. Tap **SIGN IN TO STEAM**.
4. Approve the login in your Steam mobile app, or submit the code when the
   field changes to `STEAM GUARD CODE` and the button changes to
   `SUBMIT STEAM GUARD CODE`.
5. Wait for the companion to show `ONLINE` / `LIVE` with your avatar, persona,
   clan tag and SteamID.
6. Keep the foreground notification running. Enable the boot option if you
   want the companion to resume automatically after a reboot.
7. In VX Client, start the game, open the console and run:

   ```text
   vx_auth_mode live
   ```

8. Connect to a server. The game logs:

   ```text
   [logon] live Steam ticket from 127.0.0.1:27099, N bytes
   ```

   Your Steam name, avatar and clan tag appear in-game.
9. To remove the saved session from the phone, tap **SIGN OUT** in Steam Auth.
   You will need to sign in again to mint new tickets.

---

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `CONNECTION REQUIRED` on launch | Connect to Wi-Fi or mobile data and tap `RETRY`. |
| `GAME PATH REQUIRED` / `Couldn't find game resources` | Set **GAME DIRECTORY** to the folder containing `cstrike/gameinfo.txt` (default `/sdcard/srceng`) and allow storage permission. |
| Game closes on launch | Check that the full `cstrike` asset tree and `cstrike/gameinfo.txt` exist in the selected folder. |
| Steam Auth stays on `Not signed in` | Complete sign-in and Steam Guard in the companion, then keep its notification service running. |
| Game does not use your Steam profile | Run `vx_auth_mode live` in the console and confirm the companion shows `ONLINE` / `LIVE` before connecting. |
| Server rejects the connection | VAC-secured servers are not supported by this Android client. Join a non-VAC / no-Steam server. |
| Sign-in keeps asking for a code | Check the code in the Steam mobile app, or approve the mobile confirmation prompt. |

---

## Notes and limits

- Counter-Strike: Source game assets are not included. Use your own legally
  owned game files.
- The Steam Auth Companion requires a Steam account that owns Counter-Strike:
  Source.
- VAC-secured servers cannot be joined from this Android client.
- Using a third-party client with your Steam account carries account risk under
  the Steam Subscriber Agreement.
- Not affiliated with or endorsed by Valve Corporation. Counter-Strike and
  Steam are trademarks of Valve Corporation.
