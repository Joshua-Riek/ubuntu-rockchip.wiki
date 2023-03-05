1. Add the below content to the file `/etc/apt/preferences.d/rockchip-multimedia-ppu`
```
Package: *
Pin: release o=LP-PPA-liujianfeng1994-rockchip-multimedia
Pin-Priority: 10

Package: kodi*
Pin: release o=LP-PPA-liujianfeng1994-rockchip-multimedia
Pin-Priority: 1001
```
2. Add ppa and install packages
```
sudo add-apt-repository -y ppa:liujianfeng1994/rockchip-multimedia
sudo apt-get update
sudo apt-get install -y kodi
```
3. Reboot the system
```
sudo reboot now
```
4. Select `Kodi Wayland` in the bottom right-hand corner menu at the login screen.
5. Now login using the password ubuntu. Kodi should now load.
6. From within Kodi goto Settings -> Player -> Videos goto the bottom left corner of the screen and change it from Standard to Expert.
7. From within Kodi goto Settings -> Player -> Videos, Playback, and change Adjust display refresh rate to "On start/stop"
8. From within Kodi goto Settings -> Player -> Videos, Processing, enable "Allow using DRM PRIME decoder" and "Allow hardware acceleration with DRM PRIME". And set "PRIME Render Method" to "Direct To Plane"
9. During video playback, press ‘o’ on the keyboard, and it should show Video decoder: ff-hevc_rkmpp-drm_prime (HW)





 