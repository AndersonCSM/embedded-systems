# Embedded Systems

## Abstract

This repository collects study projects, laboratory assignments, and practice code for embedded systems, organized by technology and target board. It includes Raspberry Pi Pico projects built with the Pico SDK and CMake, the KeyStudio sensor kit practices from `p00` to `p35` for Arduino-compatible boards, Raspberry Pi Zero 2W provisioning scripts, FPGA and CPLD coursework in SystemVerilog for Altera MAX II, and microcontroller assignments from the EmbarcaTech program. The repository is released under the **MIT License**.

## Structure

```text
embedded-systems/
├── LICENSE
├── README.md
├── course/                        # Class material by teaching unit
│   ├── unidade_01/                # Digital systems with SystemVerilog and Quartus
│   └── unidade_02/                # Microcontroller lectures and assessments
├── docs/                          # Setup guides and documentation index
├── embarcatech/                   # EmbarcaTech program assignments
│   └── tarefa_03/                 # Audible pedestrian crossing signal system
├── embedded/                      # Microcontroller projects grouped by board
│   ├── keystudio/                 # KeyStudio kit practices p00 to p35
│   └── pico/                      # Raspberry Pi Pico projects in C with CMake
└── scripts/
    └── raspberry_zero_2w/         # First boot provisioning scripts
```

## Directory Notes

- `embedded/` groups microcontroller projects by board;
- `course/` keeps class material and laboratory assignments;
- `embarcatech/` keeps assignments from the EmbarcaTech program;
- `scripts/` holds setup and automation helpers;
- `docs/` holds onboarding guides, indexed in [docs/INDEX.md](docs/INDEX.md).

## Technologies

- Raspberry Pi Pico, Raspberry Pi Zero 2W, and ESP32;
- C and C++;
- Python 3 and MicroPython;
- SystemVerilog with Intel Quartus Prime for Altera MAX II.

## Getting Started

Follow [docs/FIRST_SETUP.md](docs/FIRST_SETUP.md) for the quick onboarding after cloning the repository.

## Related Repositories

- [HDL Projects](https://github.com/AndersonCSM/hdl-projects) for Tang Nano and MAX II toolchains and FPGA designs;
- [Introduction Robotics](https://github.com/AndersonCSM/introduction-robotics) for robotics projects.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
