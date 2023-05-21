
## Configure Kernel cmdline
1. Open the `ubuntuEnv.txt` file: Usually in the `/boot/firmware/` directory. You can use a text editor like nano to open the file.
```
sudo nano /boot/extlinux/extlinux.conf
```
2. Add or modify the `bootargs=` line to include your desired parameters. It usually looks like this:
```
bootargs=root=UUID=175a64cf-c4ed-40af-8219-664e04c64c19 rootfstype=ext4 rootwait rw console=ttyS2,1500000 console=tty1 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 systemd.unified_cgroup_hierarchy=0 
```
3. Save the changes and exit the editor. Press `ctrl+s` to save the file, then press `ctrl+x` to exit.
4. Reboot your device to apply the changes.

## Gstreamer Video Playback

Gstreamer player can be used to play various forms of media; here is a simple example of video playback:

```bash
gst-play-1.0 --videosink=xvimagesink --audiosink=alsasink BigBuckBunny4k60fps.mp4
```

For more information about Gstreamer, please see the official user guide from the BSP [here](https://github.com/axlrose/rkdocs/blob/main/Linux/Multimedia/Rockchip_User_Guide_Linux_Gstreamer_EN.pdf).

