<div align="center">

# pdev-labs

**Linux and embedded developer.** Linux on Android, ESP32 firmware, and Python CLIs.

[Portfolio](https://www.pdevlabs.me) · [Docs](https://docs.pdevlabs.me) · [Email](mailto:pdev.labs@gmail.com)

</div>

---

## Linux for Android

A real Linux desktop on an Android phone through Termux: Ubuntu, Debian, Kali,
Arch, Fedora, openSUSE, Void, or Alpine. No root, no custom ROM, no PC.

```bash
# In Termux (install it from F-Droid, not the Play Store build)
pkg update -y && pkg install git -y
git clone --depth 1 --branch v1.7.1 https://github.com/pdev-labs/Linux-For-Android.git
cd Linux-For-Android && ./install_linux.sh
```

`30 releases` · `8 distributions` · `Android 5.1 to 16` · `GPL-3.0`

[Install guide](https://docs.pdevlabs.me/linux-for-android) · [Source](https://github.com/pdev-labs/Linux-For-Android)

What does not work yet is tracked in
[issues.md](https://github.com/pdev-labs/Linux-For-Android/blob/main/issues.md):
54 findings, 38 fixed, 5 deliberately deferred.

## More projects

| Project | What it does | Guide |
| --- | --- | --- |
| **[FluxMedia](https://github.com/pdev-labs/FluxMedia)** | LAN media sharing and playback. On PyPI, AUR, deb and rpm. | [Guide](https://docs.pdevlabs.me/fluxmedia) |
| **[Lazy-ESP32](https://github.com/pdev-labs/Lazy-ESP32)** | Zero-config ESP32 compile, flash over USB or OTA, partitions, serial. | [Guide](https://docs.pdevlabs.me/lazy-esp32) |
| **[NanoNAS-S3](https://github.com/pdev-labs/NanoNAS-S3)** | ESP32-S3 network storage with a Material web UI and chunked background copies. | [Guide](https://docs.pdevlabs.me/nanonas-s3) |
| **[linux-on-esp32](https://github.com/pdev-labs/linux-on-esp32)** | A NOMMU Linux environment on the ESP32-S3, with Wi-Fi and I2C. | [Guide](https://docs.pdevlabs.me/linux-on-esp32) |
| **[pocketdesk](https://github.com/pdev-labs/pocketdesk)** | Stream a Linux desktop to a phone and drive it remotely. Rust host, native Android client. | [Guide](https://docs.pdevlabs.me/pocketdesk) |

[All project guides](https://docs.pdevlabs.me) · [All repositories](https://github.com/pdev-labs?tab=repositories)

## What I work on

- **Linux on Android** — real Linux userspaces on phones and tablets through Termux and proot-distro, no root.
- **Embedded** — ESP32-S3 firmware, from network storage to an on-device Linux environment.
- **Tooling** — Python CLIs that wrap the awkward parts of a toolchain.

## Toolkit

Python · C / C++ · Bash · Kotlin · Rust · Linux (proot, systemd, Wayland) ·
ESP32-S3 · Arduino · GitHub Actions · PyPI packaging

## Contact

Fastest route is a GitHub issue on the repo in question; I reply within 48 hours.
Email works too: [pdev.labs@gmail.com](mailto:pdev.labs@gmail.com).

<sub>Building from a phone while I replace my dead laptop —
<a href="https://pdev-labs.github.io/hardware-appeal/">details</a>.</sub>
