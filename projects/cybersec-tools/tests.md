# Tests — CyberForge

Latest run: **2026-08-13** (Rust 1.97). **29 tests across the four crates —
29 passed, 0 failed.**

## Per-crate results

| Crate | Tests | Coverage | Result |
|---|---|---|---|
| hashsleuth | 8 | identification by hex length and crypt/Django/LDAP/phpass prefixes, digest vectors | ✅ |
| netrecon | 8 | service names, ports and ranges, CIDR expansion and rejection | ✅ |
| packeteye | 8 | TCP SYN/SYNACK/FIN, UDP ports, ICMP, ARP, IPv6, malformed-packet safety | ✅ |
| shadowscan | 5 | target normalization incl. ports, queries and schemes | ✅ |

## Bug found during the sweep

The new tests exposed a real bug: phpass hash markers (`$P$` / `$H$`) were
compared against the lowercased hash and could never match. Fixed.

## Reproduce

```bash
cargo test --workspace
```
