## Install the bootloader to the SPI NOR flash

Booting directly from a USB, NVMe, or SATA SSD requires installing U-Boot to the SPI.

1. Boot from an SD Card or eMMC module on the Rock 5B.
2. Write the bootloader to the SPI NOR flash.
```
sudo dd if=/lib/u-boot-radxa-rk3588/rkspi_loader.img of=/dev/mtdblock0 conv=notrunc
sync
```

## Install Ubuntu onto your NVMe SSD from Linux

1. Boot from SD Card or eMMC module on the Rock 5B with NVMe SSD attached.
2. Download the latest Rock 5B image from GitHub on your Rock 5B.
3. Check if your NVMe SSD is detected.
```
ubuntu@ubuntu-desktop:~$ lsblk
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
mtdblock0    31:0    0    16M  0 disk 
mmcblk1     179:0    0 119.4G  0 disk 
├─mmcblk1p1 179:1    0   512M  0 part /boot/firmware
└─mmcblk1p2 179:2    0 118.9G  0 part /
nvme0n1     259:0    0 119.2G  0 disk 
└─nvme0n1p1 259:1    0 119.2G  0 part 
```

4. Write the downloaded Rock 5B image to your NVMe drive. My NVMe is shown as `/dev/nvme0n1` in the above example.
```
xz -dc ubuntu-22.04.2-preinstalled-desktop-arm64-rock5b.img.xz | sudo dd of=/dev/nvme0n1 bs=4k
```