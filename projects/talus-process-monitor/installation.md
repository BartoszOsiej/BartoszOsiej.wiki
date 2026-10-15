# 📦 talus-process-monitor — installation & operations

Move this page from the company website into the wiki (15.10.2026): the site
kept a second, drifting copy of install instructions. **The wiki is the single
source of truth for documentation.**

Current stable release: **v0.8.3** (2026-10-01). Available from PyPI, as a
container image and as release binaries.

---

## 📦 Install

### From PyPI

The Python package ships the monitor binary plus bindings. Requires a Linux host
with eBPF support (kernel **5.8+** recommended).

```bash
pip install talus-process-monitor
```

### Container image

Public image on GitHub Container Registry:

```bash
docker pull ghcr.io/hartwell-labs/talus-process-monitor:latest
```

### Release binaries

Every release ships a static binary with its SPDX SBOM and build attestation:

```text
# release assets (example: v0.8.3)
process-monitor        # static Linux binary
sbom.spdx.json         # software bill of materials (SPDX)
attestation.jsonl      # build provenance
LICENSE
README.md
```

Downloads: [GitHub Releases](https://github.com/Hartwell-Labs/talus-process-monitor/releases)

---

## 🎛️ CLI reference (essentials)

All flags live in `talus --help`. Since v0.8.3 `monitor` flags are also accepted
at the top level — both forms below are equivalent:

```bash
sudo talus --web 10.0.0.5:8443 --alert-threshold 40
sudo talus monitor --web 10.0.0.5:8443 --alert-threshold 40
```

| Flag | What it does |
|---|---|
| `--web ADDR` | Dashboard + REST API + WebSocket over TLS (self-signed embedded cert by default) |
| `--http` | Plain HTTP for the dashboard (local/lab use only) |
| `--auto-kill` | Response mode: SIGKILL on verdict (Enterprise) |
| `--alert-threshold N` | Opens/s per process that fires the verdict (0 disables; signed tuning profile wins when installed) |
| `--canary PATH` | Arm a decoy path; any read is an immediate sev-2 alert, zero false positives by construction |
| `--sweep` | CANARY + MASS_DELETE + EXFIL_SPIKE detectors (CI edition) |
| `--siem-sink SPEC` | Forward events: `rfc5424\|cef\|json@tcp://host:port` (repeatable) |
| `--diagnose` | 5-second end-to-end self-diagnostic, prints PASS/FAIL per subsystem |

---

## 🖥️ Dashboard & API

With `--web` the agent serves a triage-first dashboard, a REST API and a
WebSocket event stream on `https://ADDR` (rustls, embedded self-signed
certificate — trust it once in the browser, or pass `--tls-cert` / `--tls-key`).

```bash
# verify the agent is healthy and licensed
curl -k https://10.0.0.5:8443/api/v1/stats | jq .
# fields: events total, events/s, uptime, agent coverage, security posture
```

The dashboard answers "is anything wrong right now?" in five seconds: CRITICAL
banner when alerts are open, events/s, agent coverage and an overall SECURITY
POSTURE indicator — before you read a single event row. Event noise is
aggregated client- and server-side (per-file open bursts collapse into a rate
badge, max 200 live rows).

---

## 🎚️ Tuning & detectors

Thresholds are signed into tuning profiles (`talus tuning ...`) so the fleet
policy is verifiable, not tribal knowledge. Deployment-class presets
(`--sector healthcare|energy|water|government|...`) set conservative detector
defaults per vertical; explicit flags always win over presets.

| Detector | Behaviour |
|---|---|
| **Canary** | Decoy paths; reads are alerts by construction, no tuning needed |
| **Mass-delete** | Ransomware-style unlink bursts outside known installers |
| **Exfil spike** | Loud per-process egress; pair with SIEM sinks for forensics |
| **Slow-drip** | Hourly windows for drip/whale/crescendo exfiltration patterns |

---

## 🔑 Licensing

The detection engine is MIT. The response path, dashboard and
SIEM/Kafka/ClickHouse/MemGraph sinks require an Enterprise key
(**$50/node/year**). Air-gapped environments activate fully offline:

```bash
# air-gap activation (3 steps, zero network on the target)
talus license challenge --out challenge.json        # 1. machine-bound challenge
# 2. send challenge.json to the license owner (offline media)
talus license import-response --file response.json  # 3. owner-signed response activates
```

License audit log integrity: `talus license verify-audit` (hash-chained).

---

## 📚 Related

- [Overview](.) · [Architecture](architecture) · [Operations](operations) ·
  [Security](security) · [Maturity](maturity) · [Licensing](licensing) ·
  [Tests](tests)
- Field Guide on the website: https://hartwell-labs.pl/talus-process-monitor/field-guide.html