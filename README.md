# formula-vm

Tiny expression language compiled to bytecode and executed on a stack VM (**C++17**).

Language sketch:

- `x = 1 + 2 * 3`
- `print x`
- comments with `#`
- operator precedence: `* /` over `+ -`, unary `-`, parentheses

## Status

Library, CLI (`--file`, `--eval`, `--var`), unit tests, and Linux/Windows CI.

## Build

```bash
make
./formula-vm --file samples/demo.fvm
```

Windows (MinGW / LLVM):

```bat
build.bat
build\formula-vm.exe --file samples\demo.fvm
```

Seed host variables:

```powershell
.\build\formula-vm.exe --eval "print rate * qty" --var rate=1.5 --var qty=10
```

The CLI accepts one source mode:

- `--file PATH` reads a program from a file.
- `--eval SOURCE` evaluates an inline program.
- With neither flag, source is read from standard input.

## Test

```bash
make test
```

```bat
build.bat test
```

## Library

```cpp
#include "formula_vm.hpp"

auto program = formulavm::compile("print rate * qty\n");
formulavm::Variables vars{{"rate", 1.5}, {"qty", 10.0}};
auto result = formulavm::run(program, vars);
// or: auto result = formulavm::evaluate("print rate * qty\n", vars);
```

Programs assembled directly from bytecode must contain a `Halt` instruction.
The VM rejects missing variable operands, stack underflow, unknown opcodes, and
programs that reach the end without halting.

Exit codes: `0` ok, `1` runtime/compile error, `2` usage/IO.

## Requirements

- C++17 compiler

## License

MIT
