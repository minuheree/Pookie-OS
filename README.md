<p align="center"><img src="assets/banner.svg" alt="Pookie OS — Fast. Friendly. Yours." width="100%"></p>

<p align="center">
  <a href="https://github.com/minuheree/Pookie-OS/releases"><img alt="Version 1.0.1" src="https://img.shields.io/badge/version-1.0.1-ff69b4?style=for-the-badge"></a>
  <img alt="Platform x86_64" src="https://img.shields.io/badge/platform-x86__64-4dabf7?style=for-the-badge">
  <img alt="UEFI and Legacy" src="https://img.shields.io/badge/boot-UEFI_%2B_Legacy-51cf66?style=for-the-badge">
  <img alt="Online updates" src="https://img.shields.io/badge/updates-online-9775fa?style=for-the-badge">
  <img alt="No ads" src="https://img.shields.io/badge/ads-none-868e96?style=for-the-badge">
</p>

<p align="center">
  <a href="docs/INSTALL.md"><img alt="Install guide" src="https://img.shields.io/badge/📥_Install-guide-ff8fab?style=flat-square"></a>
  <a href="docs/FAQ.md"><img alt="FAQ" src="https://img.shields.io/badge/❓_FAQ-answers-74c0fc?style=flat-square"></a>
  <a href="ROADMAP.md"><img alt="Roadmap" src="https://img.shields.io/badge/🗺️_Roadmap-future-b197fc?style=flat-square"></a>
  <a href="docs/UPDATE.md"><img alt="Updates" src="https://img.shields.io/badge/🔄_Updates-online-63e6be?style=flat-square"></a>
  <a href="docs/SUPPORT.md"><img alt="Support" src="https://img.shields.io/badge/💬_Support-help-ffd43b?style=flat-square"></a>
  <a href="CHANGELOG.md"><img alt="Changelog" src="https://img.shields.io/badge/📝_Changelog-history-ffa8a8?style=flat-square"></a>
</p>

> ### ✨ A friendly desktop, made to feel like home
> **Pookie OS** by **PookieSoft** — led by CEO **Mohammad Minhaj Howlader** — is simple for new users, smooth on medium PCs, and beautiful every day: clean top bar, centered Dock, rounded windows, and the Pookie cat mascot. 🐾

<p align="center"><img src="assets/kawaii-badges.svg" alt="Kawaii UI, meow sound, smooth Dock, no ads" width="88%"></p>

<p align="center"><img src="assets/anime-mascot.svg" alt="Pookie-chan — original anime-style cat mascot of Pookie OS" width="340"></p>
<p align="center"><sub>🌸 Meet <b>Pookie-chan</b> — our original anime-style cat mascot, drawn for Pookie OS. Sakura, sparkles and a soft meow included. 🐾</sub></p>

<p align="center"><img src="screenshots/desktop.svg" alt="Pookie OS desktop — real screenshot" width="92%"></p>
<p align="center"><sub>📸 Real Pookie OS desktop — captured from the OS itself, not an illustration.</sub></p>

<p align="center"><img src="assets/sakura-divider.svg" alt="" width="100%"></p>

## 🖼️ Gallery

| 🏠 Desktop | 👋 Welcome |
|:---:|:---:|
| <img src="screenshots/desktop.svg" alt="Desktop" width="100%"> | <img src="screenshots/welcome.svg" alt="Welcome" width="100%"> |
| **💻 This PC** | **⚙️ Settings** |
| <img src="screenshots/this-pc.svg" alt="This PC" width="100%"> | <img src="screenshots/settings.svg" alt="Settings" width="100%"> |
| **📷 Camera** | **🛍️ Pookie Store** |
| <img src="screenshots/camera.svg" alt="Camera" width="100%"> | <img src="screenshots/store.svg" alt="Pookie Store" width="100%"> |

<p align="center"><img src="assets/sakura-divider.svg" alt="" width="100%"></p>

## 🌸 Highlights

| | Feature | What you get |
|:---:|---|---|
| 🚀 | **Installer first** | Boot straight into setup → User Policy → choose disk → install → restart |
| 💾 | **UEFI + Legacy** | Boots on new and older PCs, with automatic disk detection |
| 🔑 | **No password at first** | Create your account now, set a password later in Settings |
| ⚙️ | **Simple Settings** | Sidebar categories, search, on/off switches and sliders |
| 📶 | **Wi-Fi & Bluetooth** | Click the icon, pick a network or device, connect |
| 🎛️ | **Quick Settings** | Wi-Fi, Bluetooth, volume and brightness in one panel |
| 💻 | **This PC** | RAM, storage, processor, graphics and device information |
| 🛍️ | **Pookie Store** | Apps and learning packs in one place |
| 🔄 | **Pookie Update** | Online updates — no new ISO download needed |
| 📷 | **Camera + filters** | Pookie filters, screenshot, recording, voice recorder, PDF tools |
| 🇧🇩 | **Bangla typing** | Built in, with a clean English interface |
| 🐱 | **Meow sound** | Soft meow notification by default — change it any time |
| 🚫 | **No ads** | No ads, no forced restarts. Ever. |

<p align="center"><img src="assets/sakura-divider.svg" alt="" width="100%"></p>

## 🧩 System requirements

| Component | Minimum | Recommended |
|---|:---:|:---:|
| 🖥️ CPU | 64-bit | Dual / quad-core |
| 🧠 RAM | 2 GB | 4–8 GB |
| 💽 Storage | 20 GB | SSD |
| 🔌 Firmware | UEFI or Legacy BIOS | UEFI |
| 🔑 USB drive | 8 GB | 8 GB+ |

<p align="center"><img src="assets/sakura-divider.svg" alt="" width="100%"></p>

## 📥 Download & install

1. Download **`PookieOS-v1.0.iso`** (1.99 GB, single file) from **[Releases](https://github.com/minuheree/Pookie-OS/releases)**.
2. Write it to an 8 GB+ USB drive (Rufus or balenaEtcher).
3. Boot from USB — the installer opens directly, no live desktop first.
4. Choose language and keyboard, tick **I agree** on the User Policy, then choose your disk.

> [!WARNING]
> Installing **erases the selected disk**. Back up your files first.

<details>
<summary><b>🔐 Verify your download (SHA256)</b></summary>

```text
ae476d6f39900d54fd638b076d2b2967e5960f1cb29015a08df69da96d4221e6  PookieOS-v1.0.iso
```

</details>

📖 Full guide: **[docs/INSTALL.md](docs/INSTALL.md)**

## 🔄 Updates

Installed systems update online — no new ISO needed:

```bash
pookie-update check     # see if an update is available
pookie-update install   # download, verify checksum, install
```

Or use **Settings → Pookie Update → Check for updates**. Your PC never restarts without your permission. Details: [docs/UPDATE.md](docs/UPDATE.md)

## 🌐 Follow PookieSoft

| Platform | Link |
|---|---|
| 📘 Facebook (MH Technology) | [facebook.com/61595456624863](https://www.facebook.com/61595456624863) |
| 📸 Instagram | [@minuhereee](https://instagram.com/minuhereee) |
| 🎵 TikTok | [@minucandoit](https://tiktok.com/@minucandoit) |
| ✈️ Telegram | Coming soon |

## 💬 Support

| Need | Where |
|---|---|
| 🐛 Bug or feature idea | [Open an issue](https://github.com/minuheree/Pookie-OS/issues) |
| 🛠️ Help inside the OS | **Settings → About → Contact IT Support** |
| ❓ Common questions | [docs/FAQ.md](docs/FAQ.md) |

Please include your PC model, RAM, and a photo/screenshot of any error.

<p align="center"><img src="assets/sakura-divider.svg" alt="" width="100%"></p>

## 🏢 Project

| | |
|---|---|
| **Company** | PookieSoft |
| **CEO** | Mohammad Minhaj Howlader |
| **Update channel** | stable |
| **Repository** | https://github.com/minuheree/Pookie-OS |

<p align="center"><img src="assets/logo.svg" alt="Pookie" width="110"></p>
<p align="center"><b>Made with 💗 by PookieSoft</b><br><sub>Fast. Friendly. Yours. 🐾</sub></p>
