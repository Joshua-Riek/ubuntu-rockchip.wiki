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



## Connect to the Turing RK1 through BMC 

On the BMC use microcom to connect 
```
microcom -s 115200 /dev/ttySX
```

Slot number to devnode:
| Slot   | Devnode      |
| ------ | ------------ |
| Slot 1 | `/dev/ttyS2` |
| Slot 2 | `/dev/ttyS1` |
| Slot 3 | `/dev/ttyS4` |
| Slot 4 | `/dev/ttyS5` |