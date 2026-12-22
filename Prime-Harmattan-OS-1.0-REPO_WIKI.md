Welcome to the Prime-Harmattan-OS-1.0 wiki!
# Prime Harmattan OS — Repository Wiki

Welcome to the official wiki for **Prime Harmattan OS 1.0**, a privacy-first Linux
distribution with a MeeGo Harmattan (N9) inspired Qt6/QML gesture shell, an offline
on-device AI assistant (Prime-1 + Prime-E), a zero-third-party-DNS firewall, and an
Android compatibility runtime.

This document is the single reference for how the repository is organized, how the
pieces fit together, and how to build, run, and extend the OS.

---

## 1. What is Prime Harmattan OS?

Prime Harmattan OS is a self-contained, offline-capable mobile/desktop operating
system built around four pillars:

| Pillar | What it delivers |
| --- | --- |
| **Privacy by default** | Local recursive DNS (Unbound), nftables egress blocking of trackers, LUKS2 disk encryption, sandboxed apps. |
| **Offline AI** | On-device GGUF models (Prime-1, Phi-4-mini, Ministral-3-3B) + Prime-E audiovisual fusion (voice + vision), no cloud calls. |
| **Harmattan UX** | Gesture-first Qt6/QML shell reproducing the MeeGo Harmattan 1.2 three-pane home, lock screen, and status drawer. |
| **Android apps** | Waydroid-based compatibility layer to run real Android APKs alongside native apps. |

---

## 2. High-level architecture

```
                +---------------------------------------------------+
                |                Prime Shell (Qt6/QML)              |
                |  main.qml + components/ + apps/ + theme/          |
                |  Home panes, LockScreen, StatusBar, PrimeAssistant |
                +------------------------+--------------------------+
                                         |  UNIX socket IPC
                +------------------------v--------------------------+
                |            System Core (POSIX C, libprime)         |
                |  primed, prime-dnsguard, prime-drivers, prime-ctl  |
                |  libs: apps, common, config, fs, ipc, net, sysinfo, tts |
                +------------------------+--------------------------+
                                         |
        +----------------+---------------+----------------+------------------+
        |                |               |                |                  |
+-------v------+ +-------v------+ +------v-------+ +------v-------+ +---------v--------+
| Prime        | | Offline TTS  | | GGUF model   | | Android      | | Buildroot rootfs |
| Firewall     | | (piper/      | | runner       | | runtime      | | + kernel config  |
| (nftables +  | |  sherpa)     | | (Prime-1/E)  | | (Waydroid)   | |                  |
|  Unbound)    | |              | |              | |              | |                  |
+--------------+ +--------------+ +--------------+ +--------------+ +------------------+
```

- The **shell** is pure UI; it talks to the **system core** over a UNIX-socket
  protocol (see `system/lib/ipc.c` and `system/include/prime/ipc.h`).
- The **system core** exposes platform state, app data, networking, and offline
  text-to-speech to the shell and CLI (`prime-ctl`).
- **Buildroot** assembles everything into a bootable rootfs (x86_64 ISO or ARM64
  phone image).

---

## 3. Repository layout

| Path | Purpose |
| --- | --- |
| `system/` | POSIX C system layer: daemons, shared libraries, headers, configs, signing keys, voice runtime. |
| `ui/` | Qt6/QML Harmattan-style shell (`main.qml`, `components/`, `apps/`, `theme/`, `bin/prime-shell`). |
| `firewall/` | Prime Firewall: nftables ruleset, Unbound config, block/allow lists, `prime-firewall` CLI. |
| `buildroot/` | Buildroot external tree: defconfigs, board files, rootfs overlay, `prime-system` package. |
| `android-runtime/` | Waydroid bootstrap, device profiles, APK conversion/installation helpers. |
| `config/` | OS identity config and per-architecture kernel config fragments. |
| `dualboot/` | Dual-boot menu (C) + `prime-dualboot` installer/init for phones. |
| `scripts/` | Build/flash/fetch/sign helpers (PowerShell + shell) and static error checks. |
| `tests/` | Verification suites (`test-system.sh`, `test-firewall.sh`, `verify-prime-os.ps1`). |
| `preview/` | Browser-based interactive mockup of the shell (`index.html` + `devserver.js`). |
| `docs/` | Setup/Android guides and this wiki. |
| `APKs/` | Bundled Android packages (Minecraft, Eliminate Slime, Rednote, WhatsApp/base). |
| `Ministral 3 3b instruct/`, `Phi-4-mini-instruct/` | Bundled offline GGUF models. |

---

## 4. System core (`system/`)

### Daemons (`system/daemons/`)
- **`primed.c`** — the platform daemon; owns the UNIX socket, dispatches IPC,
  manages app lifecycle and platform state.
- **`prime-dnsguard.c`** — enforces zero third-party DNS; pins resolution to the
  local Unbound resolver.
- **`prime-drivers.c`** — checks/loads device drivers against `etc/prime/drivers.conf`.
- **`gguf-ai-model-runner.c`** — loads and runs the offline GGUF models behind
  Prime-1 / Prime-E.
- **`prime-ctl.c`** — command-line client for the daemon (operator control).

### Libraries (`system/lib/` + `system/include/prime/`)
`apps`, `common` (logging: syslog + stderr, structured fields), `config`
(key=value files), `fs`, `ipc`, `net`, `sysinfo`, `tts`. Errors propagate via POSIX
`errno` plus structured JSON replies over IPC.

### Config (`system/etc/prime/`)
`prime.conf`, `drivers.conf`, `permissions.conf`, `sandbox.conf`, plus systemd
units, sysusers/tmpfiles/sysctl hardening (`99-prime-hardening.conf`).

### Offline voice (`system/usr/lib/prime/voice-runtime/`, `system/share/prime/voices/`)
Piper and Sherpa runtimes for `aarch64`/`x86_64`, with English (male) and Asante
Twi (female) ONNX voices.

---

## 5. Prime Shell (`ui/`)

A Qt6/QML shell reproducing the MeeGo Harmattan N9 gesture model. Gestures are
**intentionally preserved** from Harmattan 1.2.

- **`main.qml`** — root window: three-pane home, wallpaper layer, status bar,
  app launcher, lock screen, and the Prime Assistant popup. Personalization
  (accent color, wallpaper, night light, font scale, etc.) is centralized here and
  synced to Settings/Lock/Apps.
- **`components/`** — `BootAnimation`, `LockScreen`, `StatusBar`, `LauncherView`,
  `SwitcherView`, `EventsView`, `FirewallPanel`, `PrimeKeyboard`, `HarmattanIcon`,
  `ShutdownAnimation`, and **`PrimeAssistantPopup`**.
- **`apps/`** — native apps (`BrowserApp`, `SettingsApp`, `TerminalApp`,
  `VaultApp`, `ScannerApp`, `SystemMonitorApp`, `VoiceRecorderApp`,
  `DualBootApp`, `FreebuffApp`, `KeyboardApp`, `PrimeAOSApp`, `DailyApps` — which
  hosts Phone, Messaging, Mail, Calculator, Maps, Gallery, Camera, Music, Files)
  and `apps/apk/` (Android app wrappers).
- **`theme/HarmattanTheme.qml`** — colors, typography, and wallpaper palette.

### Wallpapers
Real wallpaper images live in `ui/qml/assets/wallpapers/` (`harmattan-bokeh.png`,
`midnight-ocean.png`, `aurora-night.png`, `solar-dawn.png`). `main.qml` layers the
selected image (`wallpaperSource(id)`) over a color fallback (`wallpaperColor(id)`),
and **Settings → Appearance & Theme** shows thumbnail tiles that switch the
wallpaper live.

### Prime Assistant (`PrimeAssistantPopup.qml`)
Summoned by touching and holding the green neon notch. Features:
- **Cyberface** — an animated portrait (male/English or female/Asante Twi). It plays
  a video (`cyberface-*.mp4/webm`) or animated image (`cyberface-*.webp/gif`) when
  such an asset is present; otherwise the still portrait is animated procedurally
  with breathing, blinking, gaze-follow, and a **layered, lip-synced human mouth**
  (lips + cavity + teeth + tongue + jaw drop + viseme cadence).
- **No back-glow** — the ambient colored aura/emblem behind the portrait was removed.
- **Prime-E states** — idle / listening / thinking / seeing / speaking, each with a
  distinct halo color and mood-driven facial expression.
- **Skills** — voice chat, text chat, Prime-E Vision (local camera), Wi-Fi and
  Firewall control, app launching, briefings, and language switching (EN ↔ Twi).

---

## 6. Prime Firewall (`firewall/`)

- `etc/nftables/prime-firewall.nft` — egress ruleset blocking trackers.
- `etc/unbound/unbound.conf` — local recursive resolver (zero third-party DNS).
- `lists/` — curated block lists per company (google, meta, amazon, apple,
  microsoft, bytedance), `security_threats.list`, `third_party_dns.list`, an
  `allowlist.conf`, and `build-lists.sh`.
- Modes: `strict` (default), `balanced`, `audit`, `panic`, with an operator
  approval gate. CLI: `firewall/prime-firewall`.

---

## 7. Android runtime (`android-runtime/`)

Bootstraps the Android 7–17 compatibility layer via **Waydroid** + binderfs.
- `prime-android-setup.sh`, `prime-runtime-setup.sh` — install/prepare the runtime.
- `prime-device-detect.sh` + `device-profiles/` — per-device configs (generic
  arm64 GKI, Pixel, Motorola, Infinix Smart 20).
- `prime-apk-convert`, `prime-apk-installer` — package/install APKs from `APKs/`.

> **Note:** Running bundled APKs (Minecraft, Eliminate Slime, WhatsApp, Rednote)
> requires a Linux target with the Waydroid runtime installed; it cannot run inside
> a Windows development sandbox. The `ui/qml/apps/apk/` wrappers launch these
> through the runtime on-device.

---

## 8. Build & run

| Task | Command |
| --- | --- |
| Build x86_64 ISO | `scripts/build-os.sh` (Buildroot `configs/prime_os_x86_64_defconfig`) |
| Build ARM64 Android image | `scripts/build-android.sh` |
| Compile C sources (Zig) | `scripts/compile-all.sh` |
| Fetch latest kernel | `scripts/fetch-latest-kernel.sh` |
| Fetch voices / runtimes | `scripts/fetch-voices.sh`, `scripts/fetch-voice-runtimes.sh` |
| Sign artifacts | `scripts/sign-os.sh` (keys in `system/keys/`) |
| Run in QEMU | `scripts/run-qemu.ps1` / `run-qemu.sh` |
| Flash Infinix Smart 20 | `scripts/flash-infinix-smart20.ps1` |
| Static error checks | `scripts/check-errors.sh` (`bun scripts/check-errors.mjs`) |
| Browser preview | `bun preview/devserver.js` → http://127.0.0.1:49345 |

See `docs/SETUP_AND_RUN_PRIME_HARMATTAN_OS.md` and
`docs/ANDROID_AND_INFINIX_SMART_20.md` for full walkthroughs.

---

## 9. Configuration system

Prime OS uses simple `key=value` files layered across build configs and runtime:
- `config/prime-os.conf` — OS identity, target arch, kernel channel.
- `config/kernel/*.fragment` — per-arch kernel config fragments.
- `system/etc/prime/*.conf` — runtime behavior (drivers, permissions, sandbox).
- Buildroot defconfigs select packages and rootfs composition.

---

## 10. Testing & verification

- `tests/test-system.sh` — builds and exercises the C daemons.
- `tests/test-firewall.sh` — validates firewall rule generation.
- `tests/verify-prime-os.ps1` — asserts presence/correctness of every core file.
- `scripts/check-errors.mjs` — static checks: C/header bracket balance + TODO/FIXME,
  QML brace balance, JSON validity, preview `<script>` syntax, and voice asset sizes.

---

## 11. Security & privacy model

- LUKS2 full-disk encryption; hardened sysctl (`99-prime-hardening.conf`).
- Sandboxed apps (`prime-sandbox`, `sandbox.conf`, `permissions.conf`).
- Local-only DNS + tracker egress blocking; no telemetry leaves the device.
- Offline AI: models and voices run locally; Prime-E Vision frames are never stored
  or transmitted.
- Signed artifacts with keys under `system/keys/`.

---

## 12. Contributing

1. Preserve the Harmattan 1.2 gesture model — improve, don't replace.
2. Keep the shell offline-first; no cloud dependencies in the assistant or apps.
3. Run `scripts/check-errors.sh` before committing; keep C/QML/JSON balanced.
4. Mirror any Prime Assistant / cyberface change in **both** `ui/qml/components/
   PrimeAssistantPopup.qml` and `preview/index.html` so the preview stays in sync.
5. Document new config keys and any new IPC verbs in this wiki.

---

*Generated for Prime Harmattan OS 1.0. Keep this wiki alongside the code as the
canonical map of the repository.*
