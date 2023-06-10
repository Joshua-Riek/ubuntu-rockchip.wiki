
## Install Ubuntu onto your eMMC from Linux

1. Insert an eMMC module.
2. Boot from an SD Card.
3. Download the latest Indiedroid Nova image from GitHub.
4. Check if your eMMC is detected.

```
ubuntu@ubuntu-desktop:~$ lsblk /dev/mmcblk0
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
mmcblk0     179:0    0  58.2G  0 disk 
```

5. Write the downloaded Indiedroid Nova image to your eMMC.

```
xz -dc ubuntu-22.04.2-preinstalled-desktop-arm64-indiedroid-nova.img.xz | sudo dd of=/dev/mmcblk0 bs=4k
sync
```

## Known Issues
- The USB-C display port on the does not work
- The device tree on this device is an absolute mess
 