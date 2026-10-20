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
| `--alert-threshold <N>` | `50` | Alert when _N+_ files opened within the 1s window. |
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
