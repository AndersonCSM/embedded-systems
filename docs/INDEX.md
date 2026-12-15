# Documentation Index

Navigation guide for the documentation of the Embedded Systems repository.

## Getting Started

- [FIRST_SETUP.md](FIRST_SETUP.md): clone the repository and run the first build;
- [scripts/README.md](scripts/README.md): notes on setup and automation scripts.

## Projects by Platform

| Platform | Location | Notes |
| :--- | :--- | :--- |
| Raspberry Pi Pico | `embedded/pico/` | Projects in C built with the Pico SDK and CMake |
| KeyStudio Kit | `embedded/keystudio/` | Practices `p00` to `p35` and shared libraries and templates |
| Raspberry Pi Zero 2W | `scripts/raspberry_zero_2w/` | First boot provisioning scripts |
| Altera MAX II | `course/unidade1/` | SystemVerilog coursework for Intel Quartus Prime |
| EmbarcaTech | `embarcatech/tarefa_03/` | Audible pedestrian crossing signal system |

*Fonte: Elaborado pelo autor.*

## FPGA Toolchains

Installation tutorials and build workflows for Tang Nano and Altera MAX II are maintained in the [hdl-projects](https://github.com/AndersonCSM/hdl-projects) repository, under `docs/toolchain_setup/` and `docs/workflow/`.

## Troubleshooting

- **Tool not found:** read the installation guide of the chosen platform and check environment variables in `~/.bashrc` or `~/.profile`;
- **Device not detected:** check the USB connection, install the required drivers such as udev rules on Linux, and reconnect the device;
- **Compilation fails:** check system dependencies, confirm the toolchain is installed, and read the error logs carefully.

## Useful Links

### Manufacturers

- [Intel Quartus](https://www.intel.com/quartus);
- [Raspberry Pi Pico](https://www.raspberrypi.com/products/raspberry-pi-pico/);
- [Raspberry Pi Zero 2W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/).

### Open-Source Toolchains

- [oss-cad-suite](https://github.com/YosysHQ/oss-cad-suite-build);
- [openFPGALoader](https://github.com/trabucayre/openFPGALoader);
- [Yosys](https://yosyshq.net/);
- [nextpnr](https://github.com/YosysHQ/nextpnr).
