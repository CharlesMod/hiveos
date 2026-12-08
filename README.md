# HiveOS

Prebuilt alpha installers, standalone `hive` binaries, and the Android companion app for **HiveOS**.

> **Invite code required:** First-time graphical setup requires an Ed25519-signed `HIVE-...` invite code.

## Download (`v0.3.0-alpha.6`)

Grab the latest builds from [**Releases (`v0.3.0-alpha.6`)**](https://github.com/CharlesMod/hiveos/releases/tag/v0.3.0-alpha.6) or directly below:

- **macOS (Apple Silicon):** [`hiveos-install-darwin-arm64`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.6/hiveos-install-darwin-arm64)
- **macOS (Intel):** [`hiveos-install-darwin-amd64`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.6/hiveos-install-darwin-amd64)
- **Windows (x86_64):** [`hiveos-install-windows-amd64.exe`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.6/hiveos-install-windows-amd64.exe)
- **Linux (x86_64):** [`hiveos-install-linux-amd64`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.6/hiveos-install-linux-amd64)
- **Linux (ARM64 / Raspberry Pi):** [`hiveos-install-linux-arm64`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.6/hiveos-install-linux-arm64)
- **Android Companion App (Android 12+):** [`hiveos-0.3.0-alpha.6-android.apk`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.6/hiveos-0.3.0-alpha.6-android.apk)

Checksums: [`SHA256SUMS.txt`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.6/SHA256SUMS.txt)

## Opening unsigned alpha builds

See [`OPEN.txt`](OPEN.txt) for full platform notes.

- **macOS:** `chmod +x hiveos-install-darwin-arm64 && ./hiveos-install-darwin-arm64` (if blocked by Gatekeeper, approve under **System Settings → Privacy & Security → Open Anyway**).
- **Windows:** Double-click `hiveos-install-windows-amd64.exe` → **More info** → **Run anyway**.
- **Linux:** `chmod +x hiveos-install-linux-amd64 && ./hiveos-install-linux-amd64`.
- **Android:** Download `hiveos-0.3.0-alpha.6-android.apk` onto your phone and install it (upgrades in place; includes an **Update app** button in Settings).
- **Google Mail / Calendar:** On first sign-in, click **Advanced → Go to HiveOS (unsafe)** on Google's unverified-app prompt (or choose **later** during setup—nothing else requires Google).

## Automatic GPU Yielding for Games

HiveOS enables instant game GPU yielding by default: as soon as a game launches (Steam, Lutris, Proton/umu, or any new app opening the GPU), the local LLM releases VRAM in under a second without waiting to dump KV cache, and restores automatically after the game exits. You can also control it manually with `hive gpu yield` / `hive gpu yield -status` / `hive gpu yield -release`.

## Terminal with Hermes

After installing, run `hive term` to talk to your Hive in a terminal. If you have [Hermes](https://github.com/NousResearch/hermes-agent) installed, `hive term` automatically sets up the HiveOS plugin, Messenger skin, and local gateway (or run `hive hermes setup` / `hive hermes status` anytime). Without Hermes, `hive term` opens the built-in terminal directly.
