# NanoOS Linux

**An Arch-based Linux that's tuned the day you install it:** NanoOS kernels built for your CPU, every game launcher in one library, signed updates and Secure Boot that just work.

🌐 Website and wiki: [nanoosproject.org](https://nanoosproject.org)

---

## What is NanoOS?

NanoOS is a Linux operating system built on Arch Linux. Arch gives you the newest software and a rolling update model; NanoOS adds everything that normally takes hours of setup, already done for you:

- **Its own kernels**, tuned for low latency and built for your CPU, with the installer picking the right one.
- **Gaming out of the box** (Gaming and Handheld editions): Steam, Proton, Gamescope and Game Mode come installed.
- **The NanoOS apps**, written in Rust: Welcome, Control Center, Kernel Manager and Game Mode.
- **Its own package repo, NanoRepo**, where every package is signed.
- **Secure Boot and disk encryption** that work from the installer: signed kernels, and encryption with one switch.

You install it from a live USB with a graphical installer, then keep it current with one `pacman -Syu`.

## Editions

NanoOS comes in three editions. They share the same base, NanoRepo and signed updates; what changes is what's on top.

### NanoOS Gaming (2.0)

The main edition: the full desktop for playing and everyday use.

- KDE Plasma by default, with 7 other desktops to choose from
- Steam, Proton, Gamescope and Game Mode installed
- The NanoOS gaming kernels and all the NanoOS apps
- NVIDIA or AMD drivers set up by the installer

### NanoOS Basic (1.0)

A clean desktop without the gaming stack, for work and older machines.

- Same base and signed updates as Gaming
- Its own kernel, NanoOS Fluffy
- A lighter install

### NanoOS Handheld (1.0 release candidate)

For gaming handhelds like the ROG Ally, Legion Go, Steam Deck and MSI Claw.

- Starts straight into Steam Gaming Mode, with the desktop one tap away
- Kernels built for handheld CPUs
- A snapshot before every update, with one-click rollback
- Still being tested, so back up your device first

## Download the ISO

| Edition | ISO | Size | SHA-256 | Mirror |
|---|---|---|---|---|
| NanoOS Gaming 2.0 | [nanoos-gaming-2026.12.22-x86_64.iso](https://download.nanoosproject.org/nanoos-gaming-2026.12.22-x86_64.iso) | 3.7 GB | `0ff1c68cd1d4e4df575afae7a0af231d725c1df4c50796adf70e227bcc90949b` | [GitHub release](https://github.com/falconediz911-stack/NanoRepo/releases/tag/iso-2.0) |
| NanoOS Basic 1.0 | [nanoos-basic-2026.12.22-x86_64.iso](https://download.nanoosproject.org/nanoos-basic-2026.12.22-x86_64.iso) | 2.6 GB | `f7c3f2f8aa6ca9867e5bffcac86b9c44fd52730868338bd0a4933cc47b656423` | [GitHub release](https://github.com/falconediz911-stack/NanoRepo/releases/tag/iso-basic-1.0) |
| NanoOS Handheld 1.0 RC | [nanoos-handheld-2026.12.22-x86_64.iso](https://download.nanoosproject.org/nanoos-handheld-2026.12.22-x86_64.iso) | 2.7 GB | `f3692e45738c677164af16c6fd81aee6eea1d43aafb916e86781d0bd0a55787c` | [GitHub release](https://github.com/falconediz911-stack/NanoRepo/releases/tag/iso-handheld-1.0-rc1) |

> The Handheld ISO is a release candidate: nearly finished but still being tested. Back up your device first.

The newest ISOs are always on the [download page](https://nanoosproject.org/#download).

### Check the download

```bash
sha256sum nanoos-gaming-*.iso
```

On Windows (PowerShell):

```powershell
Get-FileHash .\nanoos-gaming-*.iso -Algorithm SHA256
```

If it doesn't match the checksum above, download it again.

### Write it to a USB stick

Writing the ISO **erases everything on the stick**. Use Ventoy, Rufus (DD image mode), balenaEtcher, or `dd`:

```bash
sudo dd if=nanoos-gaming-2026.12.22-x86_64.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

Then boot from the stick and open **Install NanoOS**. Full guide: [Install NanoOS](https://nanoosproject.org/wiki/install/).

## System requirements

| | Minimum | Recommended |
|---|---|---|
| CPU | Any 64-bit CPU (x86_64) | 4 cores or more; Ryzen 7000/9000 get the tuned zen kernel |
| Memory | 2 GB (the 2026-12-22 ISOs still ask for 4 GB) | 8 GB |
| Disk | 40 GB | 100 GB or more on an SSD |
| Firmware | UEFI or BIOS | UEFI, Secure Boot on or off |
| Graphics | Any graphics card | NVIDIA GTX 16 / RTX 20 or newer, AMD RDNA, Intel Arc or Xe |

You need an internet connection while installing.

## Kernels

| Kernel | For |
|---|---|
| `nanoos-gaming` | Every x86_64 PC. The default, tuned for low latency in games. |
| `nanoos-gaming-zen5` | AMD Ryzen 9000 (Zen 5) |
| `nanoos-gaming-zen` | AMD Ryzen 7000 (Zen 4) |
| `nanoos-gaming-v4` | Intel CPUs with AVX-512 (x86-64-v4) |
| `linux`, `linux-lts` | Arch's own kernels, as a fallback |

The installer picks the right one, and every NanoOS kernel is signed for Secure Boot. Switch later with Kernel Manager. More: [Kernels](https://nanoosproject.org/wiki/kernels/).

## NanoOS apps and tools

The NanoOS apps are written in Rust, so they open almost instantly and use very little memory.

- **Welcome**: first steps after install
- **Control Center**: your system at a glance, and quick settings
- **Kernel Manager**: install, remove and pick the default kernel
- **Game Mode**: one library for Steam, Heroic, Lutris, Bottles and more
- **nanochwd**: shows your hardware and installs the drivers it needs
- **rate-mirrors-nano**: finds the fastest package mirrors near you
- **nanopkg** (`pkg-manage-util-nano`): shows versions and sizes before pacman changes anything
- **nanoos-eac**: checks and fixes the settings some anti-cheat systems look at
- **nanoos-chroot**: repairs an installed NanoOS from the live USB (coming with the next ISO)
- **nanopaste**: shares a log with private data hidden (coming soon)

Install a tool with `sudo pacman -S <name>`.

## Updates and NanoRepo

NanoOS updates like Arch, everything at once:

```bash
sudo pacman -Syu
```

NanoOS's own packages come from **[NanoRepo](https://github.com/falconediz911-stack/NanoRepo)**, and every package is signed. Channels:

| Channel | For |
|---|---|
| `nanoos` | Normal NanoOS installs |
| `nanoos-testing` | Preview and candidate builds |
| `nanoos-znver5` | Opt-in packages for AMD Zen 5 only |

Signing key fingerprint:

```
D35A 46A7 7EDB FD4F 069B  71AC B329 E36F 597C D358
```

[Download the public key](https://nanoosproject.org/security/nanoos-repo-signing-2026-12.asc).

## Themes

Six themes that color KDE Plasma, GTK apps, the login screen, the terminal and the NanoOS apps together: **Glacier** (default), **Obsidian**, **Frost**, **Aurora**, **Ocean** and **Midnight**.

## Roadmap

- **NanoOS Handheld 1.0** final, after testing on more devices
- **nanoos-install**: a fast terminal installer next to the graphical one
- **nanoos-chroot** on the live USB

Full list: [Roadmap](https://nanoosproject.org/roadmap/).

## NanoOS repositories

| Repo | What's in it |
|---|---|
| [NanoOS-Linux](https://github.com/falconediz911-stack/NanoOS-Linux) | This repo: the home of NanoOS |
| [NanoRepo](https://github.com/falconediz911-stack/NanoRepo) | Package sources, signing, the pacman channels and ISO releases |
| [nanoos-website](https://github.com/falconediz911-stack/nanoos-website) | The website and wiki at nanoosproject.org |

## Links

- [Website](https://nanoosproject.org)
- [Wiki](https://nanoosproject.org/wiki/)
- [News](https://nanoosproject.org/news/)
- [FAQ](https://nanoosproject.org/wiki/faq/)

---

Made by falconGD and the NanoOS Linux Team.
