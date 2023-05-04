Booting directly from a USB, NVMe or SATA SSD requires flashing U-Boot to the SPI.

For a **NVMe** SSD, please use the below comand:
```
sudo dd if=/lib/u-boot-orangepi-rk3588/rkspi_loader.img of=/dev/mtdblock0 conv=notrunc
```

For a **SATA** SSD, please use the below comands:
```
sudo dd if=/lib/u-boot-orangepi-rk3588/rkspi_loader_sata.img of=/dev/mtdblock0 conv=notrunc 
echo "overlays=ssd-sata" | sudo tee /boot/firmware/overlays.txt
sudo sed -i 's/overlays=/overlays=ssd-sata/g' /boot/firmware/ubuntuEnv.txt
```
