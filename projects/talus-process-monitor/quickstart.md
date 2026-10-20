# Talus — Quickstart

Get Talus Process Monitor from zero to detecting and killing ransomware on one
Linux host in five minutes.

## 1. Requirements

- Linux 5.8+ (eBPF CO-RE) with `clang` and LLVM installed for builds, or grab a
  pre-built release binary — see [Download](configuration.md#download).
- Root privileges are required to attach eBPF tracepoints (`CAP_BPF` /
  `CAP_PERFORM` or `sudo`).

## 2. Install

```bash
# Pre-built binary (easiest). Latest release:
curl -sSfL https://github.com/BartoszOsiej/talus-process-monitor/releases \
  | talus install   # or grab the .tar.gz and run sha256sum -c

# From package registry
pip install talus-process-monitor
```

## 3. Run (monitor-only, no kill)

```bash
sudo talus monitor
```

Talus attaches to `execve`, `openat`, `unlink`, etc. and scores per-process
filesystem activity in a rolling one-second window. You will see the live TUI:

```
process | opens/s | action
sshd    | 0       | —
cpwd    | 412     | —
```

## 4. Activate the Enterprise license

A 30-day Enterprise trial is active on first run — no key required. For a
paid key:

```bash
talus license activate <YOUR-LICENSE-KEY>
talus license show          # prints tier / organisation / expiry
```

Activation binds the license to one machine via a fingerprint derived from the
hostname, CPU model, MAC addresses and `/etc/machine-id`. One key per seat;
moving a machine is `deactivate` then `activate` again (see
[Licensing & fleet](fleet.md)).

## 5. Enable real response

```bash
sudo talus monitor --auto-kill        # SIGKILL processes above the threshold
```

Enterprise-only features (`--web`, `--memlp`) are unlocked once the license is
activated and verified.

## 6. Verify it caught the attack

Talus ships with a built-in self-test that simulates mass encryption without
harming the host:

```bash
sudo talus monitor --diagnose
```

---

[← Talus Process Monitor overview](https://hartwell-labs.pl/talus-process-monitor/)
· Documentation: [https://wiki.hartwell-labs.pl/projects/talus-process-monitor/](https://wiki.hartwell-labs.pl/projects/talus-process-monitor/)
