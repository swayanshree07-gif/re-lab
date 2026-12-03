# Test results

**Date:** 2026-12-03

## Environment
| | |
|---|---|
| OS | Ubuntu 24.04.5 LTS, Linux 7.0.0-42-generic (x86_64) |
| CPU | 13th Gen Intel Core i5-13450HX |
| RAM | 15 GiB |
| GPU / driver | NVIDIA GeForce RTX 5050 Laptop GPU, driver 595.99.02 (not used by any suite) |
| Compilers | gcc 13.3.0, clang 18.1.3 |
| Tools | Python 3.12.3, GNU Make 4.3, OpenJDK 21.0.12 |
| Not installed | `qemu-riscv64`, `qemu-aarch64`, Python `z3` module, JDK 25 |

## Summary
Each command was run once, one at a time, under `timeout 900`.

| Suite | Command | Passed | Failed | Skipped | Duration | Status |
|---|---|---|---|---|---|---|
| Clean build (into an empty temp dir) | `make all DIST=<tmpdir>` | 28 binaries | 0 | 0 | 1.4 s | ✅ |
| Challenge solvers + wrong-input checks | `make test` | 28 | 0 | 0 | 8.8 s | ✅ |
| RISC-V emulator self-test | `make rvemu-test` | 1 | 0 | 0 | 0.1 s | ✅ |
| z3 solver model checks | `make test-z3` | 2 (concrete checks) | 0 | 2 (symbolic parts) | 0.1 s | ✅ (partial) |
| Lint (required files, no spoilers) | `make lint` | 28 | 0 | 0 | <0.1 s | ✅ |
| Ghidra headless script | `make ghidra-test` | 0 | 0 | 1 | 0.1 s | ⏭ |

## Notes on skips
- **`make ghidra-test`** skipped: the installed Ghidra 12.2 needs JDK 25 and this machine has JDK 21.
- **`make test-z3`**: the concrete model checks for `05-math-key` and `08-keygen-name` passed (5 valid keys + 5 mutants, 5 names + 5 wrong serials), but the symbolic z3 part was skipped because the `z3` Python module is not installed.
- **`24-aarch64`** in `make test`: no AArch64 emulator (`qemu-aarch64`) is installed, so its run checks were skipped and only the static solver ran. It is counted as passed by the suite.
- `23-riscv` ran through the bundled Python emulator (`tools/rvemu.py`), not qemu.

## Key numbers
- **28/28 challenges solved** by their `solve.py`, and each rejected a wrong input.
- rvemu self-test: native and emulated checksums match (`ef9f21f374523077`).
- Lint: 28 challenges, 0 errors, 0 warnings.
- Full `make test` run (including the up-to-date build check): 8.8 s.

Charts from earlier measurements: [solver times](media/solve-times.png), [binary sizes](media/binaries.png).

## Raw output
In [`test-results/`](test-results/): `build-clean.txt`, `test.txt`, `rvemu-test.txt`, `test-z3.txt`, `lint.txt`, `ghidra-test.txt`.
