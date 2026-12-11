# 🦌 HWL OS

**HWL OS** is Hartwell Labs' Linux distribution built on **Arch Linux**. Four lines
share one foundation — desktop, installer, packaging model — and differ only in the
toolset they ship.

> Public site and package repository: **<https://hwl.hartwell-labs.pl>**
> Source: [BartoszOsiej/hwl](https://github.com/BartoszOsiej/hwl)
> ISO: [releases](https://github.com/BartoszOsiej/hwl/releases)

## 📋 The four lines

| Line | Kernel | For |
|---|---|---|
| **FOAL** | `linux-lts` | Everyday system, designed around 8 GB RAM. Hyprland, no gaming or office ballast. |
| **Gaming** | `linux-zen` | Steam, Lutris, RetroArch, Wine, gamescope, gamemode, MangoHud, low-latency PipeWire. |
| **Office** | `linux-lts` | Documents, printing, scanning, OCR, mail, RDP. Word-metric fonts, OnlyOffice. |
| **Cybersecurity** | `linux-lts` | nmap, Wireshark, Metasploit, hashcat, Ghidra, aircrack-ng, tor, KeePassXC, lynis. |

Every line uses the same desktop (Hyprland + waybar + foot + wofi + sddm), the same
rice from `/etc/skel` and the same keybindings. Details: [Lines](/projects/hwl-os/lines).

## 🧱 Design decisions

| Decision | Reason |
|---|---|
| **Netinstall ISO only** | Disk images weigh 2.1–3.7 GiB and do not fit a release asset limit; the ISO carries the installer, not a system. |
| **ISO ≤ 2 GiB** | GitHub caps a single release asset at 2 GiB. Current ISO: 984 MB (BIOS + UEFI, console live). |
| **Own signed package repository** | `[hwl]` holds only what Arch does not ship, signed with key `913F 6098 D9F6 C0FA 1869 0440 2379 EFF1 3B2A 5F41`. |
| **No AUR in production** | A first boot must not depend on user-submitted build scripts. |
| **Hyprland default, KDE optional** | One shipped look; KDE Plasma stays available for HDR/VRR hardware. |
| **btrfs with subvolumes** | `@`, `@home`, `@snapshots`, `@log`, `@cache` mounted with `compress=zstd:3,noatime`. |
| **systemd-boot** | Simple, no extraneous boot loader configuration. |

## 🚀 Quick start

```bash
curl -LO https://github.com/BartoszOsiej/hwl/releases/latest/download/hwl-os-0.1.0-x86_64.iso
sudo dd if=hwl-os-0.1.0-x86_64.iso of=/dev/sdX bs=4M status=progress oflag=sync

# after booting the medium
hwl-installer --list
hwl-installer --dry-run -v --disk /dev/nvme0n1 --line foal
hwl-installer
```

Full walkthrough and limitations: [Installation](/projects/hwl-os/installation).
Repository setup and packages: [Repository](/projects/hwl-os/repository).

## 📊 Status — 0.1.0

| Component | State | Evidence |
|---|---|---|
| ISO boot | ✅ works | QEMU reaches “Welcome to HWL OS 0.1.0 (LIVE)”, mounts `/dev/sr0` and squashfs |
| Repository signature | ✅ works | `pacman -Sy` with `SigLevel = Required DatabaseOptional` on a clean keyring |
| Line images | ✅ built | FOAL and Office mounted and checked: user `hwl` uid 1000, sddm, NetworkManager, `PRETTY_NAME` |
| Installer | ✅ verified in plan mode | `--list` and `--dry-run` on real hardware, 34 steps, correct partition names |
| CI | ✅ green | Packages build in an Arch container |
| Install to disk | ⚠️ not tested | Needs a spare disk to wipe |
| Boot via firmware loader | ⚠️ not tested | QEMU booted with `-kernel`; syslinux/systemd-boot not exercised |
| LUKS, dual-boot | ❌ not implemented | Planned as installer options |

We do not call 0.1.0 production ready. The full, dated list lives in
[STATUS.md](https://github.com/BartoszOsiej/hwl/blob/main/STATUS.md).

## 📁 Repository layout

```
hwl-os/          four mkosi lines (configs, mkosi.extra, mkosi.finalize)
hwl-iso/         archiso profile: netinstall ISO (BIOS + UEFI)
hwl-installer/   TUI installer, Rust + ratatui
hwl-pkgs/        PKGBUILDs for the [hwl] packages
site/            hwl.hartwell-labs.pl sources + .md/llms.txt generator
```

## 🔗 Links

- Public site: <https://hwl.hartwell-labs.pl>
- Package repository: <https://hwl.hartwell-labs.pl/x86_64/hwl.db.tar.gz>
- Public key: <https://hwl.hartwell-labs.pl/hwl-os.gpg>
- Machine-readable index: <https://hwl.hartwell-labs.pl/llms.txt>
- Releases (ISO, OnlyOffice): <https://github.com/BartoszOsiej/hwl/releases>
