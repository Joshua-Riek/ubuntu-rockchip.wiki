<img src="https://i.imgur.com/0AMouyF.png" width="400"/>


## Install Ubuntu onto your eMMC from Linux

1. Insert an eMMC module.
2. Boot from an SD Card.
3. Download the latest ROCK 5A image from GitHub.
4. Check if your eMMC is detected.

```
ubuntu@ubuntu-desktop:~$ lsblk /dev/mmcblk0
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
mmcblk0     179:0    0  58.2G  0 disk 
```

5. Write the downloaded ROCK 5A image to your eMMC.

```
xz -dc ubuntu-22.04.2-preinstalled-desktop-arm64-rock5a.img.xz | sudo dd of=/dev/mmcblk0 bs=4k
sync
```
