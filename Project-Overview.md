# Overview
This project implements a QEMU-based PCIe AI Accelerator Device Driver and userspace framework. The system simulates a hardware AI Accelerator with DMA and IRQ capabilities, allowing efficient data transfer between host memory and the virtual device. The primary goal is to create a driver infrastructure for educational purposes that could be used with real AI acceleration hardware in the future.

# Target Build System
Not applicable, but:
* Primary: Yocto

# Hardware Platform
* Development Board: NVIDIA Jetson Orin Nano Dev Kit
* All the specifications related to the development board can be found here: https://developer.nvidia.com/embedded/learn/jetson-orin-nano-devkit-user-guide/hardware_spec.html

# Open Source Projects Used
* QEMU (for PCI device emulation): https://www.qemu.org/
* Linux Kernel (for driver development): https://developer.nvidia.com/embedded/jetson-linux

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
* Buildroot or Yocto Repository will be hosted at [TBD]
* ApplicationX code will be hosted in a repository at [TBD]

# Group Overview

## Team project members:
* flemingpatel

# Schedule Page
TBD: Include a link to the shared schedule wiki page below.
