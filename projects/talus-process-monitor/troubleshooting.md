# Talus — Troubleshooting

First: read the self-diagnostic output — it prints which guardrail tripped.

```bash
sudo talus monitor --diagnose
```

## Installation & eBPF

| Symptom | Cause | Fix |
|---|---|---|
| `error: failed to load BPF object: no such file` | eBPF object missing on this build | Use a release binary with bundled `.o`, or pass `--bpf /path/to/talus-bpf.o`. |
| `permission denied` attaching tracepoint | Not running as root / missing `CAP_BPF` | Run with `sudo`. |
| `BTF not found` / `failed to resolve kernel type` | Kernel too old or missing BTF | Linux 5.8+ with `/sys/kernel/btf/vmlinux`. On distros without BTF, install `linux-btf`. |
| `seccomp` / `Landlock` denied self | Sandbox rejected the operation | The agent sandboxes itself by default; pass `--unprivileged` only for debugging, never on the protected host. |

## Licensing

| Symptom | Cause | Fix |
|---|---|---|
| `license signature verification failed` | Key mistyped/damaged, or copied as multiple lines | Copy the key again from the email — it is one long line. |
| `seat limit reached (N)` | All seats in use | `talus license deactivate` on an idle host, buy more seats, or contact support. |
| `license ... has been revoked` | Vendor revoked the key | Your purchase email holds the order number — include it when you write in. |
| `license ... has expired` | Annual term ended | Renew and activate the new key. |
| `activation token has expired` | Stored token went stale | `talus license activate <KEY>` to refresh. |
| `license is activated for a different machine` | Fingerprint mismatch (clone/VM/hardware change) | Deactivate on the old host; if unreachable, contact support with order #. |
| `activation server unreachable` | Network offline / firewall | The key still verifies locally for 30 days of offline grace; the next successful call re-syncs seats. Failover is automatic (see [Fleet](fleet.md)). |

## Detection quality

| Symptom | Cause | Fix |
|---|---|---|
| Missing the encryptor in the TUI | Threshold too high for the host | Lower `--alert-threshold` (e.g. `--alert-threshold 20`). |
| False positives on a backup job | Legitimate mass file access | Exclude the path with `--filter-ext` or add to the whitelist (runbook: `whitelist.md`). |
| `--web` refused | License not Enterprise | `talus license activate <KEY>` then `talus license show`. |

## Getting help

- Non-sensitive issues: [GitHub issues](https://github.com/Hartwell-Labs/talus-process-monitor/issues)
- License / seat / billing: use the email in your purchase receipt.

See also: [Quickstart](quickstart.md) · [Configuration](configuration.md) · [License API](api.md).

[← Talus Process Monitor overview](https://hartwell-labs.pl/talus-process-monitor/)
· Documentation: [https://wiki.hartwell-labs.pl/projects/talus-process-monitor/](https://wiki.hartwell-labs.pl/projects/talus-process-monitor/)
