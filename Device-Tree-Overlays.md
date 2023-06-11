## Specify Device Tree Overlays

1. Open the `ubuntuEnv.txt` file: Usually in the `/boot/firmware/` directory. You can use a text editor like nano to open the file.
```
sudo nano /boot/firmware/ubuntuEnv.txt
```
2. Add or modify the `overlays=` line to include your desired overlay. Below is an example using two overlays for the Rock 5B.
```
overlays=rock-5b-radxa-display-8hd rock-5b-radxa-camera-4k
```
3. Save the changes and exit the editor. Press ctrl+s to save the file, then press ctrl+x to exit.
4. Reboot your device to apply the changes.