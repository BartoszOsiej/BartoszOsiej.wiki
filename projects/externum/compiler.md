# Compiler & CLI

## Commands

```bash
externum run <file.ext> [args...]   # run a program (Python transpiler backend)
externum run <file.ext> --backend vm # run on the bytecode VM
externum vm <file.ext>              # alias for run --backend vm
externum repl                       # interactive shell
externum ide [file.ext]             # TUI IDE (written in Externum)
externum compile <file.ext>         # compile (default command)
externum check <file.ext>           # static analysis / diagnostics
externum translate <file.py|file.rs> # source-to-source translation to .ext
externum keygen --app-id X --secret S # issue DRM license keys
```

## Compilation

```bash
externum program.ext                          # --target all (default)
externum program.ext --target python          # readable Python source
externum program.ext --target bash            # standalone Bash script
externum program.ext --target binary          # binary-literal representation
externum program.ext --target bytecode -o app.exbc  # runnable EXBC artifact
externum program.ext -o output.py             # write to a file
externum run app.exbc [args...]               # execute a precompiled artifact
```

### Targets

| Target | Description |
|---|---|
| `python` | Executable, readable Python — statements, classes, functions, `subprocess.run` for shell blocks |
| `bash` | Standalone `set -euo pipefail` script: loops, arithmetic, conditionals, functions, `print` |
| `binary` | Binary representation of `0b...` literals |
| `bytecode` | Native EXBC bytecode; runs without the source via `externum run app.exbc` |
| `all` | Python, Bash and binary combined into one report |

## Execution backends

| Backend | Flag | Notes |
|---|---|---|
| Python transpiler | `--backend python` (default) | Transpiles to Python and `exec()`s it in-process |
| Bytecode VM | `--backend vm` or `externum vm` | Compiles to EXBC and runs on the stack VM; no Python code generation |

Since **4.4.0 "Titan"** both backends implement the same core language:
comprehensions, inheritance + `super()`, enums, generators, `with`, `defer`,
`match`, f-string format specs and exception handling. `examples/pokedex.ext`
and `examples/hardcore.ext` produce byte-identical output on both. Inline Bash
blocks are Python-backend only.

```bash
externum run program.ext arg1 arg2
externum run program.ext --backend vm
```

Arguments reach the program's `sys.argv` (`argv[0]` = script path).

## REPL

```bash
externum repl
```

- Interactive shell with auto-print of expression results
- Multi-line blocks (continue after `:`, an empty line ends the block)
- `import` and the whole standard library are available
- Exit: `exit()` or `Ctrl+D`

## Translation

```bash
externum translate script.py            # Python → Externum
externum translate lib.rs --lang rust   # Rust → Externum
externum translate script.py --report   # coverage / warning summary
```

Both directions are best-effort: unmapped constructs are reported as warnings,
never silently mangled. The output is round-tripped through the real compiler
in the test suite.

## Options

| Option | Description |
|---|---|
| `--version` | `Externum 4.4.0` |
| `-h, --help` | Help |
| `-o, --output <file>` | Write the result to a file |
| `--backend {python,vm}` | Execution backend for `run` |
| `--target {python,bash,binary,all,bytecode}` | Compilation target |
| `--protect` | Embed the DRM stack (license, watermark, tamper check, obfuscation) |
| `--app-id`, `--author`, `--secret`, `--build-id` | DRM metadata |

## Module search path

`import module` looks for `module.ext` in order:

1. the script's directory,
2. the current directory,
3. the `lib/` directory of the Externum installation,
4. paths from `EXTERNUM_PATH` (separated by `:`).

## Exit codes

| Code | Meaning |
|---|---|
| `1` | File does not exist / I/O error |
| `1` | Syntax error (`Syntax Error`) |
| `1` | Runtime error (`Runtime Error`) |
