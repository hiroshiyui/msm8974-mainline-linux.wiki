# Preliminaries

## MSM8974

* [Qualcomm Snapdragon 800](https://www.qualcomm.com/smartphones/products/8-series/snapdragon-processors-800) MSM8974 is compatible with ARMv7 ISA.
* ARMv7 is 32-bit architecture (aarch32).

## lk2nd

* PBL <- S1BOOT (Stage 1 Bootloader)
* SBL <- LK (Qualcomm Little Kernel, Stage 2 Bootloader, originally designed for loading Android boot image) (aka _lk1st_)
* lk2nd <- Fake boot image for LK, as a _seondary-of-seondary_ bootloader, resides at the very first area of boot partition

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
minicom -D /dev/ttyUSB0 -b 115200 -C minicom.cap.$(date +%s).txt
```

```
[20020] fastboot: download:00810000
[20270] fastboot: boot
[20270] qcom,msm-id entry not found
[20270] Only one appended non-skales DTB, select it.
[20280] Updating device tree: start
[20280] Custom CPU enable-method detected, skipping SMP spin table
[20290] Updating device tree: done
[20290] booting linux @ 0x8000, ramdisk @ 0x2000000 (0), tags/device tree @ 0x1e00000
[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Linux version 6.15.2-gf7c9f0096fe1 (yhh@nanami) (arm-linux-gnueabi-gcc (Debian 15.2.0-7) 15.2.0, GNU ld (GNU Binutils for Debian) 2.45.50.20251209) #9 SMP PREEMPT Sat Jan 17 09:09:06 CST 2026
[    0.000000] CPU: ARMv7 Processor [512f06f1] revision 1 (ARMv7), cr=10c5787d
[    0.000000] CPU: div instructions available: patching division code
[    0.000000] CPU: PIPT / VIPT nonaliasing data cache, PIPT instruction cache
[    0.000000] OF: fdt: Machine model: Sony Xperia Z3 Compact
[    0.000000] printk: legacy bootconsole [earlycon0] enabled
[    0.000000] Memory policy: Data cache writealloc
[    0.000000] cma: Reserved 256 MiB at 0x70000000
[    0.000000] Zone ranges:
[    0.000000]   Normal   [mem 0x0000000000000000-0x000000002fffffff]
[    0.000000]   HighMem  [mem 0x0000000030000000-0x000000007fffffff]
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000000000000-0x0000000007ffffff]
[    0.000000]   node   0: [mem 0x0000000008000000-0x000000000fefffff]
[    0.000000]   node   0: [mem 0x000000000ff00000-0x000000007fffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000000000000-0x000000007fffffff]
[    0.000000] OF: reserved mem: 0x08000000..0x0d0fffff (82944 KiB) nomap non-reusable mpss@8000000
[    0.000000] OF: reserved mem: 0x0d100000..0x0d1fffff (1024 KiB) nomap non-reusable mba@d100000
[    0.000000] OF: reserved mem: 0x0d200000..0x0dbfffff (10240 KiB) nomap non-reusable wcnss@d200000
[    0.000000] OF: reserved mem: 0x0dc00000..0x0f4fffff (25600 KiB) nomap non-reusable adsp@dc00000
[    0.000000] OF: reserved mem: 0x0f500000..0x0f9fffff (5120 KiB) nomap non-reusable memory@f500000
[    0.000000] OF: reserved mem: 0x0fa00000..0x0fbfffff (2048 KiB) nomap non-reusable smem@fa00000
[    0.000000] OF: reserved mem: 0x0fc00000..0x0fd5ffff (1408 KiB) nomap non-reusable memory@fc00000
[    0.000000] OF: reserved mem: 0x0fd60000..0x0fd7ffff (128 KiB) nomap non-reusable memory@fd60000
[    0.000000] OF: reserved mem: 0x0fd80000..0x0fefffff (1536 KiB) nomap non-reusable rmtfs@fd80000
[    0.000000] percpu: Embedded 19 pages/cpu s46028 r8192 d23604 u77824
[    0.000000] Kernel command line: console=ttyMSM0,115200n8 earlyprintk clk_ignore_unused pd_ignore_unused
[    0.000000] printk: log buffer data + meta data: 131072 + 409600 = 540672 bytes
[    0.000000] Dentry cache hash table entries: 131072 (order: 7, 524288 bytes, linear)
[    0.000000] Inode-cache hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 524288
[    0.000000] mem auto-init: stack:off, heap alloc:off, heap free:off
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=4, Nodes=1
[    0.000000] ftrace: allocating 39278 entries in 116 pages
[    0.000000] ftrace: allocated 116 pages with 4 groups
[    0.000000] rcu: Preemptible hierarchical RCU implementation.
[    0.000000] 	Trampoline variant of Tasks RCU enabled.
[    0.000000] 	Rude variant of Tasks RCU enabled.
[    0.000000] 	Tracing variant of Tasks RCU enabled.
[    0.000000] rcu: RCU calculated value of scheduler-enlistment delay is 10 jiffies.
[    0.000000] RCU Tasks: Setting shift to 2 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=4.
[    0.000000] RCU Tasks Rude: Setting shift to 2 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=4.
[    0.000000] RCU Tasks Trace: Setting shift to 2 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=4.
[    0.000000] NR_IRQS: 16, nr_irqs: 16, preallocated irqs: 16
[    0.000000] rcu: srcu_init: Setting srcu_struct sizes based on contention.
[    0.000000] arch_timer: cp15 and mmio timer(s) running at 19.20MHz (virt/virt).
[    0.000000] clocksource: arch_sys_counter: mask: 0xffffffffffffff max_cycles: 0x46d987e47, max_idle_ns: 440795202767 ns
[    0.000001] sched_clock: 56 bits at 19MHz, resolution 52ns, wraps every 4398046511078ns
[    0.007983] Switching to timer-based delay loop, resolution 52ns
[    0.014215] Console: colour dummy device 80x30
[    0.018425] Calibrating delay loop (skipped), value calculated using timer frequency.. 38.40 BogoMIPS (lpj=192000)
[    0.028745] CPU: Testing write buffer coherency: ok
[    0.033590] pid_max: default: 32768 minimum: 301
[    0.038372] Mount-cache hash table entries: 2048 (order: 1, 8192 bytes, linear)
[    0.045503] Mountpoint-cache hash table entries: 2048 (order: 1, 8192 bytes, linear)
[    0.054455] CPU0: thread -1, cpu 0, socket 0, mpidr 80000000
[    0.059211] qcom_scm: convention: smc legacy
[    0.065249] Setting up static identity map for 0x100000 - 0x100060
[    0.070649] rcu: Hierarchical SRCU implementation.
[    0.075170] rcu: 	Max phase no-delay instances is 1000.
[    0.080863] Timer migration: 1 hierarchy levels; 8 children per group; 1 crossnode level
[    0.089591] smp: Bringing up secondary CPUs ...
[    0.094296] CPU1: thread -1, cpu 1, socket 0, mpidr 80000001
[    0.095948] CPU2: thread -1, cpu 2, socket 0, mpidr 80000002
[    0.097528] CPU3: thread -1, cpu 3, socket 0, mpidr 80000003
[    0.097977] smp: Brought up 1 node, 4 CPUs
[    0.118036] SMP: Total of 4 processors activated (153.60 BogoMIPS).
[    0.124251] CPU: All CPU(s) started in SVC mode.
[    0.129943] Memory: 1661680K/2097152K available (12288K kernel code, 1359K rwdata, 4352K rodata, 1024K init, 292K bss, 169928K reserved, 262144K cma-reserved, 1048576K highmem)
[    0.145433] devtmpfs: initialized
[    0.169227] VFP support v0.3: implementor 51 architecture 64 part 6f variant 2 rev 1
[    0.177042] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
[    0.185849] posixtimers hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.193317] futex hash table entries: 1024 (order: 4, 65536 bytes, linear)
[    0.205412] pinctrl core: initialized pinctrl subsystem
[    0.211616] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[    0.219591] DMA: preallocated 256 KiB pool for atomic coherent allocations
[    0.227408] thermal_sys: Registered thermal governor 'step_wise'
[    0.227524] cpuidle: using governor menu
[    0.236704] hw-breakpoint: Failed to enable monitor mode on CPU 0.
[    0.264132] /soc/usb@f9a55000: Fixed dependency cycle(s) with /soc/usb@f9a55000/ulpi/phy-0
[    0.271550] /soc/usb@f9a55000/ulpi/phy-0: Fixed dependency cycle(s) with /soc/usb@f9a55000
[    0.279766] /soc/etf@fc307000: Fixed dependency cycle(s) with /soc/funnel@fc31b000
[    0.287266] /soc/etf@fc307000: Fixed dependency cycle(s) with /soc/replicator@fc31c000
[    0.295226] /soc/tpiu@fc318000: Fixed dependency cycle(s) with /soc/replicator@fc31c000
[    0.303197] /soc/funnel@fc31a000: Fixed dependency cycle(s) with /soc/funnel@fc31b000
[    0.310955] /soc/funnel@fc31a000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.318811] /soc/funnel@fc31b000: Fixed dependency cycle(s) with /soc/etf@fc307000
[    0.326328] /soc/funnel@fc31b000: Fixed dependency cycle(s) with /soc/funnel@fc31a000
[    0.334212] /soc/replicator@fc31c000: Fixed dependency cycle(s) with /soc/etf@fc307000
[    0.342000] /soc/replicator@fc31c000: Fixed dependency cycle(s) with /soc/tpiu@fc318000
[    0.350008] /soc/replicator@fc31c000: Fixed dependency cycle(s) with /soc/etr@fc322000
[    0.357991] /soc/etr@fc322000: Fixed dependency cycle(s) with /soc/replicator@fc31c000
[    0.365899] /soc/etm@fc33c000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.373428] /soc/etm@fc33d000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.381010] /soc/etm@fc33e000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.388533] /soc/etm@fc33f000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.396093] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/funnel@fc31a000
[    0.403805] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/etm@fc33f000
[    0.411391] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/etm@fc33e000
[    0.418910] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/etm@fc33d000
[    0.426494] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/etm@fc33c000
[    0.445294] /soc/usb@f9a55000: Fixed dependency cycle(s) with /soc/usb@f9a55000/ulpi/phy-0
[    0.452715] /soc/usb@f9a55000/ulpi/phy-0: Fixed dependency cycle(s) with /soc/usb@f9a55000
[    0.461993] /soc/etf@fc307000: Fixed dependency cycle(s) with /soc/funnel@fc31b000
[    0.468621] /soc/etf@fc307000: Fixed dependency cycle(s) with /soc/replicator@fc31c000
[    0.476813] /soc/tpiu@fc318000: Fixed dependency cycle(s) with /soc/replicator@fc31c000
[    0.484780] /soc/funnel@fc31a000: Fixed dependency cycle(s) with /soc/funnel@fc31b000
[    0.492310] /soc/funnel@fc31a000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.500401] /soc/funnel@fc31a000: Fixed dependency cycle(s) with /soc/funnel@fc31b000
[    0.508095] /soc/etf@fc307000: Fixed dependency cycle(s) with /soc/funnel@fc31b000
[    0.515646] /soc/funnel@fc31b000: Fixed dependency cycle(s) with /soc/etf@fc307000
[    0.523251] /soc/funnel@fc31b000: Fixed dependency cycle(s) with /soc/funnel@fc31a000
[    0.531325] /soc/tpiu@fc318000: Fixed dependency cycle(s) with /soc/replicator@fc31c000
[    0.538968] /soc/etf@fc307000: Fixed dependency cycle(s) with /soc/replicator@fc31c000
[    0.546934] /soc/replicator@fc31c000: Fixed dependency cycle(s) with /soc/etf@fc307000
[    0.554749] /soc/replicator@fc31c000: Fixed dependency cycle(s) with /soc/tpiu@fc318000
[    0.562746] /soc/replicator@fc31c000: Fixed dependency cycle(s) with /soc/etr@fc322000
[    0.570758] /soc/replicator@fc31c000: Fixed dependency cycle(s) with /soc/etr@fc322000
[    0.578642] /soc/etr@fc322000: Fixed dependency cycle(s) with /soc/replicator@fc31c000
[    0.586753] /soc/etm@fc33c000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.594203] /soc/etm@fc33d000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.601715] /soc/etm@fc33e000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.609299] /soc/etm@fc33f000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.616854] /soc/etm@fc33f000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.624288] /soc/etm@fc33e000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.631843] /soc/etm@fc33d000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.639399] /soc/etm@fc33c000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.646880] /soc/funnel@fc31a000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.654718] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/funnel@fc31a000
[    0.662465] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/etm@fc33f000
[    0.670060] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/etm@fc33e000
[    0.677570] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/etm@fc33d000
[    0.685162] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/etm@fc33c000
[    0.711424] kprobes: kprobe jump-optimization is enabled. All kprobes are optimized if possible.
[    0.734707] SCSI subsystem initialized
[    0.738340] usbcore: registered new interface driver usbfs
[    0.743838] usbcore: registered new interface driver hub
[    0.748268] usbcore: registered new device driver usb
[    0.754631] Advanced Linux Sound Architecture Driver Initialized.
[    0.761834] clocksource: Switched to clocksource arch_sys_counter
[    0.886165] NET: Registered PF_INET protocol family
[    0.890242] IP idents hash table entries: 16384 (order: 5, 131072 bytes, linear)
[    0.899250] tcp_listen_portaddr_hash hash table entries: 512 (order: 0, 4096 bytes, linear)
[    0.906616] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    0.914334] TCP established hash table entries: 8192 (order: 3, 32768 bytes, linear)
[    0.922098] TCP bind hash table entries: 8192 (order: 5, 131072 bytes, linear)
[    0.929341] TCP: Hash tables configured (established 8192 bind 8192)
[    0.935682] UDP hash table entries: 512 (order: 2, 28672 bytes, linear)
[    0.942219] UDP-Lite hash table entries: 512 (order: 2, 28672 bytes, linear)
[    0.949360] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    0.956783] Initialise system trusted keyrings
[    0.960554] workingset: timestamp_bits=14 max_order=19 bucket_order=5
[    1.080302] Key type asymmetric registered
[    1.083399] Asymmetric key parser 'x509' registered
[    1.088332] bounce: pool size: 64 pages
[    1.092143] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 250)
[    1.099701] io scheduler mq-deadline registered
[    1.103980] io scheduler kyber registered
[    1.241569] msm_serial: driver initialized
[    1.266945] brd: module loaded
[    1.280304] loop: module loaded
[    1.283337] SCSI Media Changer driver v0.25 
[    1.287363] spmi_pmic_arb fc4cf000.spmi: PMIC arbiter version v1 (0x20000002)
[    1.311895] /soc/spmi@fc4cf000/pm8941@1/regulators: Fixed dependency cycle(s) with /soc/spmi@fc4cf000/pm8941@1/regulators/s4
[    1.325938] SLIP: version 0.8.4-NET3.019-NEWTTY (dynamic channels, max=256) (6 bit encapsulation enabled).
[    1.334594] CSLIP: code copyright 1989 Regents of the University of California.
[    1.343453] usbcore: registered new interface driver cdc_acm
[    1.348078] cdc_acm: USB Abstract Control Model driver for USB modems and ISDN adapters
[    1.359073] input: pm8xxx_vib_ffmemless as /devices/platform/soc/fc4cf000.spmi/spmi-0/0-01/fc4cf000.spmi:pm8941@1:vibrator@c000/input/input0
[    1.373154] rtc-pm8xxx fc4cf000.spmi:pm8941@0:rtc@6000: registered as rtc0
[    1.379045] rtc-pm8xxx fc4cf000.spmi:pm8941@0:rtc@6000: setting system clock to 1970-01-01T09:14:12 UTC (33252)
[    1.389273] i2c_dev: i2c /dev entries driver
[    1.398405] device-mapper: ioctl: 4.49.0-ioctl (2025-01-17) initialised: dm-devel@lists.linux.dev
[    1.407352] sdhci: Secure Digital Host Controller Interface driver
[    1.412534] sdhci: Copyright(c) Pierre Ossman
[    1.416839] sdhci-pltfm: SDHCI platform and OF driver helper
[    1.423137] hid: raw HID events driver (C) Jiri Kosina
[    1.427811] usbcore: registered new interface driver usbhid
[    1.433194] usbhid: USB HID core driver
[    1.439436] hw perfevents: enabled with armv7_krait PMU driver, 5 (8000000f) counters available
[    1.452906] Initializing XFRM netlink socket
[    1.456222] NET: Registered PF_INET6 protocol family
[    1.462840] Segment Routing with IPv6
[    1.465532] In-situ OAM (IOAM) with IPv6
[    1.469459] NET: Registered PF_PACKET protocol family
[    1.474468] NET: Registered PF_KEY protocol family
[    1.479187] 8021q: 802.1Q VLAN Support v1.8
[    1.483464] Key type dns_resolver registered
[    1.487749] Registering SWP/SWPB emulation handler
[    1.509462] Loading compiled-in X.509 certificates
[    1.613629] qcom-rpm-proc remoteproc: Failed to create device link (0x180) with supplier vreg-boost for /remoteproc/smd-edge/rpm-requests/regulators-1
[    1.711591] msm_serial f991e000.serial: msm_serial: detected port #0
[    1.717108] msm_serial f991e000.serial: uartclk = 0
[    1.722522] f991e000.serial: ttyMSM0 at MMIO 0xf991e000 (irq = 45, base_baud = 0)�		R&��&���kW�5�Ʌ����ͱ��������z�����тj��		R&���&�&NW��rintk: legacy console [ttyMSM0] enabled
[    1.733838] printk: legacy console [ttyMSM0] enabled
[    1.743679] printk: legacy bootconsole [earlycon0] disabled
[    1.743679] printk: legacy bootconsole [earlycon0] disabled
[    1.764124] i2c_qup f9964000.i2c: 
[    1.764124]  tx channel not available
[    1.765287] s4: Bringing 5100000uV into 5000000-5000000uV
[    1.811894] sdhci_msm f98a4900.mmc: Got CD GPIO
[    1.814550] ocmem fdd00000.sram: 8 ports, 3 regions, 24 macros, interleaved
[    1.815711] s1: Bringing 0uV into 675000-675000uV
[    1.816168] qcom-smbb fc4cf000.spmi:pm8941@0:charger@1000: Initializing SMBB rev 3
[    1.824231] s3: Bringing 0uV into 500000-500000uV
[    1.834228] s1: Bringing 0uV into 1300000-1300000uV
[    1.840135] s2: Bringing 0uV into 2150000-2150000uV
[    1.845542] s3: Bringing 0uV into 1800000-1800000uV
[    1.849409] s4: Bringing 0uV into 5000000-5000000uV
[    1.854277] l1: Bringing 0uV into 1225000-1225000uV
[    1.859320] l2: Bringing 0uV into 1200000-1200000uV
[    1.864035] l3: Bringing 0uV into 1200000-1200000uV
[    1.868806] l4: Bringing 0uV into 1225000-1225000uV
[    1.871958] mmc2: SDHCI controller on f9864900.mmc [f9864900.mmc] using ADMA
[    1.873749] l5: Bringing 0uV into 1800000-1800000uV
[    1.886339] l6: Bringing 0uV into 1800000-1800000uV
[    1.890808] l7: Bringing 0uV into 1800000-1800000uV
[    1.895779] l8: Bringing 0uV into 1800000-1800000uV
[    1.900341] l9: Bringing 0uV into 1800000-1800000uV
[    1.905380] l12: Bringing 0uV into 1800000-1800000uV
[    1.910068] l13: Bringing 0uV into 1800000-1800000uV
[    1.915643] l14: Bringing 0uV into 1800000-1800000uV
[    1.920101] l15: Bringing 0uV into 2050000-2050000uV
[    1.925076] l16: Bringing 0uV into 2700000-2700000uV
[    1.929967] l17: Bringing 0uV into 2700000-2700000uV
[    1.934848] l18: Bringing 0uV into 2850000-2850000uV
[    1.940062] l20: Bringing 0uV into 2950000-2950000uV
[    1.944445] sdhci_msm f98a4900.mmc: Got CD GPIO
[    1.950000] l21: Bringing 0uV into 2950000-2950000uV
[    1.954694] l22: Bringing 0uV into 3000000-3000000uV
[    1.959629] l23: Bringing 0uV into 2800000-2800000uV
[    1.964307] l24: Bringing 0uV into 3075000-3075000uV
[    1.979601] sdhci_msm f98a4900.mmc: Got CD GPIO
[    1.981720] mmc2: new UHS-I speed SDR104 SDIO card at address 0001
[    1.990203] mmc0: SDHCI controller on f9824900.mmc [f9824900.mmc] using ADMA 64-bit
[    2.002235] input: gpio-keys as /devices/platform/gpio-keys/input/input1
[    2.011807] clk: Not disabling unused clocks
[    2.011877] PM: genpd: Not disabling unused power domains
[    2.018047] ALSA device list:
[    2.019152] mmc1: SDHCI controller on f98a4900.mmc [f98a4900.mmc] using ADMA
[    2.020645]   No soundcards [    2.041335] /dev/root: Can't open blockdev
[    2.041386] VFS: Cannot open root device "" or unknown-block(0,0): error -6
[    2.044400] Please append a correct "root=" boot option; here are the available partitions:
[    2.051214] 0100            4096 ram0 
[    2.051228]  (driver?)
[    2.063385] 0101            4096 ram1 
[    2.063397]  (driver?)
[    2.069429] 0102            4096 ram2 
[    2.069440]  (driver?)
[    2.075521] 0103            4096 ram3 
[    2.075533]  (driver?)
[    2.081582] 0104            4096 ram4 
[    2.081593]  (driver?)
[    2.087658] 0105            4096 ram5 
[    2.087669]  (driver?)
[    2.093771] 0106            4096 ram6 
[    2.093782]  (driver?)
[    2.099822] 0107            4096 ram7 
[    2.099833]  (driver?)
[    2.105939] 0108            4096 ram8 
[    2.105952]  (driver?)
[    2.112030] 0109            4096 ram9 
[    2.112042]  (driver?)
[    2.118090] 010a            4096 ram10 
[    2.118102]  (driver?)
[    2.124188] 010b            4096 ram11 
[    2.124201]  (driver?)
[    2.130289] 010c            4096 ram12 
[    2.130301]  (driver?)
[    2.130435] mmc1: new high speed SDHC card at address 1234
[    2.132768] 010d            4096 ram13 
[    2.137446] mmcblk1: mmc1:1234 SA16G 14.9 GiB
[    2.138875]  (driver?)
[    2.152742] 010e            4096 ram14 
[    2.152756]  (driver?)
[    2.152816]  mmcblk1: p1
[    2.154848] 010f            4096 ram15 
[    2.161057]  (driver?)
[    2.167308] b300        15622144 mmcblk1 
[    2.167322]  driver: mmcblk
[    2.173830]   b301        15621120 mmcblk1p1 00000000-01
[    2.173843] 
[    2.181985] List of all bdev filesystems:
[    2.183444]  ext3
[    2.183454]  ext2
[    2.187353]  ext4
[    2.189258] 
[    2.193083] Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)
[    2.194597] CPU: 0 UID: 0 PID: 1 Comm: swapper/0 Not tainted 6.15.2-gf7c9f0096fe1 #9 PREEMPT 
[    2.202667] Hardware name: Generic DT based system
[    2.211254] Call trace: 
[    2.211268] [<c01018e4>] (unwind_backtrace) from [<c0119908>] (show_stack+0x18/0x1c)
[    2.218639] [<c0119908>] (show_stack) from [<c010d62c>] (dump_stack_lvl+0x50/0x64)
[    2.226364] [<c010d62c>] (dump_stack_lvl) from [<c0101c6c>] (panic+0x114/0x354)
[    2.233740] [<c0101c6c>] (panic) from [<c1201a64>] (mount_root_generic+0x1ec/0x29c)
[    2.240946] [<c1201a64>] (mount_root_generic) from [<c1201eb0>] (prepare_namespace+0x1fc/0x254)
[    2.248587] [<c1201eb0>] (prepare_namespace) from [<c0c15b70>] (kernel_init+0x24/0x13c)
[    2.257266] [<c0c15b70>] (kernel_init) from [<c010014c>] (ret_from_fork+0x14/0x28)
[    2.265250] Exception stack(0xf0821fb0 to 0xf0821ff8)
[    2.272889] 1fa0:                                     00000000 00000000 00000000 00000000
[    2.278016] 1fc0: 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000
[    2.286175] 1fe0: 00000000 00000000 00000000 00000000 00000013 00000000
[    2.294543] ---[ end Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0) ]---
```



# References
* [Booting the Mainline Linux Kernel on Qualcomm Devices | Blog | Linaro](https://www.linaro.org/blog/let-s-boot-the-mainline-linux-kernel-on-qualcomm-devices/)