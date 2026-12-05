## Update

This is an update (0.1.1), a day after 0.1.0 was published, to fix the two additional issues that the CRAN checks
report for 0.1.0. Both are in the bundled Glucose SAT solver; the results of the package do not change.

* **musl:** compilation failed because Glucose included `<fpu_control.h>`, which only glibc has. Nothing in the
  package used it (only the `main()` of Glucose's command-line program, which is not bundled), so the include is
  removed. The package now compiles on Alpine Linux (musl, GCC 14).
* **gcc-UBSAN:** `-fsanitize=bounds-strict` reported indices out of bounds in `glucose_3_0/core/SolverTypes.h`.
  A clause stores its literals after itself, in memory that the clause allocator reserves, but reached them by
  indexing past the end of a one-element array. It now reaches them through a pointer to that array, with the
  same memory layout. With GCC 16.2 and the flags of the CRAN gcc-UBSAN checks
  (`-fsanitize=address,undefined,bounds-strict`), the reports are reproduced before the change and gone after it;
  the examples and tests of the package run with no sanitizer report.

## Test environments

* local: Ubuntu 24.04 (WSL2), R 4.3.3, GCC 13
* Docker, GCC 16.2 with `-fsanitize=undefined,bounds-strict`: examples and tests (Debian trixie, R 4.5.0)
* Docker, Alpine Linux 3.22 (musl), GCC 14, R 4.5.0: installation

## R CMD check results

0 errors | 0 warnings | 4 notes (local, `R CMD check --as-cran`):

* Days since last update: 1. This update fixes the issues reported by the CRAN checks of 0.1.0.
* Installed size 65 Mb: `libs` (50 Mb, with debugging symbols) holds a SAT solver (Glucose 3.0), a backbone solver
  and the ANTLR 4 C++ runtime, which parses the Universal Variability Language; `doc` (11 Mb) holds the vignettes,
  with their figures embedded.
* Unable to verify current time: a limitation of that machine.
* Non-portable flag `-mno-omit-leaf-frame-pointer`: it comes from the flags with which Ubuntu built R, not from the
  package's `Makevars`.

## Reverse dependencies

There are no reverse dependencies.
