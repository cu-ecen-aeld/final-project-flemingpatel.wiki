# Overview
This project implements a simple QEMU-based PCIe device driver and a userspace framework with AI accelerator functions. The system simulates custom AI accelerator hardware functions with DMA and IRQ capabilities, enabling efficient data transfer between host memory and the virtual device. The primary goal is to create a driver infrastructure for educational purposes, with the potential for future use with real AI acceleration hardware.

The project is ambitious and non-trivial, with many unknowns. However, I will submit a simple, working driver and userspace component of the framework.

<img width="862" alt="d1" src="https://github.com/user-attachments/assets/2f2ea38b-9505-4d89-977d-539b3f44b5fc">

# Target Build System
Not applicable, but:
* Primary: Buildroot

# Hardware Platform
* Development Board: NVIDIA Jetson Orin Nano Dev Kit
* All the specifications related to the development board can be found here: https://developer.nvidia.com/embedded/learn/jetson-orin-nano-devkit-user-guide/hardware_spec.html

# Open Source Projects Used
* QEMU (for PCI device emulation): https://www.qemu.org/
* Linux Kernel (for driver development): https://github.com/torvalds/linux / https://developer.nvidia.com/embedded/jetson-linux

# Previously Discussed Content
From ECEA lectures and assignments:
* Linux Kernel module development
* Character driver development concepts from aesdchar
* IOCTL Interface design

# New Content
* DMA buffer management
* Interrupt handling
* PCIe device driver development
* Device Emulation in QEMU

# Shared Material
N/A

# Source Code Organization
* Buildroot Repository will be hosted at: https://github.com/flemingpatel/pcie_accel_emu (subject to change)
* Application code will be hosted in a repository at: https://github.com/flemingpatel/pcie_accel_emu

# Group Overview

## Team project members:
* flemingpatel

# Schedule Page
* Schedule wiki page: https://github.com/cu-ecen-aeld/final-project-flemingpatel/wiki/Final-Project-Assignment-Schedule-Page
* Project schedule page: https://github.com/users/flemingpatel/projects/3
