Booting directly from a USB or SATA SSD requires flashing U-Boot to the SPI. 

### Preparation
1. Download the latest release for your device from [here](https://github.com/Joshua-Riek/ubuntu-orange-pi5). 
2. Flash it to a microSD card with a tool like [Balena Ether](https://www.balena.io/etcher).
3. Install the NVMe drive.

### Update the SPI firmware
1. Boot with the microSD card.
2. Flash the SPI bootloader by running the below command.
```
sudo dd if=/usr/lib/u-boot-orangepi-rk3588/rkspi_loader_sata.img of=/dev/mtdblock0 conv=notrunc
```
3. Enable the SATA SSD device tree overlay with the below command. 
```
echo "overlays=ssd-sata" | sudo tee /boot/firmware/overlays.txt
```