# KV260 Embedded Linux Development

Linux bring-up, embedded software development, and PL-to-PS hardware interfacing on the AMD Kria KV260 using Ubuntu 24.04 LTS.

## Overview

This repository documents the development of an embedded Linux-based FPGA system using the AMD Kria KV260 Vision AI Starter Kit.

The project aims to establish a complete hardware/software development workflow in which custom Programmable Logic (PL) hardware is accessed and controlled by software running on the Processing System (PS) under Linux.

The initial work focuses on Linux bring-up and board verification, followed by hardware integration, Linux-based peripheral access, and hardware acceleration.

## Hardware Platform

| Component | Details |
|---|---|
| Development board | AMD Kria KV260 Vision AI Starter Kit |
| Board revision | Rev B |
| Processing System | Zynq UltraScale+ MPSoC |
| Processor architecture | ARM Cortex-A53, 64-bit |
| Operating system | Ubuntu 24.04.2 LTS |
| Kernel | 6.8.0-1015-xilinx |
| Boot medium | microSD card |
| Development host | Windows PC |

## Current Development Status

### Completed

- Prepared and flashed the Ubuntu 24.04 LTS image onto a microSD card.
- Successfully booted the KV260 into Ubuntu Linux.
- Completed initial user login and password configuration.
- Verified the board model, processor architecture, CPU cores, memory, and storage.
- Inspected the Linux kernel and boot environment.
- Examined the hardware monitoring interfaces and fan-control configuration.
- Established serial-console access for board administration and debugging.

### In Progress

- Ethernet connectivity and network configuration.
- Inspection of the FPGA manager and Linux device tree.
- Preparation of the remote development environment.

### Planned

- Configure SSH and remote file transfer.
- Establish the Vivado-to-Linux hardware development workflow.
- Develop a custom AXI4-Lite peripheral in Programmable Logic.
- Integrate the peripheral with the Processing System.
- Expose the hardware peripheral to Linux.
- Develop a Linux userspace application for hardware control and communication.
- Explore interrupt-driven hardware/software communication.
- Implement and benchmark a hardware-accelerated operation.

## Project Architecture

The intended architecture is based on communication between Linux software running on the Processing System and custom hardware implemented in Programmable Logic.

```text
             Development PC
                   |
                 SSH
                   |
             Ethernet Network
                   |
              AMD KV260
                   |
       +-----------+-----------+
       |                       |
       | Processing System     |
       | ARM Cortex-A53        |
       | Ubuntu Linux          |
       |                       |
       | Linux Application     |
       |          |            |
       |     AXI Interface     |
       |          |            |
       +----------+------------+
                  |
       +----------+------------+
       | Programmable Logic    |
       |                       |
       | Custom AXI Peripheral |
       |                       |
       | Hardware Accelerator  |
       +-----------------------+
```

## Repository Structure

```text
kv260-embedded-linux/
├── README.md
├── docs/
│   ├── linux-image-preparation.md
│   └── linux-boot-and-setup.md
├── hardware/
│   └── vivado/
├── software/
│   └── linux/
├── device-tree/
├── scripts/
└── resources/
    └── references.md
```

## Development Environment

The KV260 currently runs Ubuntu directly from a microSD card. Initial board access and system administration are performed through the UART serial console.

The serial connection is configured as follows:

| Parameter | Configuration |
|---|---|
| Interface | USB-to-UART |
| Windows COM port | COM4 |
| Baud rate | 115200 |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |
| Flow control | None |

## Objectives

The primary objectives of this project are:

1. Establish a reproducible embedded Linux environment on the KV260.
2. Understand the interaction between the Zynq UltraScale+ Processing System and Programmable Logic.
3. Integrate custom FPGA peripherals with Linux.
4. Develop software interfaces for controlling FPGA hardware.
5. Explore Linux device-tree configuration and hardware access mechanisms.
6. Demonstrate hardware/software co-design through a working application.
7. Evaluate the performance benefits of FPGA-based hardware acceleration.

## Documentation

- [Linux Image Preparation](docs/linux-image-preparation.md)
- [Linux Boot and Initial Setup](docs/linux-boot-and-setup.md)

## Platform

- Board: AMD Kria KV260 Vision AI Starter Kit
- Operating System: Ubuntu 24.04.2 LTS
- Architecture: ARM64 (AArch64)

## License

This repository is intended for educational and engineering development. Licensing for individual hardware designs and software components will be specified as the project evolves.