Booting directly from a USB, NVMe, or SATA device requires flashing U-Boot to the SPI.

Flashable OS images already include U-Boot, so manually flashing U-Boot is unnecessary for SD Card installs.

### Flash NVMe Bootloader to SPI

```
sudo dd if=/lib/u-boot-orangepi-rk3588/rkspi_loader.img of=/dev/mtdblock0 conv=notrunc 
```

### Flash SATA Bootloader to SPI

```
sudo dd if=/lib/u-boot-orangepi-rk3588/rkspi_loader_sata.img of=/dev/mtdblock0 conv=notrunc 
echo "overlays=ssd-sata" | sudo tee /boot/firmware/overlays.txt
```