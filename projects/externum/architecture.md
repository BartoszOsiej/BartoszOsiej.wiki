# Externum — Architecture

## Pipeline

```
source (.ext)
   │
   ▼
Lexer ──► tokens ──► Parser ──► AST ──► Preprocessor (macros)
                                             │
                    ┌────────────────────────┴────────────────────────┐
                    ▼                                                 ▼
          Python transpiler                                   Bytecode compiler
          (compiler.py)                                       (bytecode.py)
                    │                                                 │
                    ▼                                                 ▼
             exec() in-process                              EXBC virtual machine
             / Bash backend                                 (vm.py)
```

The **Python transpiler** is the default `externum run` backend. The
**bytecode VM** (`--backend vm`, `externum vm`) executes the same surface
language without generating Python; since 4.4.0 "Titan" both produce identical
output on the core suite, including `examples/pokedex.ext` and
`examples/hardcore.ext`.

## Stages

1. **Lexer** (`lexer.py`) — bracket-aware INDENT/DEDENT (indentation inside
   `()[]{}` is ignored), `0b`/`0x` literals, strings, f-strings and `$"…"`
   interpolation, the full operator set, inline bash (`` `...` ``) and blocks
   (`%% ... %%`).
2. **Parser** (`parser.py`) — recursive descent with Python operator
   precedence: functions, classes with inheritance, `if/elif/else`, `while`,
   `for-in`, `match`/`case`, `try/except/else/finally`, `with`, `import`,
   `raise`, `assert`, `del`, `yield`/`yield from`, `defer`, `global`,
   `nonlocal`, comprehensions, lambdas, walrus and star unpacking.
3. **Preprocessor** (`analysis.py`) — textual macro expansion before parsing.
4. **Static analysis** (`typesys.py`) — always-on strict typing: mandatory
   declarations, immutable bindings by default, move semantics, ownership and
   trait conformance.
5. **Python backend** (`compiler.py`, `bash_backend.py`) — readable Python
   code generation plus a standalone Bash target.
6. **Bytecode backend** (`bytecode.py`, `vm.py`) — AST → EXBC → stack VM;
   `.exbc` artifacts can be executed without the source.
7. **Runtime** (`runtime/`) — in-process execution, a meta-path finder that
   compiles `.ext` modules on import, and the REPL block detector.

## Module system

`externum/runtime/__init__.py` registers `_ExtFinder` in `sys.meta_path`.
`import mod` finds `mod.ext` (or `pkg.mod.ext`) on the search path, compiles it
and loads it as a module. The standard library in `lib/` is written in
Externum itself.

## Project structure

```
externum/
├── externum/
│   ├── lexer.py          # Tokenization
│   ├── parser.py         # Full grammar → AST
│   ├── analysis.py       # Macro preprocessor
│   ├── bytecode.py       # EXBC compiler + artifact I/O
│   ├── vm.py             # Bytecode virtual machine
│   ├── compiler.py       # Python/binary codegen
│   ├── bash_backend.py   # Standalone Bash codegen
│   ├── typesys.py        # Strict types, moves, ownership, traits
│   ├── drm.py            # License, watermark, tamper detection, obfuscation
│   ├── translate.py      # Python/Rust → Externum
│   ├── diagnostics.py    # Static analysis / error reporting
│   ├── runtime/          # Execution, .ext imports, REPL
│   └── __main__.py       # CLI
├── lib/                  # Standard library (.ext)
│   ├── structs.ext       # Stack, Queue, Counter
│   ├── strings.ext       # reverse, slugify, is_palindrome, ...
│   ├── mathx.ext         # gcd, factorial, fib, ...
│   ├── fs.ext            # read_file, write_file, ...
│   ├── jsonx.ext         # JSON load/dump
│   ├── net.ext           # HTTP GET
│   ├── drm.ext           # license keys, watermark, integrity
│   ├── geometry.ext      # points, vectors, distances
│   ├── ide.ext           # TUI IDE (written in Externum)
│   └── compiler/         # Self-hosted lexer, parser and compiler
├── examples/             # hello, calc, pokedex, hardcore
├── tests/                # 452 unit tests
├── bin/externum          # 6.4 KB bootstrap
├── setup.py              # pip install -e .
└── docs/WIKI.md          # Language specification
```

## Self-hosting

The compiler is being moved into Externum itself:

1. **Bootstrap** (`bin/externum`) — a ~6 KB Python stub that sets up the VM.
2. **Lexer** (`lib/compiler/lexer.ext`), **parser**
   (`lib/compiler/parser.ext`), **compiler** (`lib/compiler/compiler.ext`),
   plus `tokens.ext` and `types.ext`.

## API contract

`externum/__init__.py` exposes the core (`Lexer`, `Parser`, `Compiler`,
`Runtime`, `VM`) and version metadata. Static analysis and DRM are separate
modules so the base install stays dependency-free.

## Testing

`python3 -m unittest discover -s tests` — **452 tests**, all passing on
2026-11-12 (Python 3.14, Linux). The suite covers the lexer, parser, both
backends, VM parity, stdlib, DRM, translation, diagnostics and EOF handling.

## Roadmap

- [x] Full core language on both backends
- [x] REPL, module system, standard library, TUI IDE
- [x] Native EXBC bytecode and `.exbc` artifacts
- [x] Python/Rust `translate` importer
- [x] DRM: license keys, watermark, tamper detection
- [x] VM parity for comprehensions, classes, generators and exceptions (4.4.0)
- [ ] Inline Bash blocks on the VM
- [ ] A standalone native binary target (no Python runtime)
