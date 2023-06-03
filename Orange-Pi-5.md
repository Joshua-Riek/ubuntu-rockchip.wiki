
## Install the bootloader to the SPI NOR flash

Booting directly from a USB or NVMe requires flashing U-Boot to the SPI.

1. Boot from an SD Card.
2. Write the bootloader to the SPI NOR flash.

```
sudo dd if=/lib/u-boot-orangepi-rk3588/rkspi_loader.img of=/dev/mtdblock0 conv=notrunc
sync
```

4. Reboot.

## Install the SATA bootloader to the SPI NOR flash

Booting directly from a SATA SSD requires flashing a diffrent U-Boot version to the SPI.

1. Boot from an SD Card.
2. Write the bootloader to the SPI NOR flash.

```
sudo dd if=/lib/u-boot-orangepi-rk3588/rkspi_loader_sata.img of=/dev/mtdblock0 conv=notrunc 
sync
```

3. Enable the device tree overlay.

```
sudo sed -i 's/overlays=/overlays=sata /g' /boot/firmware/ubuntuEnv.txt
```

4. Reboot.

## Install Ubuntu onto your NVMe SSD from Linux

1. Boot from an SD Card with your NVMe SSD attached.
2. Download the latest Orange Pi 5 image from GitHub.
3. Check if your NVMe SSD is detected.

```
ubuntu@ubuntu-desktop:~$ lsblk /dev/nvme0n1
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
nvme0n1     259:0    0 119.2G  0 disk 
```

4. Write the downloaded Orange Pi 5 image to your NVMe drive. The above example shows my NVMe as `/dev/nvme0n1`.

```
xz -dc ubuntu-22.04.2-preinstalled-desktop-arm64-orangepi5.img.xz | sudo dd of=/dev/nvme0n1 bs=4k
sync
```

## Install Ubuntu onto your eMMC from Linux

1. Boot from an SD Card.
2. Download the latest Orange Pi 5B image from GitHub.
3. Check if your eMMC is detected.

```
ubuntu@ubuntu-desktop:~$ lsblk /dev/mmcblk0
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
mmcblk0     179:0    0  58.2G  0 disk 
```

4. Write the downloaded Orange Pi 5B image to your eMMC drive. The above example shows my eMMC as `/dev/mmcblk0`.

```
xz -dc ubuntu-22.04.2-preinstalled-desktop-arm64-orangepi5b.img.xz | sudo dd of=/dev/mmcblk0 bs=4k
sync
```

## PCIe WiFi 6.0 Module (AP6275P)

This guide shows how to enable the official Orange Pi5 PCIe WiFi 6.0 module (AP6275P).

1. Install the WiFi module into the M.2 slot.
2. Boot from an SD Card with the latest os version.
3. Enable the device tree overlay.

```
sudo sed -i 's/overlays=/overlays=wifi-ap6275p /g' /boot/firmware/ubuntuEnv.txt
```

4. Reboot.

## Known issues

- The onboard microphone does not work.
- Using the HDMI and USB-C display port simultaneously can lead to strange and unexpected behavior.
