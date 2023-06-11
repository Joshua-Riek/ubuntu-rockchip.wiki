## Install Ubuntu onto your eMMC from Linux

1. Boot from an SD Card.
2. Download the latest NanoPC T6 image from GitHub.
3. Check if your eMMC is detected.

```
ubuntu@ubuntu-desktop:~$ lsblk /dev/mmcblk2
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
mmcblk2     179:0    0  58.2G  0 disk 
```

5. Write the downloaded NanoPC T6 image to your eMMC.

```
xz -dc ubuntu-22.04.2-preinstalled-desktop-arm64-nanopct6.img.xz | sudo dd of=/dev/mmcblk2 bs=4k
sync
```
