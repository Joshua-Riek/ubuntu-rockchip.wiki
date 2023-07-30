<img src="https://i.imgur.com/sh2Cey9.png" width="400"/>

## Install Ubuntu onto your eMMC from Linux

1. Boot from an SD Card.
2. Download the latest NanoPi R6S image from GitHub.
3. Check if your eMMC is detected.

```
ubuntu@ubuntu-desktop:~$ lsblk /dev/mmcblk0
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
mmcblk2     179:0    0  58.2G  0 disk 
```

5. Write the downloaded NanoPi R6S image to your eMMC.

```
xz -dc ubuntu-22.04.2-preinstalled-desktop-arm64-nanopi-r6s.img.xz | sudo dd of=/dev/mmcblk0 bs=4k
sync
```
