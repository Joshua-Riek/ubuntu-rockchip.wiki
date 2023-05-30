
## Install the bootloader to the SPI NOR flash

Booting directly from a USB, NVMe, or SATA SSD requires installing U-Boot to the SPI.

```
sudo dd if=/lib/u-boot-radxa-rk3588/rkspi_loader.img of=/dev/mtdblock0 conv=notrunc
```
