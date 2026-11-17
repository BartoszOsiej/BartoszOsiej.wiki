# Talus — Releases

Current community release: **v0.8.6** (2026-11-16). The licensed Enterprise
line ships on its own cadence and is currently at **v0.8.4**.

Every published release, with its files, sizes and change summary, is listed at
<https://download.hartwell-labs.pl/>. Artifacts stay available for the five
newest versions per line.

| Line | Download | Access |
|---|---|---|
| MIT | `https://download.hartwell-labs.pl/mit/<version>/talus-monitor` | public, immutable, edge-cached |
| Enterprise | `https://download.hartwell-labs.pl/enterprise/<version>/talus-monitor-enterprise` | `X-Talus-License` header required |

---

## v0.8.6 — fewer false positives, stable license integrity

*2026-11-16 · community*

The burst detector becomes evidence-gated. A high write rate is still counted
and shown, but it no longer alerts on rate alone.

- **Bursts need evidence.** A plain 200 writes/s window with `score: 0` and no
  reasons (backup, archive extraction, `npm install`, dataset generator) is
  counted but not alerted. A plain burst needs a composite score of at least 35:
  a marker extension (35–40), a ransom note plus spread (35), or destructive
  activity plus spread (35).
- **One alert per burst.** Plain-burst verdicts for the same PID collapse for
  60 s. Early verdicts (score ≥ 65 plus marker or note) are exempt.
- **Only modifying opens count.** The eBPF program reads `openat` flags and
  tags plain `O_RDONLY` opens as `EVENT_OPEN_READ` (type 11, unchanged payload).
  Scanners, indexers and archive readers can no longer reach the threshold;
  encryptors still write everything they encrypt. `O_DIRECTORY` traversal is
  dropped in the kernel.
- **One marker source.** The stale hard-coded marker table in `memlp.rs` is
  gone; marker extensions come only from the Externum artifact. `.locked`,
  `.encrypted`, `.enc`, `.crypt`, `.onion` and VMware disk suffixes no longer
  match as family hits.
- **Stable license integrity.** `.trial.dat` left the license integrity HMAC.
  The snapshot is versioned (`v2`), migrated once, and refreshed whenever
  `license.dat` is written or cleared, so the trial lifecycle no longer causes
  a bogus `CONFIG_TAMPERED`.
- **Calmer defaults.** `--alert-threshold` is 200 opens/s (was 50); the
  directory- and extension-spread signals need 8 distinct values (were 3 and 5).

## v0.8.5 — trained MeMLP and Externum knowledge

*2026-11-16 · community*

- **Shipped MeMLP checkpoint.** 1,031 parameters trained on 48,040
  family-labelled windows from seven ransomware families plus goodware.
  Held-out AUC 0.9965, ransomware recall 90.3%, benign class-2 false positives
  0.0%, 11/11 behavioural anchors correct.
- **Ransomware knowledge in Externum.** 76 families, 80 family-specific marker
  extensions and ransom-note basenames, embedded as a compact std-only binary
  search.
- **Wider eBPF coverage.** Legacy `unlink`, `chmod`, `open`, `rename*`,
  `openat2` and `truncate` tracepoints, so direct syscalls cannot bypass
  destructive or open detection.
- **Composite verdicts.** `score`, `early` and `reasons` are exposed in JSON,
  plain text and the TUI.
- **Persistent configurator.** `talus-config` / `talus config` saves monitor
  flags and the TUI background to `config.conf`.

## v0.8.4 — quieter kernel interfaces

*2026-11-11 · community installer, Enterprise build*

Burst detection skips `/proc`, `/sys` and `/dev`; per-PID state is evicted
after 10 minutes. The community release for this version published the
installer only.

## v0.8.3 — security hardening

*2026-11-01 · community installer, Enterprise build*

Per-IP rate limits, bounded sandbox capabilities, CSP restrictions on broker
topics and loopback-only dashboard WebSockets. The community release for this
version published the installer only.

---

Full technical detail for every version:
[CHANGELOG.md](https://github.com/Hartwell-Labs/talus-process-monitor/blob/master/CHANGELOG.md).
GitHub releases carry signed assets and provenance:
<https://github.com/Hartwell-Labs/talus-process-monitor/releases>.

[← Talus Process Monitor overview](../talus-process-monitor.md)
· [Installation](installation.md) · [Configuration](configuration.md)
