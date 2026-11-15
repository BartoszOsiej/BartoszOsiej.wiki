# Tests — Externum

Full automated test results for **Externum v4.4.0 "Titan"**, verified on
2026-11-12 (Linux, Python 3.14). Scroll down — the counters count up, the bars
fill in and every row animates as it enters the viewport. Use **▶ Replay
animation** to run it again.

**452 tests — 452 passed, 0 failed** (4.35 s).

## Reproduce

```bash
python3 -m unittest discover -s tests
```

## Suite breakdown

| Test module | Area | Tests | Result |
|---|---|---|---|
| `test_externum` | Core lexer, parser, compiler, runtime | 113 | ✅ |
| `test_v4` | v4 language surface | 115 | ✅ |
| `test_analysis` | Macros, preprocessor, static analysis | 40 | ✅ |
| `test_extra` | Comprehensions, bitwise, `with`, f-strings | 38 | ✅ |
| `test_v440_features` | Titan VM parity regressions | 33 | ✅ |
| `test_smoke` | End-to-end language smoke tests | 32 | ✅ |
| `test_drm` | License keys, watermark, tamper detection | 26 | ✅ |
| `test_translate` | Python/Rust → Externum round-trips | 22 | ✅ |
| `test_diagnostics` | Error reporting and diagnostics | 12 | ✅ |
| `test_vm_bytecode` | EXBC compiler and VM | 12 | ✅ |
| `test_genexpr_and_vmclass` | Generator expressions, VM classes | 6 | ✅ |
| `test_differential` | Python vs VM output parity | 3 | ✅ |

## v4.4.0 coverage highlights

- Comprehensions (list/set/dict, filters, nested `for`) on the VM
- Inheritance and `super()`, enums as values and constructors
- Generators, `yield from`, `with ... as`, `defer`
- Walrus `:=`, star unpacking, f-string format specs
- `match` with alternation, bindings and guards
- Exception objects, type filters and `finally` on early exits
- Byte-identical output for `examples/pokedex.ext` and `examples/hardcore.ext`
  on `--backend python` and `--backend vm`
