# Load default kernel config

```bash
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- defconfig
```

# Build kernel

```bash
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi-
```

# References
* [Booting the Mainline Linux Kernel on Qualcomm Devices | Blog | Linaro](https://www.linaro.org/blog/let-s-boot-the-mainline-linux-kernel-on-qualcomm-devices/)