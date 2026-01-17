# Preliminaries

* [Qualcomm Snapdragon 800](https://www.qualcomm.com/smartphones/products/8-series/snapdragon-processors-800) MSM8974 is compatible with ARMv7 ISA.
* ARMv7 is 32-bit architecture (aarch32).

# Load working kernel config

```bash
wget -c https://gitlab.postmarketos.org/postmarketOS/pmaports/-/blob/master/device/testing/linux-postmarketos-qcom-msm8974/config-postmarketos-qcom-msm8974.armv7 && \
cp -nf config-postmarketos-qcom-msm8974.armv7 .config
```

# Customizing kernel config for Xperia Z3 Compact (aries)

These configurations should be enabled for enablement of serial console:

    * `CONFIG_DEBUG_LL=y`
    * `CONFIG_DEBUG_QCOM_UARTDM=y`
    * `CONFIG_EARLY_PRINTK=y`

# Build kernel

```bash
make -j8 ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- zImage dtbs modules
```

# Merge kernel with Xperia Z3 Compact (aries) DTB

```bash
cat arch/arm/boot/zImage arch/arm/boot/dts/qcom/qcom-msm8974pro-sony-xperia-shinano-aries.dtb > zImage-dtb
```

# Try to boot the built kernel

```bash
fastboot boot zImage-dtb --cmdline "console=ttyMSM0,115200n8 earlyprintk clk_ignore_unused pd_ignore_unused"
```

Connect [serial console](https://developer.sony.com/open-source/aosp-on-xperia-open-devices/guides/access-uart-ports) for watching booting messages:

```bash
minicom -D /dev/ttyUSB0 -b 115200
```

# References
* [Booting the Mainline Linux Kernel on Qualcomm Devices | Blog | Linaro](https://www.linaro.org/blog/let-s-boot-the-mainline-linux-kernel-on-qualcomm-devices/)