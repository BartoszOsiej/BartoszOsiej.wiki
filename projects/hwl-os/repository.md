# 📦 The [hwl] repository

`[hwl]` holds **only what Arch does not ship** — otherwise the GitHub Pages
repository would blow its limits. Everything else comes from the official mirrors.

> Server: `https://hwl.hartwell-labs.pl/$arch`
> Key fingerprint: `913F 6098 D9F6 C0FA 1869 0440 2379 EFF1 3B2A 5F41`

## ➕ Adding the repository

```bash
sudo pacman-key --recv-keys 913F6098D9F6C0FA186904402379EFF13B2A5F41
sudo pacman-key --lsign-key 913F6098D9F6C0FA186904402379EFF13B2A5F41

# /etc/pacman.conf
[hwl]
SigLevel = Required DatabaseOptional
Server = https://hwl.hartwell-labs.pl/$arch

sudo pacman -Sy
```

Signature verification is required, not optional. The key has to be locally signed,
otherwise pacman rejects the database — and rightly so.

## 📋 Packages

| Package | Version | Purpose |
|---|---|---|
| `hwl-keyring` | 2026.12.10 | Repository PGP key in `/usr/share/pacman/keyrings` |
| `hwl-mirrorlist` | 1-1 | Arch mirrors plus the HWL configuration convention |
| `hwl-installer` | 0.1.0 | Netinstall installer in Rust (ratatui), 34 steps |
| `talus-monitor` | 0.8.6 | [Talus Process Monitor](/projects/talus-process-monitor) |

## 📄 OnlyOffice outside the repository

`onlyoffice-bin` is 368 MB — over the 100 MB per-file limit of a git repository. It
ships as a release asset instead; no compiling, no AUR:

```bash
sudo pacman -U https://github.com/BartoszOsiej/hwl/releases/latest/download/onlyoffice-bin-10.0.0-169-x86_64.pkg.tar.zst
```

OnlyOffice is not in the Arch repositories, and AUR is disabled on production
systems, so we build the package from the official `.deb` and sign it ourselves.

## 🔐 Verifying by hand

```bash
curl -O https://hwl.hartwell-labs.pl/x86_64/hwl.db.tar.gz \
     -O https://hwl.hartwell-labs.pl/x86_64/hwl.db.tar.gz.sig
gpg --verify hwl.db.tar.gz.sig hwl.db.tar.gz
```

Expected: `Good signature from "HWL OS Repository Signing <dev@hartwell-labs.pl>"`.
Armored public key: <https://hwl.hartwell-labs.pl/hwl-os.gpg>.

## 🔄 How it is maintained

The `repo.yml` GitHub Actions workflow builds packages from the `PKGBUILD`s in an
Arch container on every push that touches `hwl-pkgs/`.

| Stage | Behaviour |
|---|---|
| Build | Always; packages are attached to the run as an artifact |
| Signing | Only with the `HWL_REPO_GPG_PASS` secret — the key has a passphrase |
| Publish | Clone `gh-pages`, add packages, `repo-add --sign`, push (never force) |

The workflow clones `gh-pages` instead of force-pushing so it cannot wipe the site,
the `CNAME` or the public key.
