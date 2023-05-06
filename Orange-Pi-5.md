
## Boot from USB, NVMe, or SATA SSD

Booting directly from a USB, NVMe or SATA SSD requires flashing U-Boot to the SPI.

For a **NVMe** SSD, please use the below comand:
```
sudo dd if=/lib/u-boot-orangepi-rk3588/rkspi_loader.img of=/dev/mtdblock0 conv=notrunc
```

For a **SATA** SSD, please use the below comands:
```
sudo dd if=/lib/u-boot-orangepi-rk3588/rkspi_loader_sata.img of=/dev/mtdblock0 conv=notrunc 
sudo sed -i 's/overlays=/overlays=ssd-sata/g' /boot/firmware/ubuntuEnv.txt
```

## PCIe WiFi 6.0 Module (AP6275P)

This guide shows how to enable the official Orange Pi5 PCIe WiFi 6.0 module (AP6275P).

1. Install the WiFi module into the M.2 slot and boot the sd card with the latest os version.
2. Open a terminal and enable the device tree overlay with the below command:
```
sudo sed -i 's/overlays=/overlays=wifi-ap6275p/g' /boot/firmware/ubuntuEnv.txt
```
3. Reboot.

## Gstreamer Video Playback

Gstreamer player can be used to play various forms of media; here is a simple example of video playback:

```bash
gst-play-1.0 --videosink=xvimagesink --audiosink=alsasink BigBuckBunny4k60fps.mp4
```

For more information about Gstreamer, please see the official user guide from the BSP [here](https://github.com/axlrose/rkdocs/blob/main/Linux/Multimedia/Rockchip_User_Guide_Linux_Gstreamer_EN.pdf).

