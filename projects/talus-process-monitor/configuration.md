# Talus — Configuration

Runtime knobs for `talus monitor` and the license agent.

## Download the binary

Release assets ship with a SHA-256 checksum and a Sigstore signature:

```bash
sha256sum -c talus-x86_64-linux.tar.gz.sha256   # checksums only
```

Verify the Sigstore signature (release bundles include `.bundle`):

```bash
cosign verify-blob talus-x86_64-linux.tar.gz \
  --bundle talus-x86_64-linux.tar.gz.bundle \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Runtime detection flags

| Flag | Default | Purpose |
|---|---|---|
| `--alert-threshold <N>` | `50` | Alert when _N+_ files opened within the 1s window. Opens under `/proc`, `/sys` and `/dev` are excluded from the window (they are kernel interfaces, not data); `/dev/shm` still counts. |
| `--auto-kill` | off | Send `SIGKILL` to any process that crosses the threshold. |
| `--filter-ext <EXT>` | all | Only score activity on one extension (e.g. `pdf`). |
| `--top-files <N>` | `8` | Number of files to show in the top files list. |
| `--memlp` | off | Enable the MeMLP neural detection engine (Enterprise). |
| `--memlp-checkpoint <PATH>` | `~/.local/share/talus/memlp.json` | Load/Save the neural checkpoint. |
| `--web <ADDR>` | off | Start the dashboard (Enterprise only). |
| `--json` | off | Newline-delimited JSON to stdout. |
| `--plain` | off | Plain-text log lines. |
| `--diagnose` | off | 5-second self-diagnostic, then exit. |
| `-b, --bpf <PATH>` | auto | Path to a pre-compiled eBPF object file. |
| `--ignore-comm <NAME>` | none | Repeatable. Suppress burst alerts for this kernel `comm` (e.g. `hyprctl`). Events are still counted; only the alert is skipped. The comm is also hidden from the process-tree panel unless `--show-ignored` is passed. |
| `--show-ignored` | off | Render in the process tree the processes whose `comm` was suppressed by `--ignore-comm`. Hidden by default. |
| `--tui` | off | Force the terminal UI even when stdout is not a terminal. |

## Suppress benign bursts

Talus raises an alert when a single process opens more than `--alert-threshold`
files in the 1-second window (default `50`). Desktop shells and their helpers
(`quickshell`, `hyprctl`, `sh`, `pgrep`, `timeout`, …) routinely open several
files a second and will flood the panel if left unchecked. Two levers fix it:

1. Leave `--alert-threshold` at its default `50` so ordinary system daemons
   (systemd, dbus, journald, …) never trip it — only real bursts
   (>50 opens/sec from one PID) alert. Opens in `/proc`, `/sys` and `/dev` are
   not counted at all, because daemons scan those trees constantly; the events
   are still streamed and included in the total-open counters. `/dev/shm`
   remains counted, since it is a real tmpfs.
2. Add the noisy names to `--ignore-comm` (repeatable, matched against the
   kernel `comm`). Ignored processes are still counted and audited; only their
   alert is skipped, and (by default) they are hidden from the process-tree
   panel. Pass `--show-ignored` to surface them when triaging.

```bash
sudo talus monitor --tui --alert-threshold 50 \
  --ignore-comm sh --ignore-comm bash --ignore-comm pgrep --ignore-comm hyprctl \
  --ignore-comm timeout --ignore-comm modprobe --ignore-comm quickshell \
  --ignore-comm cat --ignore-comm grep --ignore-comm echo
# add --show-ignored to keep the suppressed comms visible in the tree
```

## Configuration file

Talus reads `talus.toml` from these locations in order; the first existing
file wins:

1. `$TALUS_CONFIG` (env, absolute path)
2. `./talus.toml`
3. `/etc/talus/talus.toml`

```toml
[monitor]
threshold = 50            # same as --alert-threshold
auto_kill = true          # same as --auto-kill
filter_ext = "pdf"

[memlp]
enabled = true
checkpoint = "/var/lib/talus/memlp.json"

[web]                      # Enterprise only
listen = "0.0.0.0:8080"
```

## Environment variables

Variables are optional and are overridable by their matching CLI flags.

| Variable | Default | Notes |
|---|---|---|
| `TALUS_CONFIG` | — | Override the config file path. |
| `TALUS_LICENSE_SERVER` | `https://lic.hartwell-labs.pl` | Primary license activation server. |
| `TALUS_LICENSE_SERVER_FAILOVER` | set | Comma-separated fallback endpoints. Set to an empty string to disable failover. |
| `TALUS_ALARM_WEBHOOK` | — | POST `text/plain` to this URL on each alert. |
| `TALUS_WEB_AUTH` | unset | When set to `1`, the dashboard requires a bearer token. |

## Storage paths

- `/var/lib/talus/` — state, MeMLP checkpoints, signed audit log.
- `~/.cache/talus/` — per-run metrics cache (rebuilt every run).
- `~/.local/share/talus/audit.log` — signed, append-only audit trail.

See also: [Quickstart](quickstart.md) · [Fleet & licensing](fleet.md).

[← Talus Process Monitor overview](https://hartwell-labs.pl/talus-process-monitor/)
· Documentation: [https://wiki.hartwell-labs.pl/projects/talus-process-monitor/](https://wiki.hartwell-labs.pl/projects/talus-process-monitor/)
