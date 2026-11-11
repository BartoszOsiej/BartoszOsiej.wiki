# Talus — Quickstart

From zero to a monitored Linux host in about five minutes.

## 1. Requirements

- Linux **x86_64**, kernel **5.8+** with eBPF CO-RE and BTF.
- **root** — eBPF attach and the systemd unit need it.
- Network for license activation and the Enterprise binary download.
- `curl` for the bootstrap; `systemd` for the service install.

## 2. Install

Enterprise (guided TUI; asks for a license or runs in trial mode):

```bash
curl -fsSL https://raw.githubusercontent.com/Hartwell-Labs/talus-process-monitor/master/installer/install-talus.sh | sudo bash
```

Trial without a key:

```bash
curl -fsSL https://raw.githubusercontent.com/Hartwell-Labs/talus-process-monitor/master/installer/install-talus.sh | sudo bash -s -- --skip-license
```

Community edition (MIT):

```bash
pip install talus-process-monitor && talus-monitor install
```

The installer verifies the download, activates the license, installs
`talus-monitor-enterprise` to `/usr/local/bin`, adds the `talus` symlink,
starts `talus-monitor.service`, and checks the dashboard.

## 3. Run

```bash
sudo talus monitor              # live TUI
sudo talus monitor --json       # machine-readable NDJSON
sudo talus monitor --diagnose   # end-to-end self-test
```

Talus attaches to `execve`, `openat`, `connect`, `accept`, `sendto` and
`recvfrom`, and scores per-process file activity in a one-second window.

## 4. License

```bash
sudo talus license show
sudo talus license activate <YOUR-LICENSE-KEY>
```

The 30-day Enterprise trial starts on first run. Activation binds the license
to the machine; moving it is `deactivate` then `activate` on the new host. See
[Licensing & fleet](fleet.md).

## 5. Response mode

```bash
sudo talus monitor --auto-kill --alert-threshold 100
```

`--auto-kill` is Enterprise. Start without it, confirm the threshold against
your workload, then enable response.

## 6. Verify the dashboard

```bash
curl -sk https://127.0.0.1:8080/api/v1/stats | jq .
journalctl -fu talus-monitor
```

The dashboard uses HTTPS with a self-signed certificate, hence `-k`; open
<https://127.0.0.1:8080/> and accept the certificate warning.

Installation details, checksum verification and uninstall:
[Installation](installation.md).

---

[← Talus Process Monitor overview](../talus-process-monitor.md)
· Wiki: [wiki.hartwell-labs.pl](https://wiki.hartwell-labs.pl/projects/talus-process-monitor/)
