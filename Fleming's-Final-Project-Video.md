# Overview
This page provides an overview of Fleming Patel's contribution to the AESD Final Project.

# Video Outline
See [project demo video](https://o365coloradoedu-my.sharepoint.com/:v:/g/personal/flpa5726_colorado_edu/EfKu90TYoYtFiknQwDrWfWABAUX44xP3mxpr8u-M6cg-1A)

The video demonstrates:
* High-level design diagram
* The source code arrangements
* Building/Running Buildroot and Qemu
* Device driver module loading/removing and high-level dmesg explanation 

## Challenges
My most difficult challenges when implementing this project were:
* First deciding this project itself and how to approach
* How PCI device works especially AI Accelerators and their basic knowledge
* How DMA, IRQ, and Buffer management works
* How to do emulation in QEMU for DMA, IRQ

## Lessons Learned
The most important topics I learned from this project were:
* How the device driver communicates with the hardware 
* PCI device and its basic registers inner working
* DMA, IRQ, Buffer management
* Some internal Kernel APIs like genalloc/genpool subsystem
* Device emulation in QEMU
