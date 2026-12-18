# GameOfLife — Conway's Game of Life (C++20)

A C++20 implementation of Conway's Game of Life featuring an object-oriented simulation module, a `Makefile`-driven unit test suite, memory leak checking with Valgrind, and optional video rendering of simulation frames via FFmpeg.

## Project Structure

```text
GameOfLife-main/
├── gameOfLife.hpp        # Simulation class/interface declarations
├── gameOfLife.cpp        # Grid state evolution and neighbor rules implementation
└── Test/
    ├── Makefile          # Build, test, video, and Valgrind automation
    └── utest.cpp         # Unit test entry point
```

## Prerequisites

* **g++** (with C++20 support) and **pthread**
* **make**
* **FFmpeg** with `libx264` *(optional, required only for `make video`)*
* **Valgrind** *(optional, required only for `make valgrind`)*

## Build, Test & Run

All build and utility targets are managed from the `Test/` directory:

```bash
cd Test
```

### Build and Run Tests

```bash
make check
```

Or build the executable only:

```bash
make all
```

### Generate Video from Simulation Frames

Combine generated PPM frames (`images/life.%4d.ppm`) into an H.264 MP4 video (`game_of_life.mp4`) at 20 FPS using FFmpeg:

```bash
make video
```

### Check for Memory Leaks (Valgrind)

Run the test executable under Valgrind and save the report to `logV1.txt`:

```bash
make valgrind
```

### Clean Generated Files

Remove object files, dependency files, the test binary, generated PPM frames, and the output video:

```bash
make clean
```

## Notes

* The `Test/Makefile` references `SRC_DIR = ../../src` and `INC_DIR = ../../inc` — adjust those paths if you compile directly from the current flat directory layout.
* Ensure the `images/` directory exists before running frame export and `make video`.