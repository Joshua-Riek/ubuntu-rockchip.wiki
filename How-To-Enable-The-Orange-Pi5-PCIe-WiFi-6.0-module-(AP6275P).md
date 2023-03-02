1. Install the WiFi module into the M.2 slot and boot the sd card with the latest os version.
2. Open a terminal and enable the device tree overlay with the below command.
```
echo "fdt_overlays=rk3588-ssd-sata.dtbo" | sudo tee /boot/firmware/overlays.txt
```
3. Reboot the system.
4. Now you can search for WiFi and Bluetooth connections. 


