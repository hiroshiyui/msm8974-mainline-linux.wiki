# Preliminaries

* [Qualcomm Snapdragon 800](https://www.qualcomm.com/smartphones/products/8-series/snapdragon-processors-800) MSM8974 is compatible with ARMv7 ISA.
* ARMv7 is 32-bit architecture (aarch32).

# Load default kernel config

```bash
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- defconfig
```

# Build kernel

```bash
make -j8 ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- zImage dtbs modules
```

# References
* [Booting the Mainline Linux Kernel on Qualcomm Devices | Blog | Linaro](https://www.linaro.org/blog/let-s-boot-the-mainline-linux-kernel-on-qualcomm-devices/)