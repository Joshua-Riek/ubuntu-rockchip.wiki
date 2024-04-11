# Changing the Linux Boot Parameters

If your application or configuration requires specific arguments, you can simply modify the file `/etc/kernel/cmdline` and use the u-boot-update utility to update the extlinux configuration file. 
```bash
ubuntu@ubuntu:~$ sudo nano /etc/kernel/cmdline
```

After updating the Linux kernel boot arguments, run the u-boot-update utility to update the bootargs passed the Linux kernel on the next reboot. 

```bash
ubuntu@ubuntu:~$ sudo u-boot-update
```

# Using a Device Tree Overlay

If you need to load a device tree overlay, you can use the u-boot-update utility and open the file `/etc/default/flash-kernel`. Modify the variable `U_BOOT_FDT_OVERLAYS` with your device tree overlay as shown in the example below:
```bash
U_BOOT_FDT_OVERLAYS="device-tree/rockchip/overlay/rk3588-i2c0-m1.dtbo"
```
After updating the device tree overlay variable, run the u-boot-update utility to update the overlay to be loaded on the next reboot. 
```bash
ubuntu@ubuntu:~$ sudo u-boot-update
```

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
