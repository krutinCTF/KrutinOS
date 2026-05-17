# 🐧 KrutinOS 

Custom Live-USB Linux distribution based on **Debian**, using **Syslinux** bootloader and a modular squashfs architecture.

## 🚀 Architectural Features
* **Modular System:** Core OS is packed into a compressed module (`krutin/modules/01-core.sb`) and loaded directly into RAM for blazing fast speed.
* **Persistence:** Changes are saved dynamically in the `/krutin/changes/` directory.
* **Bootloader:** Dual-boot support (BIOS via Syslinux and UEFI via `EFI/Boot/bootx64.efi`).

## 📁 Repository Structure
* `/boot/syslinux.cfg` - Main bootloader configuration and kernel parameters.
* `/boot/bootinst.sh` & `.bat` - Cross-platform deployment scripts to make USB drives bootable.
* `/boot/EFI/` - UEFI boot configuration blueprints.

---
*Developed by Krutin. High-performance modular Debian remix.*
