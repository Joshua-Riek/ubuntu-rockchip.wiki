This guide shows how to enable the official Orange Pi5 PCIe WiFi 6.0 module (AP6275P).

1. Install the WiFi module into the M.2 slot and boot the sd card with the latest os version.
2. Open a terminal and enable the device tree overlay with the below command.
```
sudo sed -i 's/overlays=/overlays=wifi-ap6275p/g' /boot/firmware/ubuntuEnv.txt
```
3. Reboot.

