Booting directly from a USB or NVMe SSD requires flashing U-Boot to the SPI. 

This can be done by opening a terminal and entering the below command:
```
sudo dd if=/usr/share/orangepi/rkspi_loader.img of=/dev/mtdblock0 conv=notrunc
```