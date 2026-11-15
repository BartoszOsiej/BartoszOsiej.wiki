# 📦 Externum — installation & channels

Current stable release: **v4.4.0 "Titan"** (2026-11-12).

A typed programming language compiling to readable Python, standalone Bash and
native EXBC bytecode. Both the Python transpiler and the bytecode VM are
available at runtime (`--backend python|vm`).

---

## 📥 Install from PyPI

```bash
pip install externum
externum --version          # Externum 4.4.0
```

Requirements: **Python 3.10+**. No third-party runtime dependencies.

## 🧱 From source

```bash
git clone https://github.com/Hartwell-Labs/externum.git
cd externum
pip install -e .

python3 -m unittest discover -s tests    # 452 tests
```

## 🐳 Docker

```bash
docker build -t externum .
docker run --rm externum run examples/hello.ext
docker run -it externum repl
```

Published images use the GHCR name `ghcr.io/hartwell-labs/externum`.

## 🌐 Browser playground

No install required — the transpiler runs client-side through Pyodide:

<https://hartwell-labs.pl/externum/>

The playground supports the REPL, classes, lambdas and comprehensions. Shell
blocks, file I/O and bytecode compilation are unavailable in the browser
sandbox.

## ✅ Verify the install

```bash
externum --version
externum run examples/hello.ext --backend python
externum run examples/hello.ext --backend vm
```

Language tour, specification and examples:
[repository docs](https://github.com/Hartwell-Labs/externum/tree/main/docs).

---

## 📚 Related

- [Overview](.) · [Architecture](architecture) · [Compiler](compiler) ·
  [Syntax](syntax) · [Examples](examples) · [Tests](tests)
