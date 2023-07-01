![](https://i.imgur.com/m3IVuBf.png)

## Install the bootloader to the SPI NOR flash

Booting directly from a USB or NVMe requires flashing U-Boot to the SPI.

1. Boot from an SD Card.
2. Write the bootloader to the SPI NOR flash.

```
sudo dd if=/lib/u-boot-orangepi-rk3588/rkspi_loader.img of=/dev/mtdblock0 conv=notrunc
sync
```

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

## Install Ubuntu onto your NVMe from Linux

1. Insert an NVMe SSD.
2. Boot from an SD Card.
3. Download the latest Orange Pi 5 image from GitHub.
4. Check if your NVMe SSD is detected.

```
ubuntu@ubuntu-desktop:~$ lsblk /dev/nvme0n1
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
nvme0n1     259:0    0 119.2G  0 disk 
```

5. Write the downloaded Orange Pi 5 image to your NVMe drive.

```
xz -dc ubuntu-22.04.2-preinstalled-desktop-arm64-orangepi5.img.xz | sudo dd of=/dev/nvme0n1 bs=4k
sync
```
## PCIe WiFi 6.0 module (AP6275P)

1. Enable the device tree overlay.

```
sudo sed -i 's/overlays=/overlays=ap6275p /g' /boot/firmware/ubuntuEnv.txt
```

## Known issues

- The onboard microphone does not work.
- Sound from the USB-C display port is not working.
- Using the HDMI and USB-C display port simultaneously can lead to strange and unexpected behavior.
