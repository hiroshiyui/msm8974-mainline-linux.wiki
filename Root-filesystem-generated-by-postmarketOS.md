# Build postmarketOS

1. `python pmbootstrap.py init`
2. `python pmbootstrap.py install --disk=/dev/sda` Installs boot & root to MicroSD card

# Booting messages

```
Format: Log Type - Time(microsec) - Message
Log type: B - since boot(excluding boot rom).  D - delta
B -    105042 - SBL1, Start
B -    110318 - scatterload_region && ram_init, Start
D -         0 - scatterload_region && ram_init, Delta
B -    127246 - pm_device_init, Start
D -     27480 - pm_device_init, Delta
B -    154909 - boot_flash_init, Start
D -    284260 - boot_flash_init, Delta
B -    439474 - boot_config_data_table_init, Start
D -         0 - boot_config_data_table_init, Delta
B -    445635 - PBS setup, Start
D -      1128 - PBS setup, Delta
B -    451491 - sbl1_ddr_set_params, Start
B -    456280 - Pre_DDR_clock_init, Start
D -       274 - Pre_DDR_clock_init, Delta
D -         0 - sbl1_ddr_set_params, Delta
B -    469425 - pm_driver_init, Start
D -    237869 - pm_driver_init, Delta
B -    707752 - clock_init, Start
D -       152 - clock_init, Delta
B -    710863 - Image Load, Start
B -    820663 - Tz Execution, Start
D -    183457 - Tz Execution, Delta
B -   1013820 - Image Load, Start
B -   1069909 - Signal PBL to Jump to RPM FW
B -   1070184 - sbl1_wait_for_ddr_training, Start
D -     31567 - sblS1 BOOT
[140] USB init ept @ 0x736a000
[160] TA config read from GPT: 0x10 blocks of size 0x20000 @ 0x20000
S1 BOOT (1286-7314 S1_Boot_MSM8974AC_LA3.0_M_2)
[200] GPIO HW_ID[3:0]: [0000]
[200] soc_ver: 0x10001, pmic_ver: 3.1
[200] die_id: 0xf5d1831, oem_product_id: 0x4, otp_lock: 0x155
PBA ID: 1285-0562 (4)
[220] CHG_STATUS_REG is 0x0 after pm8x41_chg_sts_get()
Startup flags: [ONKEY PRESSED]
Warmboot reason: [COLDBOOT]
Remote lock is UNSUPPORTED
Rooting status is: Done
[350] OV: 0x80000 0x0 0x0
[ERROR @ S1/boot/src/s1boot_config_parser.c:595]:
  MiscTA unit 2473 could not be read!
[ERROR @ S1/boot/src/s1boot_config_parser.c:845]:
  None or incorrect vbus_pulse configuration!
[ERROR @ S1/boot/src/s1boot_config_parser.c:904]:
  No variant configuration to store!
[380] USB ID: 1788
[380] OTG State is invalid
FlaFla is set
[380] VBUS is invalid
Detected S1 service but no interface available
Service mode detected: [NONE]
[ERROR @ S1/boot/src/s1boot_lib_api.c:1503]:
  TA read failed!
[470] S1 decisions complete, image to boot is 0.
[480] IMEI[0]: 35518906214590
[480] Info: failed to retrieve secondary IMEI (optional) in facility 0x1 with code 0x2 (error ignored)
[ERROR @ S1/util/src/s1_elf_loader.c:422]:
  File image is not an known ELF-file.
[ERROR IN FAC 0xB CODE 0x3 @ S1/util/src/s1_elf_loader.c:1501]:
  ELF-Loader initialization failed. De-initializing.
[ERROR @ S1/util/src/s1_elf_loader.c:1577]:
  Invalid parameter.
[ERROR IN FAC 0xB CODE 0x3 @ S1/boot/src/s1boot_elf_loader.c:720]:
  ELF loading failed!
[520] Image to boot not in ELF form, trying vendor form.
[530] use_signed_kernel=0
[530] Loading boot image (303104): start
[550] Loading boot image (303104): done
[550] root offset not found
[550] root offset not found
[560] root offset not found
[560] root offset not found
[560] root offset not found
[560] root offset not found
[570] root offset not found
[570] root offset not found
[570] root offset not found
[570] root offset not found
[580] root offset not found
[580] root offset not found
[580] root offset not found
[580] root offset not found
[590] root offset not found
[590] root offset not found
[590] root offset not found
[590] root offset not found
[600] root offset not found
[600] root offset not found
[600] root offset not found
[600] root offset not found
[610] root offset not found
[610] root offset not found
[610] root offset not found
[610] root offset not found
[620] root offset not found
[620] root offset not found
[620] root offset not found
[620] root offset not found
[630] root offset not found
[630] root offset not found
[630] root offset not found
[630] root offset not found
[640] root offset not found
[640] root offset not found
[640] root offset not found
[640] root offset not found
[650] root offset not found
[650] root offset not found
[650] root offset not found
[650] root offset not found
[660] root offset not found
[660] root offset not found
[660] root offset not found
[660] root offset not found
[670] root offset not found
[670] root offset not found
[670] root offset not found
[670] root offset not found
[680] root offset not found
[680] root offset not found
[680] root offset not found
[680] root offset not found
[690] root offset not found
[690] root offset not found
[690] root offset not found
[690] root offset not found
[700] root offset not found
[700] root offset not found
[700] root offset not found
[700] root offset not found
[710] root offset not found
[710] root offset not found
[710] root offset not found
[710] root offset not found
[720] root offset not found
[720] root offset not found
[720] Using DTB entry 194/00010000/8/0 for device 194/00010001/8/0
[730] CHG_STATUS_REG is 0x0 after pm8x41_chg_sts_get()
[730] icon_flg is 0x0 battery_flg is 0x0 chg_presence_flg is 0x0
[740] backlight_enable=1
[740] Detected display: sharp novatek 720p cmd
[760] No lp855x --> PMIC backlight
[1030] Battery is Good! go to HLOS
[1030] CHG_STATUS_REG is 0x0 after pm8x41_chg_sts_set()
[1030] cmdline: "lk2nd androidboot.emmc=true androidboot.bootloader=s1 oemand"\
[1040]          "roidboot.s1boot=1286-7314_S1_Boot_MSM8974AC_LA3.0_M_2 androi"\
[1050]          "dboot.serialno=xxxx ta_info=1,16,256 startup=0x0000000"\
[1060]          "1 warmboot=0x00000000 oemandroidboot.imei=xxxx o"\
[1060]          "emandroidboot.phoneid=0000:xxxx oemandroidboot.s"\
[1070]          "ecurity=0 oemandroidboot.babe08b3=50000000 oemandroidboot.se"\
[1080]          "curityflags=0x00000003 lcdid_adc=0x1F6A2 display_status=on a"\
[1080]          "ndroidboot.baseband=msm".
[1090] Updating device tree: start
[1090] Updating device tree: done
Leaving S1 BOOT
[1140] If you can read this line, S1 BOOT is done. Start the stone rolling!
[1140] booting linux @ 0x8000, ramdisk @ 0x2000000 (1), tags/device tree @ 0x1e00000
[1150] Continuous splash enabled, keeping panel alive.
Android Bootloader - UART_DM Initialized!!!
[0] welcome to lk

[0] SCM call: 0x2000601 failed with :fffffffc
[0] Failed to initialize SCM
[20] platform_init()
[20] target_init()
[60] MMC card: 016GE2 (0.0, 01 2007), manufacturer: 11, OEM: 100, capacity: 15758000128 bytes
[70] SDHC Running in HS400 mode
[80] Done initialization of the card
[80] lk2nd_init()
[80] Booted @ 0x8000, r0=0x0, r1=0x0, r2=0x1e00000
[90] Found valid DTB with 12838 bytes total
[90] Command line from previous bootloader: lk2nd androidboot.emmc=true androidboot.bootloader=s1 oemandroidboot.s1boot=1286-7314_S1_Boot_MSM8974AC_LA3.0_M_2 androidboot.serialno=xxxx ta_info=1,16,256 startup=0x00000001 warmboot=0x00000000 oemandroidboot.imei=xxxx oemandroidboot.phoneid=0000:xxxx oemandroidboot.security=0 oemandroidboot.babe08b3=50000000 oemandroidboot.securityflags=0x00000003 lcdid_adc=0x1F6A2 display_status=on androidboot.baseband=msm
[130] Detected device: Sony Xperia Z3 Compact (compatible: sony,xperia-aries)
[140] keys: 2 keymap overrides applied
[140] Failed to detect display panel
[150] lk2nd device init for lk2nd,panel failed: 404
[150] MDP continuous splash detected: pipe RGB_0, base: 0x3200000, stride: 2160, src: 720x1280 (0,0), img: 720x1280, out: 720x1280 (0,0), format: 0x2243f (bpp: 3)
[160] Display refresh: cmd mode: 1, auto refresh: 0 (sel: 0x21f20)
[170] Registering wrapper bio devices...
[180] Registering mmc_sdhci bio devices...
[180] SD card MMC is unavailable.
[180] block devices:
[190]  | dev        | label           | size       | Leaf |
[190]  | wrp0p25    | lk2nd           |    512 KiB | Yes  |
[200]  | wrp0p24    | userdata        |  12069 MiB | Yes  |
[200]  | wrp0p23    | cache           |    200 MiB | Yes  |
[210]  | wrp0p22    | system          |   2548 MiB | Yes  |
[210]  | wrp0p21    | apps_log        |      8 MiB | Yes  |
[220]  | wrp0p20    | fsg             |      1 MiB | Yes  |
[220]  | wrp0p19    | modemst2        |      1 MiB | Yes  |
[230]  | wrp0p18    | modemst1        |      1 MiB | Yes  |
[230]  | wrp0p17    | LTALabel        |     16 MiB | Yes  |
[240]  | wrp0p16    | DDR             |     32 KiB | Yes  |
[240]  | wrp0p15    | FOTAKernel      |     16 MiB | Yes  |
[250]  | wrp0p14    | ramdump         |     10 MiB | Yes  |
[260]  | wrp0p13    | boot            |     19 MiB | Yes  |
[260]  | wrp0p12    | alt_tz          |    512 KiB | Yes  |
[270]  | wrp0p11    | alt_rpm         |    512 KiB | Yes  |
[270]  | wrp0p10    | alt_aboot       |    512 KiB | Yes  |
[280]  | wrp0p9     | alt_dbi         |     64 KiB | Yes  |
[280]  | wrp0p8     | alt_s1sbl       |    256 KiB | Yes  |
[290]  | wrp0p7     | alt_sbl1        |    512 KiB | Yes  |
[290]  | wrp0p6     | tz              |    512 KiB | Yes  |
[300]  | wrp0p5     | rpm             |    512 KiB | Yes  |
[300]  | wrp0p4     | aboot           |    512 KiB | Yes  |
[310]  | wrp0p3     | dbi             |     64 KiB | Yes  |
[310]  | wrp0p2     | s1sbl           |    256 KiB | Yes  |
[320]  | wrp0p1     | sbl1            |    512 KiB | Yes  |
[320]  | wrp0p0     | TA              |      2 MiB | Yes  |
[330]  | wrp0       |                 |  15028 MiB |      |
[330] boot: Trying to boot from the file system...
[340] boot: Bootable file system not found. Reverting to android boot.
[350] ERROR: Invalid boot image header
[350] ERROR: Could not do normal boot. Reverting to fastboot mode.
[360] scm call to check secure boot fuses failed
[360] fastboot_init()
[3330] fastboot: processing commands
[3340] fastboot: getvar:product
[3840] fastboot: getvar:version-bootloader
[4350] fastboot: getvar:serialno
[4850] fastboot: getvar:secure
[5560] fastboot: download:00810000
[5820] fastboot: boot
[5820] qcom,msm-id entry not found
[5820] Only one appended non-skales DTB, select it.
[5830] Updating device tree: start
[5830] Custom CPU enable-method detected, skipping SMP spin table
[5840] Updating device tree: done
[5840] booting linux @ 0x8000, ramdisk @ 0x2000000 (0), tags/device tree @ 0x1e00000
[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Linux version 6.15.2-g7fafcb543383-dirty (yhh@nanami) (arm-linux-gnueabi-gcc (Debian 15.2.0-7) 15.2.0, GNU ld (GNU Binutils for Debian) 2.45.50.20251209) #14 SMP PREEMPT Sun Jan 18 21:58:18 CST 2026
[    0.000000] CPU: ARMv7 Processor [512f06f1] revision 1 (ARMv7), cr=10c5787d
[    0.000000] CPU: div instructions available: patching division code
[    0.000000] CPU: PIPT / VIPT nonaliasing data cache, PIPT instruction cache
[    0.000000] OF: fdt: Machine model: Sony Xperia Z3 Compact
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
[    0.000000] Kernel command line: root=/dev/mmcblk1p2 rootwait rw console=ttyMSM0,115200 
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
[    0.000002] sched_clock: 56 bits at 19MHz, resolution 52ns, wraps every 4398046511078ns
[    0.000015] Switching to timer-based delay loop, resolution 52ns
[    0.000235] Console: colour dummy device 80x30
[    0.000277] Calibrating delay loop (skipped), value calculated using timer frequency.. 38.40 BogoMIPS (lpj=192000)
[    0.000294] CPU: Testing write buffer coherency: ok
[    0.000339] pid_max: default: 32768 minimum: 301
[    0.000529] Mount-cache hash table entries: 2048 (order: 1, 8192 bytes, linear)
[    0.000547] Mountpoint-cache hash table entries: 2048 (order: 1, 8192 bytes, linear)
[    0.001764] CPU0: thread -1, cpu 0, socket 0, mpidr 80000000
[    0.001831] qcom_scm: convention: smc legacy
[    0.090299] Setting up static identity map for 0x100000 - 0x100060
[    0.100341] rcu: Hierarchical SRCU implementation.
[    0.100347] rcu: 	Max phase no-delay instances is 1000.
[    0.100873] Timer migration: 1 hierarchy levels; 8 children per group; 1 crossnode level
[    0.120411] smp: Bringing up secondary CPUs ...
[    0.160966] CPU1: thread -1, cpu 1, socket 0, mpidr 80000001
[    0.201141] CPU2: thread -1, cpu 2, socket 0, mpidr 80000002
[    0.231212] CPU3: thread -1, cpu 3, socket 0, mpidr 80000003
[    0.231628] smp: Brought up 1 node, 4 CPUs
[    0.231641] SMP: Total of 4 processors activated (153.60 BogoMIPS).
[    0.231652] CPU: All CPU(s) started in SVC mode.
[    0.232792] Memory: 1661680K/2097152K available (12288K kernel code, 1359K rwdata, 4352K rodata, 1024K init, 292K bss, 169928K reserved, 262144K cma-reserved, 1048576K highmem)
[    0.233515] devtmpfs: initialized
[    0.254761] VFP support v0.3: implementor 51 architecture 64 part 6f variant 2 rev 1
[    0.255859] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
[    0.255883] posixtimers hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.255915] futex hash table entries: 1024 (order: 4, 65536 bytes, linear)
[    0.261250] pinctrl core: initialized pinctrl subsystem
[    0.263247] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[    0.266327] DMA: preallocated 256 KiB pool for atomic coherent allocations
[    0.268269] thermal_sys: Registered thermal governor 'step_wise'
[    0.268385] cpuidle: using governor menu
[    0.268669] hw-breakpoint: Failed to enable monitor mode on CPU 0.
[    0.284031] /soc/usb@f9a55000: Fixed dependency cycle(s) with /soc/usb@f9a55000/ulpi/phy-0
[    0.284147] /soc/usb@f9a55000/ulpi/phy-0: Fixed dependency cycle(s) with /soc/usb@f9a55000
[    0.284260] /soc/etf@fc307000: Fixed dependency cycle(s) with /soc/funnel@fc31b000
[    0.284306] /soc/etf@fc307000: Fixed dependency cycle(s) with /soc/replicator@fc31c000
[    0.284412] /soc/tpiu@fc318000: Fixed dependency cycle(s) with /soc/replicator@fc31c000
[    0.284486] /soc/funnel@fc31a000: Fixed dependency cycle(s) with /soc/funnel@fc31b000
[    0.284542] /soc/funnel@fc31a000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.284613] /soc/funnel@fc31b000: Fixed dependency cycle(s) with /soc/etf@fc307000
[    0.284675] /soc/funnel@fc31b000: Fixed dependency cycle(s) with /soc/funnel@fc31a000
[    0.284769] /soc/replicator@fc31c000: Fixed dependency cycle(s) with /soc/etf@fc307000
[    0.284802] /soc/replicator@fc31c000: Fixed dependency cycle(s) with /soc/tpiu@fc318000
[    0.284834] /soc/replicator@fc31c000: Fixed dependency cycle(s) with /soc/etr@fc322000
[    0.284945] /soc/etr@fc322000: Fixed dependency cycle(s) with /soc/replicator@fc31c000
[    0.285046] /soc/etm@fc33c000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.285147] /soc/etm@fc33d000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.285247] /soc/etm@fc33e000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.285348] /soc/etm@fc33f000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.285426] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/funnel@fc31a000
[    0.285458] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/etm@fc33f000
[    0.285491] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/etm@fc33e000
[    0.285523] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/etm@fc33d000
[    0.285556] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/etm@fc33c000
[    0.293812] /soc/usb@f9a55000: Fixed dependency cycle(s) with /soc/usb@f9a55000/ulpi/phy-0
[    0.293927] /soc/usb@f9a55000/ulpi/phy-0: Fixed dependency cycle(s) with /soc/usb@f9a55000
[    0.294819] /soc/etf@fc307000: Fixed dependency cycle(s) with /soc/funnel@fc31b000
[    0.294872] /soc/etf@fc307000: Fixed dependency cycle(s) with /soc/replicator@fc31c000
[    0.295154] /soc/tpiu@fc318000: Fixed dependency cycle(s) with /soc/replicator@fc31c000
[    0.295410] /soc/funnel@fc31a000: Fixed dependency cycle(s) with /soc/funnel@fc31b000
[    0.295476] /soc/funnel@fc31a000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.295727] /soc/funnel@fc31a000: Fixed dependency cycle(s) with /soc/funnel@fc31b000
[    0.295909] /soc/etf@fc307000: Fixed dependency cycle(s) with /soc/funnel@fc31b000
[    0.296082] /soc/funnel@fc31b000: Fixed dependency cycle(s) with /soc/etf@fc307000
[    0.296261] /soc/funnel@fc31b000: Fixed dependency cycle(s) with /soc/funnel@fc31a000
[    0.296656] /soc/tpiu@fc318000: Fixed dependency cycle(s) with /soc/replicator@fc31c000
[    0.296815] /soc/etf@fc307000: Fixed dependency cycle(s) with /soc/replicator@fc31c000
[    0.296999] /soc/replicator@fc31c000: Fixed dependency cycle(s) with /soc/etf@fc307000
[    0.297134] /soc/replicator@fc31c000: Fixed dependency cycle(s) with /soc/tpiu@fc318000
[    0.297270] /soc/replicator@fc31c000: Fixed dependency cycle(s) with /soc/etr@fc322000
[    0.297507] /soc/replicator@fc31c000: Fixed dependency cycle(s) with /soc/etr@fc322000
[    0.297709] /soc/etr@fc322000: Fixed dependency cycle(s) with /soc/replicator@fc31c000
[    0.298092] /soc/etm@fc33c000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.298370] /soc/etm@fc33d000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.298648] /soc/etm@fc33e000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.298931] /soc/etm@fc33f000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.299222] /soc/etm@fc33f000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.299424] /soc/etm@fc33e000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.299623] /soc/etm@fc33d000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.299839] /soc/etm@fc33c000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.300001] /soc/funnel@fc31a000: Fixed dependency cycle(s) with /soc/funnel@fc345000
[    0.300172] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/funnel@fc31a000
[    0.300306] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/etm@fc33f000
[    0.300446] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/etm@fc33e000
[    0.300581] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/etm@fc33d000
[    0.300721] /soc/funnel@fc345000: Fixed dependency cycle(s) with /soc/etm@fc33c000
[    0.314681] kprobes: kprobe jump-optimization is enabled. All kprobes are optimized if possible.
[    0.342165] SCSI subsystem initialized
[    0.342936] usbcore: registered new interface driver usbfs
[    0.343016] usbcore: registered new interface driver hub
[    0.343087] usbcore: registered new device driver usb
[    0.344054] Advanced Linux Sound Architecture Driver Initialized.
[    0.345547] clocksource: Switched to clocksource arch_sys_counter
[    0.370362] NET: Registered PF_INET protocol family
[    0.370587] IP idents hash table entries: 16384 (order: 5, 131072 bytes, linear)
[    0.372153] tcp_listen_portaddr_hash hash table entries: 512 (order: 0, 4096 bytes, linear)
[    0.372176] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    0.372199] TCP established hash table entries: 8192 (order: 3, 32768 bytes, linear)
[    0.372249] TCP bind hash table entries: 8192 (order: 5, 131072 bytes, linear)
[    0.372469] TCP: Hash tables configured (established 8192 bind 8192)
[    0.372557] UDP hash table entries: 512 (order: 2, 28672 bytes, linear)
[    0.372598] UDP-Lite hash table entries: 512 (order: 2, 28672 bytes, linear)
[    0.372781] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    0.374966] Initialise system trusted keyrings
[    0.375362] workingset: timestamp_bits=14 max_order=19 bucket_order=5
[    0.491838] Key type asymmetric registered
[    0.491851] Asymmetric key parser 'x509' registered
[    0.491967] bounce: pool size: 64 pages
[    0.492028] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 250)
[    0.492380] io scheduler mq-deadline registered
[    0.492391] io scheduler kyber registered
[    0.625698] msm_serial: driver initialized
[    0.647898] brd: module loaded
[    0.659263] loop: module loaded
[    0.660140] SCSI Media Changer driver v0.25 
[    0.660848] spmi_pmic_arb fc4cf000.spmi: PMIC arbiter version v1 (0x20000002)
[    0.678802] /soc/spmi@fc4cf000/pm8941@1/regulators: Fixed dependency cycle(s) with /soc/spmi@fc4cf000/pm8941@1/regulators/s4
[    0.682580] SLIP: version 0.8.4-NET3.019-NEWTTY (dynamic channels, max=256) (6 bit encapsulation enabled).
[    0.682592] CSLIP: code copyright 1989 Regents of the University of California.
[    0.684137] usbcore: registered new interface driver cdc_acm
[    0.684146] cdc_acm: USB Abstract Control Model driver for USB modems and ISDN adapters
[    0.687149] input: pm8xxx_vib_ffmemless as /devices/platform/soc/fc4cf000.spmi/spmi-0/0-01/fc4cf000.spmi:pm8941@1:vibrator@c000/input/input0
[    0.689579] rtc-pm8xxx fc4cf000.spmi:pm8941@0:rtc@6000: registered as rtc0
[    0.689637] rtc-pm8xxx fc4cf000.spmi:pm8941@0:rtc@6000: setting system clock to 1970-01-01T07:48:36 UTC (28116)
[    0.689785] i2c_dev: i2c /dev entries driver
[    0.694813] device-mapper: ioctl: 4.49.0-ioctl (2025-01-17) initialised: dm-devel@lists.linux.dev
[    0.695930] sdhci: Secure Digital Host Controller Interface driver
[    0.695938] sdhci: Copyright(c) Pierre Ossman
[    0.695944] sdhci-pltfm: SDHCI platform and OF driver helper
[    0.696378] hid: raw HID events driver (C) Jiri Kosina
[    0.696591] usbcore: registered new interface driver usbhid
[    0.696600] usbhid: USB HID core driver
[    0.699069] hw perfevents: enabled with armv7_krait PMU driver, 5 (8000000f) counters available
[    0.704750] Initializing XFRM netlink socket
[    0.704837] NET: Registered PF_INET6 protocol family
[    0.706487] Segment Routing with IPv6
[    0.706557] In-situ OAM (IOAM) with IPv6
[    0.706726] NET: Registered PF_PACKET protocol family
[    0.706750] NET: Registered PF_KEY protocol family
[    0.706760] 8021q: 802.1Q VLAN Support v1.8
[    0.706855] Key type dns_resolver registered
[    0.707009] Registering SWP/SWPB emulation handler
[    0.724159] Loading compiled-in X.509 certificates
[    0.805809] qcom-rpm-proc remoteproc: Failed to create device link (0x180) with supplier vreg-boost for /remoteproc/smd-edge/rpm-requests/regulators-1
[    0.897098] msm_serial f991e000.serial: msm_serial: detected port #0
[    0.897235] msm_serial f991e000.serial: uartclk = 0
[    0.897871] f991e000.serial: ttyMSM0 at MMIO 0xf991e000 (irq = 45, base_baud = 0) is a MSM
[    0.897923] msm_serial: console setup on port #0
[    0.898017] printk: legacy console [ttyMSM0] enabled
[    1.002494] s1: Bringing 0uV into 675000-675000uV
[    1.014236] i2c_qup f9964000.i2c: 
[    1.014236]  tx channel not available
[    1.021951] s1: Bringing 0uV into 1300000-1300000uV
[    1.027653] s4: Bringing 5100000uV into 5000000-5000000uV
[    1.030852] s3: Bringing 0uV into 500000-500000uV
[    1.039119] s2: Bringing 0uV into 2150000-2150000uV
[    1.048288] qcom-smbb fc4cf000.spmi:pm8941@0:charger@1000: Initializing SMBB rev 3
[    1.056282] s3: Bringing 0uV into 1800000-1800000uV
[    1.379398] sdhci_msm f98a4900.mmc: Got CD GPIO
[    1.385651] s4: Bringing 0uV into 5000000-5000000uV
[    1.435592] rcu: INFO: rcu_preempt detected expedited stalls on CPUs/tasks: {
[    1.437064] l1: Bringing 0uV into 1225000-1225000uV
[    1.442514]  } 3 jiffies s: 21 root: 0x0/.
[    1.514174] ocmem fdd00000.sram: 8 ports, 3 regions, 24 macros, interleaved
[    1.522218] l2: Bringing 0uV into 1200000-1200000uV
[    1.565593] rcu: INFO: rcu_preempt detected expedited stalls on CPUs/tasks: {
[    1.568380] l3: Bringing 0uV into 1200000-1200000uV
[    1.575347]  } 3 jiffies s: 25 root: 0x0/.
[    1.583785] l4: Bringing 0uV into 1225000-1225000uV
[    1.850817] sdhci_msm f98a4900.mmc: Got CD GPIO
[    1.854411] l5: Bringing 0uV into 1800000-1800000uV
[    1.895722] mmc2: SDHCI controller on f9864900.mmc [f9864900.mmc] using ADMA
[    1.896476] l6: Bringing 0uV into 1800000-1800000uV
[    2.174628] input: gpio-keys as /devices/platform/gpio-keys/input/input1
[    2.178389] l7: Bringing 0uV into 1800000-1800000uV
[    2.266574] sdhci_msm f98a4900.mmc: Got CD GPIO
[    2.269932] l8: Bringing 0uV into 1800000-1800000uV
[    2.284517] clk: Disabling unused clocks
[    2.286905] l9: Bringing 0uV into 1800000-1800000uV
[    2.291413] PM: genpd: Disabling unused power domains
[    2.296366] l12: Bringing 0uV into 1800000-1800000uV
[    2.304801] ALSA device list:
[    2.312336] l13: Bringing 0uV into 1800000-1800000uV
[    2.318712]   No soundcards found.
[    2.331317] l14: Bringing 0uV into 1800000-1�[    2.422482] l16: Bringing 0uV into 2700000-2700000uV
[    2.423220] l17: Bringing 0uV into 2700000-2700000uV
[    2.427159] l18: Bringing 0uV into 2850000-2850000uV
[    2.432292] l20: Bringing 0uV into 2950000-2950000uV
[    2.437305] l21: Bringing 0uV into 2950000-2950000uV
[    2.442144] l22: Bringing 0uV into 3000000-3000000uV
[    2.446953] l23: Bringing 0uV into 2800000-2800000uV
[    2.451989] l24: Bringing 0uV into 3075000-3075000uV
[    2.457888] Waiting for root device /dev/mmcblk1p2...
[    2.480559] mmc2: new UHS-I speed SDR104 SDIO card at address 0001
[    2.482401] sdhci_msm f98a4900.mmc: Got CD GPIO
[    2.515866] mmc0: SDHCI controller on f9824900.mmc [f9824900.mmc] using ADMA 64-bit
[    2.523174] mmc1: SDHCI controller on f98a4900.mmc [f98a4900.mmc] using ADMA
[    2.565973] mmc1: new high speed SDHC card at address 1234
[    2.566828] mmcblk1: mmc1:1234 SA16G 14.9 GiB
[    2.583402]  mmcblk1: p1 p2
[    2.653343] mmc0: new HS200 MMC card at address 0001
[    2.654310] mmcblk0: mmc0:0001 016GE2 14.7 GiB
[    2.662398]  mmcblk0: p1 p2 p3 p4 p5 p6 p7 p8 p9 p10 p11 p12 p13 p14 p15 p16 p17 p18 p19 p20 p21 p22 p23 p24 p25
[    2.669761] mmcblk0boot0: mmc0:0001 016GE2 4.00 MiB
[    2.673951] mmcblk0boot1: mmc0:0001 016GE2 4.00 MiB
[    2.678556] mmcblk0rpmb: mmc0:0001 016GE2 4.00 MiB, chardev (243:0)
[   12.654394] amba fc33e000.etm: deferred probe pending: (reason unknown)
[   12.654438] amba fc33f000.etm: deferred probe pending: (reason unknown)
[   12.659950] amba fc345000.funnel: deferred probe pending: (reason unknown)
[   12.666514] platform fc4cf000.spmi:pm8941@0:temp-alarm@2400: deferred probe pending: (reason unknown)
[   12.673434] amba fc307000.etf: deferred probe pending: (reason unknown)
[   12.682768] amba fc318000.tpiu: deferred probe pending: (reason unknown)
[   12.689161] amba fc31a000.funnel: deferred probe pending: (reason unknown)
[   12.696121] amba fc31b000.funnel: deferred probe pending: (reason unknown)
[   12.702771] amba fc31c000.replicator: deferred probe pending: (reason unknown)
[   12.709658] amba fc322000.etr: deferred probe pending: (reason unknown)
[   12.716854] amba fc33c000.etm: deferred probe pending: (reason unknown)
[   12.723345] amba fc33d000.etm: deferred probe pending: (reason unknown)
[   13.506519] EXT4-fs (mmcblk1p2): recovery complete
[   13.509548] EXT4-fs (mmcblk1p2): mounted filesystem 5900dcab-48b5-492f-afb0-16279f99ce96 r/w with ordered data mode. Quota mode: disabled.
[   13.510285] VFS: Mounted root (ext4 filesystem) on device 179:2.
[   13.527312] Freeing unused kernel image (initmem) memory: 1024K
[   13.529099] Run /sbin/init as init process

   OpenRC 0.63 is starting up Linux 6.15.2-g7fafcb543383-dirty (armv7l)

 * Mounting /proc ... [ ok ]
 * Mounting /run ... [ ok ]
 * /run/openrc: creating directory
 * /run/lock: creating directory
 * /run/lock: correcting owner
Error: swap is the name of a real and virtual service.
 * Caching service dependencies ... [ ok ]
 * Clock skew detected with 'init.d'
 * Adjusting mtime of '/run/openrc/deptree' to Sun Jan 18 14:12:15 2026

 * WARNING: clock skew detected!
 * Mounting devtmpfs on /dev ... [ ok ]
 * Mounting /dev/mqueue ... [ ok ]
 * Mounting /dev/pts ... [ ok ]
 * Mounting /dev/shm ... [ ok ]
 * Mounting /sys ... [ ok ]
 * Mounting debug filesystem ... [ ok ]
 * Mounting trace filesystem ... [ ok ]
 * Mounting config filesystem ... [ ok ]
 * Mounting bpf filesystem ... [ ok ]
 * Starting udev ... [ ok ]
 * Generating a rule to create a /dev/root symlink ... [ ok ]
 * Populating /dev with existing devices through uevents ... [ ok ]
 * Waiting for uevents to be processed ... [ ok ]
 * WARNING: clock skew detected!
 * Loading modules ... [ ok ]
 * Setting system clock using the hardware clock [UTC] ... [ ok ]
 * Checking local filesystems  ... [ ok ]
 * Remounting filesystems ... [ ok ]
 * Mounting local filesystems ... [ ok ]
 * Configuring kernel parameters ... [ ok ]
 * Creating user login records ... [ ok ]
 * Cleaning /tmp directory ... [ ok ]
 * Setting hostname to sony-aries from /etc/hostname ... [ ok ]
 * Starting logbookd ...Cannot restore /var/log/logbookd.db
 [ ok ]
 * WARNING: clock skew detected!
 * Starting zram swap ... [ !! ]
 * ERROR: postmarketos-zram-swap failed to start
 * Activating swap file ...Configured swap file size is 0, skipping creation.
 [ ok ]
 * Starting sshd ... [ ok ]
 * Starting local ... [ ok ]
```