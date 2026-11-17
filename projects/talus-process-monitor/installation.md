# 📦 Talus — installation & operations

**The wiki is the single source of truth for Talus documentation.** This page
matches the community release **v0.8.6** and the current repository layout.
The licensed line ships on its own cadence and is currently at **v0.8.4**.

---

## ✅ Requirements

| | |
|---|---|
| OS | Linux **x86_64** (aarch64 installer asset not published yet) |
| Kernel | **5.8+** with eBPF + BTF (`/sys/kernel/btf/vmlinux`) |
| Privileges | **root** for the systemd install and for attaching eBPF programs |
| systemd | required by the installer (binary-only install is possible without it) |
| Network | needed for activation and for downloading the Enterprise binary |

`sudo talus-installer` runs five checks before it changes anything: root,
kernel, tracefs, free space in `/usr/local`, and systemd.

---

## 🚀 Enterprise installer (recommended)

The bootstrap downloads the installer from GitHub Releases, verifies its
SHA-256 and then runs it:

```bash
curl -fsSL https://raw.githubusercontent.com/Hartwell-Labs/talus-process-monitor/master/installer/install-talus.sh | sudo bash
```

Trial mode (no license key):

```bash
curl -fsSL https://raw.githubusercontent.com/Hartwell-Labs/talus-process-monitor/master/installer/install-talus.sh | sudo bash -s -- --skip-license
```

Non-interactive, key read from stdin (never visible in `ps`):

```bash
curl -fsSL https://raw.githubusercontent.com/Hartwell-Labs/talus-process-monitor/master/installer/install-talus.sh | sudo bash -s -- --no-tui --license-key-stdin < key.txt
```

Or download the release asset manually:

```bash
curl -LO https://github.com/Hartwell-Labs/talus-process-monitor/releases/download/v0.8.6/talus-installer
curl -LO https://github.com/Hartwell-Labs/talus-process-monitor/releases/download/v0.8.6/checksums-sha256.txt
sha256sum -c checksums-sha256.txt
chmod +x talus-installer
sudo ./talus-installer
```

The installer:

1. activates the license (or skips it in trial mode),
2. installs `talus-monitor-enterprise` to `/usr/local/bin` with an atomic
   rename and keeps `.bin.prev` for rollback,
3. creates `/usr/local/bin/talus` as a symlink,
4. writes and starts `talus-monitor.service`,
5. verifies the unit and the dashboard.

If no local Enterprise binary is present, it downloads the tier artifact from
the license server after activation and verifies the hash before installing.

Remove everything later:

```bash
sudo talus-installer --uninstall          # add --dry-run to see the list first
```

---

## 🧰 Community edition (MIT)

The detection engine is MIT. The current agent binary is served directly from
the download host (no package index in the path, no lag behind the release):

```bash
curl -fLO https://download.hartwell-labs.pl/mit/0.8.6/talus-monitor
chmod +x talus-monitor && sudo ./talus-monitor monitor
```

PyPI carries the installer wrapper (`pip install talus-process-monitor &&
talus-monitor install`), but the package index can trail a release — check
`talus-monitor --version` if you need 0.8.6 exactly. The container image is:

```bash
docker pull ghcr.io/hartwell-labs/talus-process-monitor:latest
```

From source (distro-aware script, user-local or `--system`):

```bash
./install.sh              # ~/.local/bin
./install.sh --system     # /usr/local (root)
```

Release assets: `talus-tui` (static binary), `talus-web`,
`process-monitor-ebpf`, `talus-sbom-cyclonedx.json`, `checksums-sha256.txt`,
`*.sig`, attestation bundles.
Downloads: [GitHub Releases](https://github.com/Hartwell-Labs/talus-process-monitor/releases).

### Download mirror

Artifacts are also served from Cloudflare R2 at
`https://download.hartwell-labs.pl`:

| Line | URL | Access |
|---|---|---|
| MIT | `https://download.hartwell-labs.pl/mit/0.8.6/talus-monitor` | public, immutable, edge-cached |
| Enterprise | `https://download.hartwell-labs.pl/enterprise/0.8.4/talus-monitor-enterprise` | requires `X-Talus-License` |

The two lines are versioned independently. The landing page at
<https://download.hartwell-labs.pl/> lists every retained release (five per
line), its files, sizes and change summary.

The Enterprise path verifies the key signature, checks that the license exists,
is not revoked or expired, and has `tier = enterprise`. The bucket itself is
private: there is no public bucket URL, so the license check cannot be bypassed.

```bash
curl -fLO https://download.hartwell-labs.pl/mit/0.8.6/talus-monitor
curl -fLO -H "X-Talus-License: $TALUS_LICENSE" \
  https://download.hartwell-labs.pl/enterprise/0.8.4/talus-monitor-enterprise
```

---

## 🎛️ CLI essentials

```bash
sudo talus monitor                      # TUI (default on a terminal)
sudo talus monitor --json               # NDJSON for pipelines
sudo talus monitor --plain              # plain log
sudo talus monitor --diagnose           # 5-second self-test, PASS/FAIL per subsystem
sudo talus monitor --alert-threshold 100
```

| Flag | What it does |
|---|---|
| `--web ADDR` | Dashboard + REST API + WebSocket (Enterprise; HTTPS with an auto-generated self-signed certificate) |
| `--auto-kill` | Response mode: SIGKILL on verdict (Enterprise) |
| `--alert-threshold N` | Opens/s per process that fires the verdict (0 disables); `/proc`, `/sys` and `/dev` opens are excluded |
| `--ignore-comm NAME` | Suppress burst alerts for trusted, busy programs (repeatable) |
| `--memlp` | Enable the built-in MeMLP neural detection engine |

Community CLI uses `talus-monitor` instead of `talus`.

---

## 🖥️ Dashboard

```bash
# service unit starts it on loopback
curl -sk https://127.0.0.1:8080/api/v1/stats | jq .
```

The dashboard is served over **TLS on https://127.0.0.1:8080/** by default. The
certificate is generated automatically and is self-signed, so browsers and
`curl` need `-k` (or an explicit trust exception) until you put a trusted
certificate in front of it. It is not exposed on external interfaces unless you
change the bind address; if you do, set `TALUS_WEB_AUTH=1` so the REST API and
dashboard require the bearer token.

---

## 🔑 Licensing

Activation binds the license to the machine and caches it locally:

```bash
sudo talus license activate <KEY>
sudo talus license show
```

A 30-day Enterprise trial starts on first run. Air-gapped activation uses the
offline challenge/response flow. See [Licensing](licensing) and
[Fleet](fleet) for seat handling, revocation and cache details.

---

## 📚 Related

- [Overview](.) · [Architecture](architecture) · [Operations](operations) ·
  [Security](security) · [Maturity](maturity) · [Licensing](licensing) ·
  [Tests](tests)
