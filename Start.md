# TonapthorOS

A lightweight, clean Linux distribution based on Debian 12 (Bookworm) with the XFCE desktop.
Developer: **Tonapthor**

⬇️ Download: [TonapthorOS 1.0 Alpha](https://github.com/baturai/TonapthorOS/releases/tag/linux)

> ⚠️ **1.0 Alpha is a test release.** It may contain bugs and missing features. Try it in a virtual machine before installing it on your main computer.

## Features

- **Base:** Debian 12 (Bookworm), kernel 6.1
- **Desktop:** XFCE
- **Installer:** Calamares graphical installer
- **Look and feel:** Custom TonapthorOS wallpaper, Arc theme, Papirus / Numix / Bloom / Breeze icon sets
- **Package management:** `apt` and the Debian repositories work out of the box
- **Lightweight:** About 450 MiB of RAM at idle (measured in a virtual machine)

## Download

| Version | Date | Size | Link |
|---|---|---|---|
| 1.0 Alpha | 2026-11-07 | [size] | [GitHub Releases](https://github.com/baturai/TonapthorOS/releases/tag/linux) |

**File:** `TonapthorOS-Alpha-1.0.iso`

**Checksum (MD5):** `679aafad36106d62034581f7da9cff21`

To verify your download:

```
md5sum TonapthorOS-Alpha-1.0.iso
```

The output must match the checksum above. You can also download `TonapthorOS-Alpha-1.0.md5` and run:

```
md5sum -c TonapthorOS-Alpha-1.0.md5
```

## System requirements

- 64-bit (amd64) processor
- At least 2 GB RAM (4 GB recommended)
- At least 10-15 GB of disk space

## Installation

1. Download the ISO and verify its checksum.
2. Try it in a virtual machine first (QEMU, VirtualBox, virt-manager):
   ```
   qemu-img create -f qcow2 test.qcow2 30G
   qemu-system-x86_64 -enable-kvm -m 4G -cdrom TonapthorOS-Alpha-1.0.iso -drive file=test.qcow2,format=qcow2 -boot d
   ```
3. To install on real hardware, write the ISO to a USB drive (Ventoy, Balena Etcher, or `dd`).
4. Start the Calamares installer from the shortcut on the desktop and follow the steps.

⚠️ If you are setting up a dual boot, back up your important data and choose your disk partitions carefully.

## Known issues

- The installer shortcut remains on the desktop after installation.

## Sister project

[**Dynamite Linux**](http://dynamitelinux.com.tr): a separate Ubuntu-based distribution by the same developer.

## Reporting bugs

If you find a problem, open an issue in the [Issues](https://github.com/baturai/TonapthorOS/issues) tab. Please include the version, what you were doing, and the error message if there is one.

---

© Tonapthor Team 2026