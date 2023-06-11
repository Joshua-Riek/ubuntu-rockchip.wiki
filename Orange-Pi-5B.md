## Install Ubuntu onto your eMMC from Linux

1. Boot from an SD Card.
2. Download the latest Orange Pi 5 Plus image from GitHub.
3. Check if your eMMC is detected.

```
ubuntu@ubuntu-desktop:~$ lsblk /dev/mmcblk0
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
mmcblk0     179:0    0  58.2G  0 disk 
```

5. Write the downloaded Orange Pi 5B image to your eMMC.

```
xz -dc ubuntu-22.04.2-preinstalled-desktop-arm64-orangepi5b.img.xz | sudo dd of=/dev/mmcblk0 bs=4k
sync
```

## Known issues

- The onboard microphone does not work.
- Sound from the USB-C display port is not working.
- Using the HDMI and USB-C display port simultaneously can lead to strange and unexpected behavior.
