# Pookie OS — FAQ

<p align="center"><img src="../assets/logo.svg" alt="Pookie OS logo" width="110"></p>

## What is Pookie OS?

Pookie OS is a friendly desktop operating system by **PookieSoft**, led by CEO **Mohammad Minhaj Howlader**. It is made to be simple for new users, smooth on medium PCs, and beautiful to use every day.

## What PC do I need?

| | Minimum | Recommended |
|---|---|---|
| CPU | 64-bit | Dual / quad-core |
| RAM | 2 GB | 4–8 GB |
| Storage | 20 GB | SSD |
| Firmware | UEFI or Legacy BIOS | UEFI |
| USB | 8 GB pendrive | 8 GB+ |

## How do I install it?

1. Download `PookieOS-v1.0.iso` from the [Releases](https://github.com/minuheree/Pookie-OS/releases) page.
2. Write it to an 8 GB+ USB drive (for example with Rufus or balenaEtcher).
3. Boot from the USB drive — the installer opens directly.
4. Choose language and keyboard, tick **I agree** on the User Policy, then choose your disk.

> **Warning:** Installing erases the selected disk. Back up your files first.

Full guide: [INSTALL.md](INSTALL.md)

## Is there a live mode?

No. Pookie OS boots straight into the installer, so setup is simple and clear: install first, then restart into your new desktop.

## Do I need a password?

Not at first. Create your account during setup and start using the desktop right away. You can set a password later in **Settings → Accounts**.

## Does it support UEFI and Legacy BIOS?

Yes, both. The installer detects your disk automatically on either firmware type.

## How do updates work?

Installed systems update online — no new ISO needed:

- **Settings → Pookie Update → Check for updates**, or
- run `pookie-update check` / `pookie-update install`

Updates are verified with checksums before installing, and your PC never restarts without your permission. Details: [UPDATE.md](UPDATE.md)

## Can I run Windows programs?

Many small Windows programs can run through the built-in compatibility layer by double-clicking the `.exe` file. Games with anti-cheat, device drivers, antivirus software, and heavy or very new programs may not work. Windows drivers (`.exe`) do not install — Pookie OS detects hardware and offers drivers itself.

## Is Microsoft Office included?

No office suite is bundled. You can install your own licensed copy, and documents such as `.docx` and `.xlsx` are supported. Complex formatting may shift in some files.

## Can I type in Bangla?

Yes. Bangla typing is built in, and the interface itself is in English.

## Are there ads?

No ads, no sponsored suggestions, and no forced restarts.

## What is the notification sound?

A soft **meow** by default. You can change it to a bell or turn it off in Settings.

## Where do I get help?

- Open an [issue](https://github.com/minuheree/Pookie-OS/issues) for bugs and feature requests.
- In the OS: **Settings → About → Contact IT Support**.
- Please include your PC model, RAM, and a photo/screenshot of any error.

See also: [SUPPORT.md](SUPPORT.md) · [ROADMAP.md](../ROADMAP.md) · [CHANGELOG.md](../CHANGELOG.md)
