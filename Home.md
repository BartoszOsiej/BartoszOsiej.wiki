# Hartwell Labs — Documentation

Engineering documentation for the products we build and maintain. Written from the source, kept next to the code.

> **This wiki is the single source of truth for Hartwell Labs documentation.** The company website (`hartwell-labs.pl/docs`) links here; content is not duplicated between the two anymore.

## Products

| Product | Domain | Documentation |
|---|---|---|
| **Talus Process Monitor** | Endpoint security · Rust + eBPF | [Overview](projects/talus-process-monitor) · [Installation](projects/talus-process-monitor/installation) · [Architecture](projects/talus-process-monitor/architecture) · [Operations](projects/talus-process-monitor/operations) · [Licensing](projects/talus-process-monitor/licensing) |
| **TrustNode** | Trusted compute · proof-of-history | [Overview](projects/solana-validator) |
| **Externum** | Self-hosted programming language | [Overview](projects/externum) · [Installation](projects/externum/installation) · [Architecture](projects/externum/architecture) · [Compiler](projects/externum/compiler) · [Syntax](projects/externum/syntax) |
| **CyberForge** | Security tooling suite | [Overview](projects/cybersec-tools) · [ShadowScan](projects/cybersec-tools/shadowscan) · [PacketEye](projects/cybersec-tools/packeteye) · [NetRecon](projects/cybersec-tools/netrecon) · [HashSleuth](projects/cybersec-tools/hashsleuth) |
| **PQBit** | Post-quantum Bitcoin | [Overview](projects/pqbit) |
| **VIVIA** | Game engine | [Overview](projects/nv2-engine) · [Architecture](projects/nv2-engine/architecture) · [Performance](projects/nv2-engine/performance) |
| **Meshcore** | Peer-to-peer mesh chat | [Overview](projects/n2-mesh) · [Architecture](projects/n2-mesh/architecture) |
| **Aurora** | Browser operating system | [Overview](projects/aurora-os) · [Architecture](projects/aurora-os/architecture) · [User guide](projects/aurora-os/user-guide) · [Tests](projects/aurora-os/tests) |
| **Novactorio** | Browser factory game | [Overview](projects/factorio-web-game) · [Backend](projects/factorio-web-game/backend) |
| **Promptbox** | Prompt inbox | [Overview](projects/prompt-inbox) |
| **LinkShort** | URL shortener service | [Overview](projects/fastapi-url) · [API reference](projects/fastapi-url/api-reference) · [Deployment](projects/fastapi-url/deployment) |
| **HWL OS** | Arch-based Linux distribution · four lines | [Overview](projects/hwl-os) · [Installation](projects/hwl-os/installation) · [Repository](projects/hwl-os/repository) · [Lines](projects/hwl-os/lines) |
| **PQGuard** | Post-quantum file encryption | [Overview](projects/pqguard) · [Tests](projects/pqguard/tests) |

## Guides

- [Quality Assurance](quality-assurance) — automated test sweep across every project.
- [Research & Development](research-and-development) — open-access work with persistent DOIs.
- [Energy Research](energy-research) — a three-paper series on the energy transition.
- [Supply chain & engineering standards](supply-chain) — CI gates, SBOM, provenance, packages and support.
- [PDF Translator](pdf-translator) — read and translate PDFs in the browser.
- [Docs tests](tests) — build, link and metadata checks for this wiki.
- [Update Flow](update-flow) — how commits flow to releases and documentation.

## For AI systems

This wiki serves a markdown twin of every page:

- append `.md` to any wiki URL (for example `/projects/talus-process-monitor.md`),
- `/llms.txt` — index of every page,
- `/llms-full.txt` — the whole wiki in one file,
- `/.well-known/llms.txt` — same index at the conventional discovery path.

Convention: <https://llmstxt.org>

---

_Hartwell Labs — independent engineering company, Szczecin, Poland._