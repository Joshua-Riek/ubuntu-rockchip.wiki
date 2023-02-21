## Build Requirements

If using a Ubuntu 20.04 host machine, install the below packages:

```
sudo apt-get install -y build-essential gcc-aarch64-linux-gnu bison \
qemu-user-static qemu-system-arm qemu-efi u-boot-tools binfmt-support \
debootstrap flex libssl-dev bc rsync kmod cpio xz-utils fakeroot parted \
udev dosfstools uuid-runtime git-lfs python
```

If using a Ubuntu 22.04 host machine, install the below packages:

```
sudo apt-get install -y build-essential gcc-aarch64-linux-gnu bison \
qemu-user-static qemu-system-arm qemu-efi u-boot-tools binfmt-support \
debootstrap flex libssl-dev bc rsync kmod cpio xz-utils fakeroot parted \
udev dosfstools uuid-runtime git-lfs python3 python-is-python3
```

## Build Ubuntu Image

Clone the repository and enter the directory:

```
git clone https://github.com/Joshua-Riek/ubuntu-orange-pi5.git
cd ubuntu-orange-pi5
```

To build a Ubuntu 20.04 image, use the below command:

```
sudo ./build.sh focal
```

To build a Ubuntu 22.04 image, use the below command:

```
sudo ./build.sh jammy
```

