WIP

BMC:
```
tpi usb -n 4 -m host
tpi advanced -n 4 recovery
```

Host PC:
```
sudo rkdeveloptool db MiniLoaderAll.bin 
sudo rkdeveloptool wl 0x0 ubuntu-22.04.3-preinstalled-server-arm64-turing-rk1.img
sudo rkdeveloptool rd
```