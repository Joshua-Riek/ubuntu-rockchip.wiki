This guide shows how to install and configure OBS Studio.

1. Add the below content to the file `/etc/apt/preferences.d/rockchip-multimedia-ppu`.
```
Package: *
Pin: release o=LP-PPA-liujianfeng1994-rockchip-multimedia
Pin-Priority: 10

Package: obs*
Pin: release o=LP-PPA-liujianfeng1994-rockchip-multimedia
Pin-Priority: 1001

Package: libobs*
Pin: release o=LP-PPA-liujianfeng1994-rockchip-multimedia
Pin-Priority: 1001
```
2. Add ppa and install packages
```
sudo add-apt-repository -y ppa:liujianfeng1994/rockchip-multimedia
sudo apt-get update
sudo apt-get install -y obs-studio obs-gstreamer qtwayland5
```
3. Add required environment variables 
```
echo "PAN_MESA_DEBUG=gl3" | sudo tee -a /etc/environment
echo "QT_QPA_PLATFORM=wayland" | sudo tee -a /etc/environment
source /etc/environment
```
4. Open OBS Stuido.
5. From within OBS Studio goto File -> Settings -> Output, and under the dropdown box labeled Output Mode, select Advanced.
6. Under the Streaming tab click the Encoder dropdown box and select GStreamer Encoder H.264.
7. Under the Recording tab click the Encoder dropdown box and select GStreamer Encoder H.265.
8. Click apply to save your changes.