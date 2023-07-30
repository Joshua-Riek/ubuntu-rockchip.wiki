<img src="https://i.imgur.com/0BtXvW5.png" width="400"/>

## Install the bootloader to the SPI NOR flash

Booting directly from a USB or NVMe requires flashing U-Boot to the SPI.

1. Boot from an SD Card.
2. Write the bootloader to the SPI NOR flash.

```
sudo dd if=/lib/u-boot-orangepi-rk3588/rkspi_loader.img of=/dev/mtdblock0 conv=notrunc
sync
```

## Install Ubuntu onto your NVMe from Linux

1. Insert an NVMe SSD.
2. Boot from an SD Card.
3. Download the latest Orange Pi 5 Plus image from GitHub.
4. Check if your NVMe SSD is detected.

```
ubuntu@ubuntu-desktop:~$ lsblk /dev/nvme0n1
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
nvme0n1     259:0    0 119.2G  0 disk 
```

5. Write the downloaded Orange Pi 5 Plus image to your NVMe drive. The above example shows my NVMe as `/dev/nvme0n1`.

```
xz -dc ubuntu-22.04.2-preinstalled-desktop-arm64-orangepi-5-plus.img.xz | sudo dd of=/dev/nvme0n1 bs=4k
sync
```

## Install Ubuntu onto your eMMC from Linux

1. Insert an eMMC module.
2. Boot from an SD Card.
3. Download the latest Orange Pi 5 Plus image from GitHub.
4. Check if your eMMC is detected.

```
ubuntu@ubuntu-desktop:~$ lsblk /dev/mmcblk0
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
mmcblk0     179:0    0  58.2G  0 disk 
```

5. Write the downloaded Orange Pi 5 Plus image to your eMMC.

```
xz -dc ubuntu-22.04.2-preinstalled-desktop-arm64-orangepi-5-plus.img.xz | sudo dd of=/dev/mmcblk0 bs=4k
sync
```

## Known issues

- The onboard microphone does not work.
