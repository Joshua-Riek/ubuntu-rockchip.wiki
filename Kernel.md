## Install Required Packages

Please install the below packages before compiling the kernel.
```bash
sudo apt-get install -y build-essential gcc-aarch64-linux-gnu bison \
qemu-user-static qemu-system-arm qemu-efi u-boot-tools binfmt-support \
debootstrap flex libssl-dev bc rsync kmod cpio xz-utils fakeroot parted \
udev dosfstools uuid-runtime git-lfs device-tree-compiler python2 python3 \
python-is-python3 fdisk bc
```

## Compile the Linux Kernel

1. Clone the Linux Kernel repository.
```bash
git clone -b linux-5.10-gen-rkr6 https://github.com/Joshua-Riek/linux-rockchip.git
```
2. Build as a deb package.
```bash
cd linux-rockchip
make CROSS_COMPILE=aarch64-linux-gnu- ARCH=arm64 rockchip_linux_defconfig
make KBUILD_IMAGE="arch/arm64/boot/Image" CROSS_COMPILE=aarch64-linux-gnu- ARCH=arm64 -j "$(nproc)" bindeb-pkg
```

## Freeze Kernel Updates

1. Mark the kernel packages to be held.
```bash
sudo apt-mark hold linux-image-5.10.160-rockchip linux-headers-5.10.160-rockchip
```