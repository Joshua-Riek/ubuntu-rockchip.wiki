# Introduction

Ubuntu 24.10 (Oracular Oriole) showcases mainline Linux support for RK3588 devices.

> Full HDMI support has not been merged into the mainline Linux kernel, so expect it not to work. If it does work, it will have limited support and functionality.

  
# System Customization

How to make general system modifications. 

## Changing the Linux Boot Parameters

If your application or configuration requires specific arguments, you can simply modify the file `/etc/kernel/cmdline` and use the u-boot-update utility to update the extlinux configuration file. 
```bash
ubuntu@ubuntu:~$ sudo nano /etc/kernel/cmdline
```
After updating the Linux kernel boot arguments, run the u-boot-update utility to update the bootargs passed the Linux kernel on the next reboot. 
```bash
ubuntu@ubuntu:~$ sudo u-boot-update
```

## Changing the Device Tree

If you need to load a different device tree, you can use the u-boot-update utility and open the file `/etc/default/u-boot`. Modify the variable `U_BOOT_FDT` with a device tree as shown in the example below:
```bash
U_BOOT_FDT="device-tree/rockchip/rk3588s-orangepi-5.dtb"
```
After updating the device tree variable, run the u-boot-update utility to update the device tree to be loaded on the next reboot. 
```bash
ubuntu@ubuntu:~$ sudo u-boot-update
```

## Using a Device Tree Overlay

If you need to load a device tree overlay, you can use the u-boot-update utility and open the file `/etc/default/u-boot`. Modify the variable `U_BOOT_FDT_OVERLAYS` with a device tree overlay as shown in the example below:
```bash
U_BOOT_FDT_OVERLAYS="device-tree/rockchip/rk3588-rock-5b-pcie-srns.dtbo"
```
After updating the device tree overlay variable, run the u-boot-update utility to update the overlay to be loaded on the next reboot. 
```bash
ubuntu@ubuntu:~$ sudo u-boot-update
```

## Freeze the Linux Kernel

If you would like to prevent the Linux kernel from updating, please enter the below command.
```bash
ubuntu@ubuntu:~$ sudo apt-mark hold linux-rockchip linux-image-rockchip linux-headers-rockchip linux-tools-rockchip
```

## Install U-Boot to the SPI Flash

Booting directly from a USB or NVMe requires flashing U-Boot to the SPI, simply enter the below command:
```bash
ubuntu@ubuntu:~$ sudo u-boot-install-mtd
```

## Install U-Boot to an SD Card or eMMC
Installing the latest bootloader version to your SD Card or eMMC can be done with the below command:
```bash
ubuntu@ubuntu:~$ sudo u-boot-install /dev/mmcblkX
```
> The SD Card is /dev/mmcblk1 while the eMMC is /dev/mmcblk0. 

## Install Ubuntu onto an NVMe from Linux

The `ubuntu-rockchip-install` command can copy your currently running system onto an NVMe.
```bash
ubuntu@ubuntu:~$ sudo ubuntu-rockchip-install /dev/nvme0n1
```
> If applicable, install U-Boot to the SPI Flash with `u-boot-install-mtd`.

## Install Ubuntu onto an eMMC from Linux

The `ubuntu-rockchip-install` command can copy your currently running system onto an eMMC.
```bash
ubuntu@ubuntu:~$ sudo ubuntu-rockchip-install /dev/mmcblk0
```

# Source Code

Important packages used in the Ubuntu Rockchip ecosystem, all which are available on GitHub and packaged on [Launchpad](https://launchpad.net/~jjriek/+archive/ubuntu/rockchip).

## Kernel Package

Kernel source code.

- Repository: https://github.com/Joshua-Riek/linux-rockchip
- Branch: `oracular`
- Kernel version: `6.11-rc1`

## Kernel Meta Package

Meta Linux packages for automated kernel upgrades.
- Repository: https://github.com/Joshua-Riek/linux-meta-rockchip
- Branch: `oracular`

## Ubuntu Rockchip Settings Package

This package contains some default system level settings and hacks that are specific to Ubuntu Rockchip.
- Repository: https://github.com/Joshua-Riek/ubuntu-rockchip-settings
- Branch: `oracular`

## Ubuntu Rockchip Meta Package

This package depends on all of the packages in the Ubuntu Server or Desktop system for Ubuntu Rockchip.
- Repository: https://github.com/Joshua-Riek/ubuntu-rockchip-meta
- Branch: `oracular`