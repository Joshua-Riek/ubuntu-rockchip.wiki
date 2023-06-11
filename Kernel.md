## Compile the Linux Kernel

1. Clone the Linux Kernel repository.
```bash
git clone -b linux-5.10-gen-rkr4 https://github.com/Joshua-Riek/linux-rockchip.git
```
2. Compile as a debian package.
```bash
cd linux-rockchip
dpkg-buildpackage -a "$(cat debian/arch)" -d -b -nc -uc

```
