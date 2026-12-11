# 🧩 HWL OS lines

Four package sets on one shared core: Hyprland, waybar, foot, wofi, sddm, the same
rice from `/etc/skel`, the same keybindings. What differs is the kernel and the tools.

| Line | Kernel | Focus |
|---|---|---|
| [FOAL](#-foal) | `linux-lts` | Everyday system, 8 GB RAM |
| [Gaming](#-gaming) | `linux-zen` | Steam, Wine, gamescope, low-latency audio |
| [Office](#-office) | `linux-lts` | Documents, printing, scanning, remote work |
| [Cybersecurity](#-cybersecurity) | `linux-lts` | Offensive tooling, audits, anonymisation |

## 🦌 FOAL

An everyday system designed around 8 GB of RAM. No Steam, no office ballast.

| Layer | Contents |
|---|---|
| Kernel | `linux-lts` + headers |
| Desktop | hyprland, xdg-desktop-portal-hyprland, waybar, foot, wofi, sddm |
| Polish | hyprpaper, hyprlock, hypridle, mako, cliphist, wl-clip-persist, polkit-gnome |
| Typography | JetBrainsMono Nerd Font, Noto, DejaVu; qt6ct and qt6-wayland for Qt apps |

## 🎮 Gaming

| Layer | Contents |
|---|---|
| Kernel | `linux-zen` (ntsync, low latency) |
| GPU | Vulkan Intel, intel-media-driver, libva |
| Games | steam, lutris, retroarch, wine, wine-mono, winetricks |
| Performance | gamemode, mangohud, gamescope |
| Desktop | Hyprland by default; `plasma-meta` optional for HDR/VRR |

> NVIDIA Maxwell (580xx) drivers are not part of Arch and are not in `[hwl]` yet —
> they are the next package to build. The Intel iGPU is enough for the first boot.

## 📄 Office

| Layer | Contents |
|---|---|
| Documents | libreoffice-fresh (compatibility base), `onlyoffice-bin` (our package) |
| PDF and OCR | papers, okular, tesseract (+ Polish data), ghostscript |
| Fonts | ttf-liberation, ttf-carlito, ttf-caladea — Arial/Calibri/Cambria metrics |
| Print and scan | cups, cups-pdf, hplip, sane, sane-airscan, simple-scan |
| Remote work | thunderbird, nextcloud-client, remmina, keepassxc |
| Graphics | gimp, inkscape |

## 🛡️ Cybersecurity

| Area | Tools |
|---|---|
| Reconnaissance | nmap, rustscan, nikto, gobuster |
| Networking | wireshark-qt, tcpdump, bettercap, mitmproxy, kismet, aircrack-ng, reaver |
| Passwords | hashcat, john, hydra |
| Web and exploits | sqlmap, exploitdb, metasploit, zaproxy |
| Reverse engineering | radare2, binwalk, ghidra |
| Anonymisation | tor, torsocks, proxychains-ng, macchanger |
| Hygiene | keepassxc, lynis |

## 🔗 See also

- [Overview](/projects/hwl-os) · [Installation](/projects/hwl-os/installation) · [Repository](/projects/hwl-os/repository)
- <https://hwl.hartwell-labs.pl/lines/> — the same content on the public site
