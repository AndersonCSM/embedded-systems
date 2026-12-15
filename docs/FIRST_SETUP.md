# First Setup After Cloning

This quickstart explains the minimal steps to get started after cloning the repository.

## 1. Clone the Repository

```bash
git clone https://github.com/AndersonCSM/embedded-systems.git
cd embedded-systems
```

## 2. Verify the Main Layout

- `embedded/`: microcontroller projects grouped by board;
- `course/`: class material and laboratory assignments;
- `embarcatech/`: EmbarcaTech program assignments;
- `scripts/`: setup and automation scripts.

## 3. Install Heavy Toolchains Locally

Large toolchains such as `oss-cad-suite/` are ignored by Git due to their size. For FPGA toolchain installation guides covering Tang Nano and Altera MAX II, use the dedicated repository [hdl-projects](https://github.com/AndersonCSM/hdl-projects), which keeps the installation tutorials in its `docs/toolchain_setup/` directory.

## 4. First Build

Raspberry Pi Pico with the Pico SDK and CMake:

```bash
cd embedded/pico/blink
cmake -S . -B build
cmake --build build
```

## 5. Best Practices

- do not commit locally downloaded toolchains;
- keep build artifacts out of version control;
- read the board-level README before building.
