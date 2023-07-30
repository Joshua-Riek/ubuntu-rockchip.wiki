<img src="https://i.imgur.com/PlNea12.png" width="400"/>

## Install Ubuntu onto your eMMC from Linux

1. Boot from an SD Card.
2. Download the latest NanoPi R6C image from GitHub.
3. Check if your eMMC is detected.

```
ubuntu@ubuntu-desktop:~$ lsblk /dev/mmcblk0
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
mmcblk2     179:0    0  58.2G  0 disk 
```

5. Write the downloaded NanoPi R6C image to your eMMC.

```
xz -dc ubuntu-22.04.2-preinstalled-desktop-arm64-nanopi-r6c.img.xz | sudo dd of=/dev/mmcblk0 bs=4k
sync
```
