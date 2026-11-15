# 📜 Externum

<a class="tests-cta" href="./tests">🧪 View animated test results — 452/452 →</a>

**Externum v4.4.0 "Titan"** — a typed programming language that fuses
Python's readability, binary performance and Bash's system control into one
paradigm.

> `Externum = Python_readability ⊕ Binary_performance ⊕ Bash_control`

One source file (`.ext`) compiles to **readable Python**, **standalone Bash**
or a runnable **EXBC bytecode artifact**, and `externum run` executes it
directly. Two execution backends are available: the Python transpiler
(`--backend python`, default) and the bytecode VM (`--backend vm`), which
since 4.4.0 matches the transpiler feature-for-feature on the core language.
There is also a **REPL**, a **TUI IDE**, a **module system** and a standard
library written in Externum itself.

## ✨ What it can do

| Area | Support |
|---|---|
| **Types** | `Int`, `Float`, `Str`, `Bool`, `Any`, `List[T]`, `Dict[K, V]`, `Optional[T]`, unions (`Int \| None`), generics (`def f[T](x: T)`) |
| **Data types** | lists, dicts, tuples, sets (including multi-line), f-strings, `$"…"` interpolation, `0b`/`0x` literals |
| **Control flow** | `if/elif/else`, `while`, `for ... in`, `break/continue`, `match`/`case`, `try/except/else/finally`, `with`, `assert`, `defer` |
| **Functions** | default parameters, `*args`/`**kwargs`, annotations, recursion, **lambdas**, closures, **generators** (`yield`, `yield from`) |
| **OOP** | classes, **inheritance + `super()`**, methods, `self`, **enums** with payload variants |
| **Modules** | `import`, `from ... import`, own `.ext` modules, standard library |
| **Expressions** | full operator precedence, chained comparisons, bitwise, **ternary**, **comprehensions**, walrus `:=`, star unpacking, pipeline `\|>` |
| **Shell** | inline bash `` `cmd` `` and `%% ... %%` blocks |
| **Tooling** | REPL, TUI IDE, Python/Bash/bytecode targets, strict static analysis, DRM, `translate` from Python and Rust |

## 🚀 Quick start

```bash
pip install externum
externum --version          # Externum 4.4.0

# Run a program
externum run examples/pokedex.ext

# Interactive shell / TUI IDE
externum repl
externum ide

# Compile to a runnable bytecode artifact
externum compile examples/hello.ext --target bytecode -o hello.exbc
externum run hello.exbc
```

Python 3.10+ is required. From source:

```bash
git clone https://github.com/Hartwell-Labs/externum.git
cd externum
pip install -e .
```

## 🕹️ Try it live

The playground executes Externum **entirely in your browser** — the
transpiler runs through WebAssembly (Pyodide), with no server at all:
<https://hartwell-labs.pl/externum/>

## 📚 Standard library (in Externum)

| Module | Contents |
|---|---|
| `structs` | `Stack`, `Queue`, `Counter` |
| `strings` | `reverse`, `is_palindrome`, `slugify`, `word_count`, `capitalize`, `truncate` |
| `mathx` | `clamp`, `is_even`, `gcd`, `fib`, `factorial`, `sum_of_digits` |
| `fs` | `read_file`, `write_file`, `append_file`, `file_exists`, `list_dir` |
| `jsonx` | `load`, `load_str`, `dump`, `dump_str` |
| `net` | `http_get`, `http_get_status` |
| `drm` | `make_license`, `verify_license`, `sign`, `verify`, `watermark` |
| `geometry` | points, vectors and distance helpers |

## 🗺️ Documentation

- [Installation & channels](/projects/externum/installation) — PyPI, source, Docker and the playground
- [Syntax](/projects/externum/syntax) — the complete language guide
- [Examples](/projects/externum/examples) — working programs with output
- [Compiler & CLI](/projects/externum/compiler) — targets, backends and options
- [Architecture](/projects/externum/architecture) — pipeline, VM, modules and roadmap
- [Tests](/projects/externum/tests) — 452 tests and reproduction steps

Repository: <https://github.com/Hartwell-Labs/externum>
