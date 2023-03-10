Gstreamer player can be used to play various forms of media; here is a simple example of video playback:

```bash
gst-play-1.0 --videosink=xvimagesink --audiosink=alsasink BigBuckBunny4k60fps.mp4
```

The official Gstreamer documentation says *"there should be no lag when playing videos at 4K 30FPS, but there is lagging when playing 4K 60FPS"*. I have not seen any lag in my testing when playing videos at 4K 60FPS.

For more information about Gstreamer, please see the official user guide from the BSP [here](https://github.com/axlrose/rkdocs/blob/main/Linux/Multimedia/Rockchip_User_Guide_Linux_Gstreamer_EN.pdf).
