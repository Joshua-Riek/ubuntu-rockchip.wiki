Booting directly from a USB or SATA SSD requires flashing U-Boot to the SPI. 

This can be done by opening a terminal and entering the below commands:
```
sudo dd if=/usr/share/orangepi/rkspi_loader_sata.img of=/dev/mtdblock0 conv=notrunc 
echo "fdt_overlays=rk3588-ssd-sata.dtbo" | sudo tee /boot/firmware/overlays.txt
```