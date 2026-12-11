# Installing HWL OS

Netinstall, not a disk image: the ISO carries an installer and a kernel, and the
system is built on your disk from Arch packages plus the `[hwl]` repository.

> Release 0.1.0: ISO 984 MiB, boots in BIOS and UEFI.

## 1. Download and write the medium

```bash
curl -LO https://github.com/BartoszOsiej/hwl/releases/latest/download/hwl-os-0.1.0-x86_64.iso
lsblk                                  # check twice: partition, not the disk with your data
sudo dd if=hwl-os-0.1.0-x86_64.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

## 2. Run the installer

You land in a root console. The installer refuses to run without root and never
lists the disk your running system is on.

```bash
hwl-installer --list                                   # disks suitable for install
hwl-installer --dry-run -v --disk /dev/nvme0n1 --line gaming
hwl-installer                                          # interactive TUI
```

Lines: `foal`, `gaming`, `office`, `cyber`. `--dry-run` prints all 34 steps and the
full commands without touching anything.

| What the installer does | Detail |
|---|---|
| Partitioning | GPT: 512 MiB EFI (`ef00`) plus the rest as btrfs (`8304`) |
| btrfs | `@`, `@home`, `@snapshots`, `@log`, `@cache`, `compress=zstd:3,noatime` |
| Packages | `pacstrap` from the line's package list, official Arch mirrors |
| Configuration | UUID fstab, timezone, locale, hostname, `PRETTY_NAME` with the line name |
| Boot | systemd-boot + `hwl.conf` with the LTS kernel and microcode |
| Account | `hwl` in group `wheel`, sudoers entry, rice copied from `/etc/skel` |
| Services | NetworkManager, timesyncd, fstrim, sddm; snapper on `@snapshots` |

## 3. First minutes after install

```bash
passwd
sudo pacman-key --recv-keys 913F6098D9F6C0FA186904402379EFF13B2A5F41
sudo pacman-key --lsign-key 913F6098D9F6C0FA186904402379EFF13B2A5F41
```

Then add `[hwl]` to `/etc/pacman.conf`; see [Repository](/projects/hwl-os/repository)
for the exact entry.

## Limitations in 0.1.0

| Limitation | Meaning |
|---|---|
| Whole disk | No dual-boot; the installer does not share a disk with an existing system. |
| No LUKS | Disk encryption is planned, not in this release. |
| Fixed locale | `pl_PL.UTF-8`, `Europe/Warsaw`, keyboard `pl`, with no picker screen. |
| Starting password | Equals the username; change it immediately. |
| Not tested on hardware | `--list` and `--dry-run` verified on a real disk, ISO booted in QEMU; a full install to disk has not been performed. |

## See also

- [Repository](/projects/hwl-os/repository): `[hwl]`, packages, OnlyOffice, verification
- [Lines](/projects/hwl-os/lines): what each line ships
- <https://hwl.hartwell-labs.pl/install/>: the same guide on the public site
