## Modify the Kernel Command Line

1. Open the `ubuntuEnv.txt` file: Usually in the `/boot/firmware/` directory. You can use a text editor like nano to open the file.
```
sudo nano /boot/firmware/ubuntuEnv.txt
```
2. Add or modify the `bootargs=` line to include your desired parameters. It usually looks like this:
```
bootargs=root=UUID=175a64cf-c4ed-40af-8219-664e04c64c19 rootfstype=ext4 rootwait rw console=ttyS2,1500000 console=tty1 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 systemd.unified_cgroup_hierarchy=0 
```
3. Save the changes and exit the editor. Press `ctrl+s` to save the file, then press `ctrl+x` to exit.
4. Reboot your device to apply the changes.
