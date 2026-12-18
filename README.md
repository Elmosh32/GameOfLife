# GameOfLife — Conway's Game of Life (C++)

A C++ implementation of Conway's Game of Life with an object-oriented simulation module and a unit test setup managed via `Makefile`.

## Project Structure

```text
GameOfLife-main/
├── gameOfLife.hpp        # Simulation class/interface declarations
├── gameOfLife.cpp        # Grid state evolution and neighbor rules implementation
└── Test/
    ├── Makefile          # Build configuration for tests
    └── utest.cpp         # Unit test entry point
```

## Build & Run Tests

```bash
cd Test
make
```

## Notes

* Check `Test/Makefile` for compiler flags, C++ standard version, and any test framework dependencies before running in a new environment.