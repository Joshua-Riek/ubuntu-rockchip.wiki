# Changing the Linux boot parameters

If your application or configuration requires specific arguments, you can simply modify the file `/etc/kernel/cmdline` and use the u-boot-update utility to update the `/boot/extlinux/extlinux.conf` file. 
```
```

 1. Open the kernel file for u-boot-update.
 ```
 sudo nano /etc/kernel/cmdline
 ```
2. Run the u-boot-update command to update /boot/extlinux/extlinux.conf.

### Completing the Update
After updating the Linux kernel boot arguments, run the u-boot-update utility to update the bootargs passed the Linux kernel on the next reboot. 

```
ubuntu@kria:~$ sudo u-boot-update
```

## Modify Device Tree Overlays
 1. Open the configuration file for u-boot-update.
 ```
 sudo nano /etc/default/u-boot
 ```
2. Use the U_BOOT_FDT_OVERLAYS option to specify the device tree overlay.
```
U_BOOT_FDT_OVERLAYS="device-tree/rockchip/overlay/rk3588-i2c0-m1.dtbo"
```
3. Run the u-boot-update command to update /boot/extlinux/extlinux.conf.
```
sudo u-boot-update
```
4. Reboot your device to apply the changes.

## Modify Device Tree
 1. Open the configuration file for u-boot-update.
 ```
 sudo nano /etc/default/u-boot
 ```
2. Use the U_BOOT_FDT option to specify the device tree.
```
U_BOOT_FDT="device-tree/rockchip/overlay/rk3588s-orangepi-5.dtb"
```
3. Run the u-boot-update command to update /boot/extlinux/extlinux.conf.
```
sudo u-boot-update
```
4. Reboot your device to apply the changes.
