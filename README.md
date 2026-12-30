<p align="center"><img src="assets/header.svg" alt="Pookie OS — Fast. Friendly. Yours." width="100%"></p>

<p align="center"><sub>Version 1.0 &nbsp;·&nbsp; UEFI + Legacy BIOS &nbsp;·&nbsp; Online updates &nbsp;·&nbsp; No ads</sub></p>

Pookie OS is a small desktop operating system I'm building under PookieSoft. The idea is simple: a clean desktop that feels friendly, runs fine on a normal laptop, and doesn't fight with the user. No ads, no forced restarts, no confusing settings pages.

It's still early (version 1.0), so expect rough edges. I'm testing it on my own laptop and fixing things as I find them.

<p align="center"><img src="screenshots/desktop.svg" alt="Pookie OS desktop" width="85%"></p>

## What's in it

- Installer that opens directly when you boot from USB — no live desktop first
- Works on both UEFI and older Legacy BIOS machines
- No password needed during setup. You can set one later from Settings
- Simple Settings app with search, on/off switches and sliders
- Wi-Fi and Bluetooth from the top bar, plus a Quick Settings panel
- This PC page showing RAM, storage, processor and graphics info
- Pookie Store for apps, and online updates so you don't need to download a new ISO every time
- Camera app with a few filters, screenshot and screen recording tools
- Bangla typing built in (the interface itself is in English)
- A soft meow as the default notification sound — you can change or turn it off

| Welcome | Settings |
|---|---|
| <img src="screenshots/welcome.svg" alt="Welcome screen" width="100%"> | <img src="screenshots/settings.svg" alt="Settings" width="100%"> |
| This PC | Camera |
| <img src="screenshots/this-pc.svg" alt="This PC" width="100%"> | <img src="screenshots/camera.svg" alt="Camera" width="100%"> |

## System requirements

- 64-bit CPU
- 2 GB RAM minimum, 4–8 GB recommended
- 20 GB storage (SSD feels much better)
- UEFI or Legacy BIOS
- 8 GB USB drive for installation

## Installing

1. Download `PookieOS-v1.0.iso` (about 1.99 GB) from the [Releases](https://github.com/minuheree/Pookie-OS/releases) page.
2. Write it to a USB drive with Rufus or balenaEtcher.
3. Boot from the USB. The installer should open on its own.
4. Pick language and keyboard, agree to the User Policy, then choose the disk.

**Careful:** installing erases the disk you select. Back up anything important first.

SHA256 of the current ISO, if you want to verify your download:

```text
ae476d6f39900d54fd638b076d2b2967e5960f1cb29015a08df69da96d4221e6  PookieOS-v1.0.iso
```

More detail in [docs/INSTALL.md](docs/INSTALL.md).

## Updates

Once installed, updates come online. Either use **Settings → Pookie Update**, or run:

```bash
pookie-update check
pookie-update install
```

It verifies the download before installing and never restarts your PC without asking. See [docs/UPDATE.md](docs/UPDATE.md).

## Known issues

- Some hardware (especially newer Wi-Fi cards) may not be detected yet. If yours isn't, open an issue with your laptop model.
- A few Windows programs run through Wine, many don't. It's not a full Windows replacement.
- Microsoft Office isn't bundled. You can try installing your own licensed copy, but compatibility varies.

<p align="center"><img src="assets/paw-divider.svg" alt="" width="70%"></p>

## Links

- [Install guide](docs/INSTALL.md) · [FAQ](docs/FAQ.md) · [Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md)
- <img src="assets/social/facebook.svg" width="16" height="16" alt="Facebook"> Facebook: [@minuhereee](https://www.facebook.com/minuhereee)
- <img src="assets/social/instagram.svg" width="16" height="16" alt="Instagram"> Instagram: [@minuhereee](https://instagram.com/minuhereee)
- <img src="assets/social/tiktok.svg" width="16" height="16" alt="TikTok"> TikTok: [@minucandoit](https://tiktok.com/@minucandoit)
- <img src="assets/social/telegram.svg" width="16" height="16" alt="Telegram"> Telegram: [@minuhereee](https://t.me/minuhereee)

## Support

Found a bug or have an idea? [Open an issue](https://github.com/minuheree/Pookie-OS/issues) — your PC model, RAM and a photo of the error help a lot. Inside the OS there's also **Settings → About → Contact IT Support**.

---

PookieSoft — Mohammad Minhaj Howlader

<p align="center"><img src="assets/anime-mascot.svg" alt="Pookie-chan, the Pookie OS mascot" width="180"></p>
<p align="center"><sub>Pookie-chan, our mascot.</sub></p>
