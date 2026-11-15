# 🔗 Supply chain & engineering standards

These gates apply across the organisation. They are enforced by CI, not by
convention:

- **Tests and CI on every push** — a feature that doesn't ship with CI doesn't ship.
- **CodeQL static analysis** on all active repositories.
- **Continuous fuzzing** on talus' eBPF pipeline.
- **Signed releases with provenance** — Sigstore-style attestation on release assets.
- **SBOM (SPDX)** attached to every talus release.

## 🔍 Supply-chain posture

The flagship repository runs OpenSSF Scorecard and SLSA-style provenance
continuously. Release assets are verifiable end-to-end: from source commit,
through the build workflow, to the published binary and its attestation file.

```text
# what you can verify on every talus release
1. source commit     -> tag -> release (linked)
2. build workflow    -> build-provenance.yml (public logs)
3. attestation.jsonl -> matches the published binary
4. sbom.spdx.json    -> full dependency inventory
```

## 📦 Packages & channels

Everything we ship is open source and lives in public registries. Same code,
same versions, everywhere:

| Product | Registry | Install / link |
|---|---|---|
| talus-process-monitor | PyPI | `pip install talus-process-monitor` |
| | crates.io | [process-monitor](https://docs.rs/crate/process-monitor/latest) |
| | GitHub Packages | `ghcr.io/hartwell-labs/talus-process-monitor` |
| externum | PyPI | `pip install externum` |

## 🆘 Support

- Bug reports and feature requests go through each repository's GitHub Issues.
- Security-sensitive reports go to **important@hartwell-labs.pl** — see the
  [security policy](https://hartwell-labs.pl/security) for the 48-hour SLA and
  the disclosure process.
- Where else to find us: [GitHub org](https://github.com/Hartwell-Labs) ·
  [dev.to](https://dev.to/bartoszosiej) — build logs and release notes.
- Hands-on help: a two-hour **Support Session — $150** covers deployment,
  threshold tuning and air-gapped install, with a written follow-up and 14 days
  of email support.