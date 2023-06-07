## Install the bootloader to the SPI NOR flash

Booting directly from a USB or NVMe requires flashing U-Boot to the SPI.

1. Boot from an SD Card or eMMC module on the Rock 5B.
2. Write the bootloader to the SPI NOR flash.
```
sudo dd if=/lib/u-boot-radxa-rk3588/rkspi_loader.img of=/dev/mtdblock0 conv=notrunc
sync
```

## Install Ubuntu onto your NVMe SSD from Linux

1. Boot from an SD Card with your NVMe SSD attached.
2. Download the latest Rock 5B image from GitHub.
3. Check if your NVMe SSD is detected.
```
ubuntu@ubuntu-desktop:~$ lsblk /dev/nvme0n1
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
nvme0n1     259:0    0 119.2G  0 disk 
```

4. Write the downloaded Rock 5B image to your NVMe drive. The above example shows my NVMe as `/dev/nvme0n1`.
```
xz -dc ubuntu-22.04.2-preinstalled-desktop-arm64-rock5b.img.xz | sudo dd of=/dev/nvme0n1 bs=4k
sync
```

## Install Ubuntu onto your eMMC from Linux

1. Boot from an SD Card.
2. Download the latest Rock 5B image from GitHub.
3. Check if your eMMC is detected.

```
ubuntu@ubuntu-desktop:~$ lsblk /dev/mmcblk0
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
mmcblk0     179:0    0  58.2G  0 disk 
```

4. Write the downloaded Rock 5B image to your eMMC drive. The above example shows my eMMC as `/dev/mmcblk0`.

```
xz -dc ubuntu-22.04.2-preinstalled-desktop-arm64-rock5b.img.xz | sudo dd of=/dev/mmcblk0 bs=4k
sync
```