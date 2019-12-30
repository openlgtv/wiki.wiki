    [0270] cfe_main
    NAND device: Manufacturer ID: 0x20, Chip ID: 0xdc (ST Micro NAND 512MiB 3,3V 8-bit)
                 erasesize 0x20000, pagesize 2048, oobsize 64

    MTD Partition Information ----------------------------------

    GET_PARTITION_NUM() = 40
    [00] "boot"              : 0x00000000-0x000c0000 (0x000c0000) FM__ : boot.bin(0x54e24) - 1 : (U/V)
    [01] "mtdinfo"           : 0x000c0000-0x00100000 (0x00040000) FM__ : MTD.INFO(0x15f0) - 67240209 : (U/V)
    [02] "crc32info"         : 0x00100000-0x00140000 (0x00040000) FM__ : CRC32.INFO(0x100) - 67240209 : (U/V)
    [03] "rootfs"            : 0x00140000-0x00440000 (0x00300000) _M__ : rootfs.squashfs(0x19a000) - 1 : (U/V)
    [04] "lginit"            : 0x00440000-0x00480000 (0x00040000) _M__ : lginit.squashfs(0x5000) - 67240209 : (U/V)
    [05] "model"             : 0x00480000-0x004c0000 (0x00040000) _M__ : model.squashfs(0x1000) - 67240209 : (U/V)
    [06] "logo"              : 0x004c0000-0x00540000 (0x00080000) _M__ : logo.img(0x286a6) - 67240209 : (U/V)
    [07] "data"              : 0x19f00000-0x1a700000 (0x00800000) ___D
    [08] "kernel"            : 0x0ec80000-0x0ef80000 (0x00300000) ____ : kernel.lzo(0x1fd7c0) - 3 : (U/V)
    [09] "lgapp"             : 0x0ef80000-0x0ff80000 (0x01000000) ____ : lgapp.lzo(0x8ac25e) - 69206033 : (U/V)
    [10] "lgres"             : 0x0ff80000-0x11780000 (0x01800000) ____ : lgres.squashfs(0x15d3000) - 69206033 : (U/V)
    [11] "lgfont"            : 0x03040000-0x04040000 (0x01000000) _M__ : lgfont.img(0x172000) - 67240209 : (U/V)
    [12] "ezcal"             : 0x04040000-0x04440000 (0x00400000) _M__ : ezcal.squashfs(0x3ba000) - 67240209 : (U/V)
    [13] "estream"           : 0x04440000-0x04c40000 (0x00800000) _M__ : estreamer.squashfs(0x721000) - 67240209 : (U/V)
    [14] "opensrc"           : 0x04c40000-0x05440000 (0x00800000) _M__ : opensrc.squashfs(0x335000) - 68681745 : (U/V)
    [15] "addon"             : 0x11f80000-0x16f80000 (0x05000000) ____ : addon.squashfs(0x14c1000) - 69206033 : (U/V)
    [16] "game"              : 0x0c440000-0x0ec40000 (0x02800000) _M__ : game.squashfs(0x2558000) - 67240209 : (U/V)
    [17] "fladata"           : 0x1db00000-0x1de00000 (0x00300000) ___D
    [18] "browser"           : 0x0a440000-0x0c440000 (0x02000000) _M__ : browser.squashfs(0x1117000) - 68681745 : (U/V)
    [19] "brodata"           : 0x1bb00000-0x1db00000 (0x02000000) ___D
    [20] "vcsdata"           : 0x1a700000-0x1bb00000 (0x01400000) ___D
    [21] "nvram"             : 0x1ea40000-0x1eb40000 (0x00100000) ____
    [22] "idfile"            : 0x1e800000-0x1e840000 (0x00040000) __I_ : idfile.squashfs(0x0) - 0 : (U/V)
    [23] "cert"              : 0x1e840000-0x1e8c0000 (0x00080000) __I_ : cert.squashfs(0x0) - 0 : (U/V)
    [24] "authcxt"           : 0x1e8c0000-0x1ea40000 (0x00180000) __I_
    [25] "user"              : 0x18f80000-0x19100000 (0x00180000) ___D
    [26] "sdpdata"           : 0x1de00000-0x1e800000 (0x00a00000) ___D
    [27] "lginit"            : 0x0ec40000-0x0ec80000 (0x00040000) ____ : lginit.squashfs(0x0) - 0 : (u/V)
    [28] "kernel"            : 0x00540000-0x00840000 (0x00300000) _M__ : kernel.lzo(0x0) - 0 : (u/V)
    [29] "lgapp"             : 0x00840000-0x01840000 (0x01000000) _M__ : lgapp.lzo(0x8abf50) - 68681745 : (u/V)
    [30] "lgres"             : 0x01840000-0x03040000 (0x01800000) _M__ : lgres.squashfs(0x15d3000) - 68681745 : (u/V)
    [31] "opensrc"           : 0x11780000-0x11f80000 (0x00800000) ____ : opensrc.squashfs(0x0) - 0 : (u/V)
    [32] "addon"             : 0x05440000-0x0a440000 (0x05000000) _M__ : addon.squashfs(0x14b9000) - 68681745 : (u/V)
    [33] "browser"           : 0x16f80000-0x18f80000 (0x02000000) ____ : browser.squashfs(0x0) - 0 : (u/V)
    [34] "remain"            : 0x19100000-0x19f00000 (0x00e00000) ____
    [35] "hist"              : 0x1eb40000-0x1eb80000 (0x00040000) F___
    [36] "env_nvm"           : 0x1eb80000-0x1ebc0000 (0x00040000) F___
    [37] "macadr"            : 0x1ebc0000-0x1ec00000 (0x00040000) F___
    [38] "bbminfo"           : 0x1ec00000-0x1f000000 (0x00400000) F___
    [39] "reserved"          : 0x1f000000-0x20000000 (0x01000000) F___
    3556C0 CFE v2.41, CFE core v2.4, Endian Mode: Little
    Build Date: 2010. 03. 02. (�-) 14:38:38 KST (ieeum.lee@swfarm-l5)
    Copyright (C) LG Electronics. Co. LTD
    [0714] Current c0_count: 144661024

    DDR Freq:      513MHz
    CPU speed:     405MHz
    Memory Config: 32-bit UMA
    Device Tech:   2Gb
    Total memory:  512MB
    Total flash:   512MB
    MICOM_I2C [ch:2][Addr:0x52]  NVM_I2C [ch:1][Addr:0xa8]

    LG Command init

    _src_address:0x9fc006cc
    [0744] copy "kernel (2086848 bytes)" from 0xec80000 to 84040000
    [0908] ...done (12724 KB/s)
    ftbl[0] = 6c66746d
    ftbl[1] = 2e30
    ftbl[2] = 8f8012d8
    ftbl[2] = 8f80135c
    load_lzofuncs] lzo_get_destsize = 8f8012d8, lzo_do_decomp = 8f80135c

    [0942] DebugStatus 3(774968ac) 255
    [0965] Copy "lgapp (9093726 bytes)" from 0x0ef80000 to 0x8d000000
    [1658] ...done (13122 KB/s)
    lzo compressed xip (22863872 bytes)
    [1664] decompress "lgapp (9093726 bytes)" from 0x8d000000 to 0x82600000
    [2180] lgapp decompressed (22863872 bytes)
    [2294] lzo(3145728)->decompressed(4420864) : 109 ms
    [2300] load 88040000 to 80001000 (len=4420864)
    [2317] raw entry point=80001000
    TP1 Entry Address at 0x80000ffc = 80001000
    [2325] Starting program at 0x80001000

    [    0.000000] Malformed early option 'usbpwr'
    [    0.000000] xipfs: adding 22 MB RESERVED region at 38 MB (0x01600000@0x02600000)
    [    0.000000] bmem: adding 196 MB RESERVED region at 60 MB (0x0c400000@0x03c00000)
    [    0.000000] Zone PFN ranges:
    [    0.000000]   Normal   0x00000000 -> 0x00030000
    [    0.000000] Movable zone start PFN for each node
    [    0.000000] early_node_map[2] active PFN ranges
    [    0.000000]     0: 0x00000000 -> 0x00010000
    [    0.000000]     0: 0x00020000 -> 0x00030000
    [    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 129536
    [    0.000000] Kernel command line: root=/dev/mtdblock3 lginit=/dev/mtdblock4 ro  rootfstype=squashfs appxip_addr=0x2600000 xipfs=22 mem=316M bmem=15
    [    0.000000] PID hash table entries: 2048 (order: 11, 8192 bytes)
    [    0.000000] Dentry cache hash table entries: 65536 (order: 6, 262144 bytes)
    [    0.000000] Inode-cache hash table entries: 32768 (order: 5, 131072 bytes)
    [    0.000000] Primary instruction cache 32kB, VIPT, 2-way, linesize 64 bytes.
    [    0.000000] Primary data cache 64kB, 4-way, VIPT, cache aliases, linesize 64 bytes
    [    0.000000] Memory: 291588k/524288k available (3643k kernel code, 232240k reserved, 523k data, 152k init, 0k highmem)
    [    0.000000] NR_IRQS:128
    [    0.000000] Detected MIPS clock frequency: 405 MHz (202.501 MHz counter)
    [    0.000000] Clockevent init: mips_hpt_frequency=202501200, mips_freq=202473075 (compensation=-12)
    [    0.000000] Clockevent init: Set mips_hpt_frequency to 202473075
    [    0.000000] Calibrating delay loop (skipped) preset value.. 403.45 BogoMIPS (lpj=201728)
    [    0.002000] Mount-cache hash table entries: 512
    [    0.004000] SMP: Booting CPU1...
    [    0.005000] CPU revision is: 0002a044 (Broadcom BMIPS4380)
    [    0.005000] FPU revision is: 00130001
    [    0.005000] Primary instruction cache 32kB, VIPT, 2-way, linesize 64 bytes.
    [    0.005000] Primary data cache 64kB, 4-way, VIPT, cache aliases, linesize 64 bytes
    [    0.006000] Clockevent init: mips_hpt_frequency=202473075, mips_freq=202444954 (compensation=-12)
    [    0.006000] Clockevent init: Set mips_hpt_frequency to 202444954
    [    0.006000] SMP: CPU1 is running
    [    0.006000] Calibrating delay loop (skipped) preset value.. 403.45 BogoMIPS (lpj=201728)
    [    0.006000] Brought up 2 CPUs
    [    0.010000] NET: Registered protocol family 16
    [    0.012000] warning: USB IOC not initialized by bootloader, assuming active low
    [    0.025000] bio: create slab <bio-0> at 0
    [    0.027000] SCSI subsystem initialized
    [    0.028000] usbcore: registered new interface driver usbfs
    [    0.029000] usbcore: registered new interface driver hub
    [    0.030000] usbcore: registered new device driver usb
    [    0.041000] NET: Registered protocol family 2
    [    0.046000] IP route cache hash table entries: 16384 (order: 4, 65536 bytes)
    [    0.054000] TCP established hash table entries: 65536 (order: 7, 524288 bytes)
    [    0.065000] TCP bind hash table entries: 65536 (order: 7, 524288 bytes)
    [    0.076000] TCP: Hash tables configured (established 65536 bind 65536)
    [    0.083000] TCP reno registered
    [    0.086000] NET: Registered protocol family 1
    [    0.094000] squashfs: version 4.0 (2009/01/31) Phillip Lougher
    [    0.100000] NTFS driver 2.1.29 [Flags: R/O].
    [    0.105000] JFFS2 version 2.2. (NAND) �� 2001-2006 Red Hat, Inc.
    [    0.111000] yaffs Apr  7 2010 17:45:42 Installing.
    [    0.116000] JFS: nTxBlock = 2281, nTxLock = 18253
    [    0.128000] msgmni has been set to 570
    [    0.133000] io scheduler noop registered
    [    0.137000] io scheduler cfq registered (default)
    [    0.142000] Serial: bcm97xxx driver $Revision: 1.1.2.2 $
    [    0.148000] bcm3250_serial.0: ttyS0 at MMIO 0x10400180 (irq = 24) is a BCM3250_UPG
    [    0.155000] console handover: boot [uart0] -> real [ttyS0]
    [    0.161000] bcm3250_serial.1: ttyS1 at MMIO 0x104001a0 (irq = 17) is a BCM3250_UPG
    [    0.169000] bcm3250_serial.2: ttyS2 at MMIO 0x104001c0 (irq = 18) is a BCM3250_UPG
    [    0.183000] loop: module loaded
    [    0.186000] bcmemac: Broadcom STB 10/100 EMAC driver v3.0
    [    0.195000] bcmemac: registered interface #0 at 0x10080000 as 'eth0' (00:f0:90:cd:47:88)
    [    0.204000] Broadcom STB NAND controller (BrcmNand Controller)
    [    0.210000] BCM-INF: Initializing bcmdriver version $ 14 $
    [    0.218000] BCM-INF: Total intc words=2,Total Irqs=65
    [    0.224000] BCM-INF: Global Interrupt Mask 0:0xBF7CFFFE,1:0x0FE62F78,2:0x00000000,3:0x00000000
    [    0.234000] BCM-INF: Initialization complete...
    [    0.239000] LG Driver Init!
    [    0.244000] TCP cubic registered
    [    0.247000] NET: Registered protocol family 17
    [    0.252000] RPC: Registered udp transport module.
    [    0.257000] RPC: Registered tcp transport module.
    [    0.262000] EBI CS0: setting up NAND flash (primary)
    [    0.267000] i=0, CS[0] = 0
    [    0.270000] brcmnand_probe: CS0: dev_id=20dc1095
    [    0.275000] After: NandSelect=40000101, nandConfig=17152300
    [    0.280000] NAND Config: Reg=17152300, chipSize=512 MB, blockSize=128K, erase_shift=11
    [    0.289000] busWidth=1, pageSize=2048B, page_shift=11, page_mask=000007ff
    [    0.295000] timing1 not adjusted: 3233422f
    [    0.300000] timing2 not adjusted: 80000fc6
    [    0.304000] BrcmNAND mfg 20 dc ST NAND04GW3B2B 512MB
    [    0.309000]
    [    0.309000] Found NAND: ACC=f7441010, cfg=17152300, flashId=20dc1095, tim1=3233422f, tim2=80000fc6
    [    0.320000] BrcmNAND version = 0x0300 512MB @00000000
    [    0.325000] brcmnand_probe: CS0: dev_id=20dc1095
    [    0.329000] After: NandSelect=40000101, nandConfig=17152300
    [    0.335000] Found NAND chip on Chip Select 0, chipSize=512MB, usable size=512MB, base=0
    [    0.343000] brcmnand_scan: B4 nand_select = 40000101
    [    0.348000] brcmnand_scan: After nand_select = 40000101
    [    0.354000] ACC_CONTROL for SLC NAND: f7441010, eccLevel=4
    [    0.359000] Disable WR_PREEMPT: ACC_CONTROL = f5441010 from f7441010
    [    0.366000] SLC flash: Corrected ACC_CONTROL = f5441010 from f7441010
    [    0.372000] brcmnand_scan: CORR ERR threshold set to 2 bits
    [    0.378000] page_shift=11, bbt_erase_shift=17, chip_shift=29, phys_erase_shift=17
    [    0.386000] Brcm NAND controller version = 3.0 NAND flash size 512MB @00000000
    [    0.393000] ECC layout=brcmnand_oob_bch4_2k
    [    0.397000] mtd->oobsize=64, mtd->eccOobSize=16
    [    0.402000] brcmnand_scan:  mtd->oobsize=64
    [    0.406000] brcmnand_scan: oobavail=35, eccsize=512, writesize=2048
    [    0.413000] brcmnand_scan, eccsize=512, writesize=2048, eccsteps=4, ecclevel=4, eccbytes=7
    [    0.421000] -->EDU_init:
    [    0.424000] EDU_init: MEMC_0_1_CLIENT_INFO_45 = 001fff3f overwritten.  Please fix your RTS
    [    0.432000] rf5s=00000000, rf5m=00ffffff, pcis=00000000,pcim=00ffffff
    [    0.432000] prev: rf5s=00000000, rf5m=00000000, pcis=00000000,pcim=00000000
    [    0.446000]  numchips=1, size=20000000
    [    0.450000] Init nand bad block information...
    [    0.464000] nand bad block information:
    [    0.468000] block map :
    [    0.470000]   data block  : 0x00000000 (+0x1ec00000)
    [    0.475000]   info block  : 0x1ec00000 (+0x00400000)
    [    0.480000]   redir block : 0x1f000000 (+0x01000000)
    [    0.485000] magic = 0x8192a5a6
    [    0.489000] bad block count = 3(3+0)
    [    0.492000] assign index = 4092
    [    0.495000]  00000025 -> 00000fff
    [    0.499000]  000005ac -> 00000ffe
    [    0.502000]  00000ec6 -> 00000ffd
    [    0.506000] mtd info : # of partition = 40
    [    0.510000] Creating 41 MTD partitions on "brcmnand.0":
    [    0.515000] 0x000000000000-0x0000000c0000 : "boot"
    [    0.522000] 0x0000000c0000-0x000000100000 : "mtdinfo"
    [    0.528000] 0x000000100000-0x000000140000 : "crc32info"
    [    0.534000] 0x000000140000-0x000000440000 : "rootfs"
    [    0.540000] 0x000000440000-0x000000480000 : "lginit"
    [    0.546000] 0x000000480000-0x0000004c0000 : "model"
    [    0.552000] 0x0000004c0000-0x000000540000 : "logo"
    [    0.558000] 0x000019f00000-0x00001a700000 : "data"
    [    0.564000] 0x00000ec80000-0x00000ef80000 : "kernel"
    [    0.570000] 0x00000ef80000-0x00000ff80000 : "lgapp"
    [    0.576000] 0x00000ff80000-0x000011780000 : "lgres"
    [    0.582000] 0x000003040000-0x000004040000 : "lgfont"
    [    0.589000] 0x000004040000-0x000004440000 : "ezcal"
    [    0.595000] 0x000004440000-0x000004c40000 : "estream"
    [    0.601000] 0x000004c40000-0x000005440000 : "opensrc"
    [    0.607000] 0x000011f80000-0x000016f80000 : "addon"
    [    0.613000] 0x00000c440000-0x00000ec40000 : "game"
    [    0.619000] 0x00001db00000-0x00001de00000 : "fladata"
    [    0.625000] 0x00000a440000-0x00000c440000 : "browser"
    [    0.632000] 0x00001bb00000-0x00001db00000 : "brodata"
    [    0.638000] 0x00001a700000-0x00001bb00000 : "vcsdata"
    [    0.644000] 0x00001ea40000-0x00001eb40000 : "nvram"
    [    0.650000] 0x00001e800000-0x00001e840000 : "idfile"
    [    0.657000] 0x00001e840000-0x00001e8c0000 : "cert"
    [    0.663000] 0x00001e8c0000-0x00001ea40000 : "authcxt"
    [    0.669000] 0x000018f80000-0x000019100000 : "user"
    [    0.675000] 0x00001de00000-0x00001e800000 : "sdpdata"
    [    0.681000] 0x00000ec40000-0x00000ec80000 : "lginit"
    [    0.688000] 0x000000540000-0x000000840000 : "kernel"
    [    0.694000] 0x000000840000-0x000001840000 : "lgapp"
    [    0.700000] 0x000001840000-0x000003040000 : "lgres"
    [    0.706000] 0x000011780000-0x000011f80000 : "opensrc"
    [    0.713000] 0x000005440000-0x00000a440000 : "addon"
    [    0.719000] 0x000016f80000-0x000018f80000 : "browser"
    [    0.725000] 0x000019100000-0x000019f00000 : "remain"
    [    0.732000] 0x00001eb40000-0x00001eb80000 : "hist"
    [    0.738000] 0x00001eb80000-0x00001ebc0000 : "env_nvm"
    [    0.744000] 0x00001ebc0000-0x00001ec00000 : "macadr"
    [    0.750000] 0x00001ec00000-0x00001f000000 : "bbminfo"
    [    0.757000] 0x00001f000000-0x000020000000 : "reserved"
    [    0.763000] 0x000000000000-0x000020000000 : "total"
    [    0.777000] VFS: Mounted root (squashfs filesystem) readonly on device 31:3.
    [    0.791000] VFS: Mounted lginit.
    [    0.795000] Freeing unused kernel memory: 152k freed
    [    0.828000] yaffs: dev is 32505880 name is "mtdblock24"
    [    0.833000] yaffs: passed flags ""
    [    0.837000] yaffs: Attempting MTD mount on 31.24, "mtdblock24"
    [    0.843000] yaffs: restored from checkpoint
    [    0.847000] yaffs_read_super: isCheckpointed 1
    [    0.853000] yaffs: dev is 32505863 name is "mtdblock7"
    [    0.859000] yaffs: passed flags ""
    [    0.862000] yaffs: Attempting MTD mount on 31.7, "mtdblock7"
    [    0.876000] yaffs: restored from checkpoint
    [    0.880000] yaffs_read_super: isCheckpointed 1
    [    0.907000] SQUASHFS error: Can't find a SQUASHFS superblock on mtdblock22
    [    0.917000] yaffs: dev is 32505873 name is "mtdblock17"
    [    0.923000] yaffs: passed flags ""
    [    0.926000] yaffs: Attempting MTD mount on 31.17, "mtdblock17"
    [    0.933000] yaffs: restored from checkpoint
    [    0.938000] yaffs_read_super: isCheckpointed 1
    [    0.946000] yaffs: dev is 32505875 name is "mtdblock19"
    [    0.952000] yaffs: passed flags ""
    [    0.955000] yaffs: Attempting MTD mount on 31.19, "mtdblock19"
    [    0.965000] yaffs: restored from checkpoint
    [    0.970000] yaffs_read_super: isCheckpointed 1
    [    0.979000] cramfs: checking physical address 0x2600000 for linear cramfs image
    [    0.986000] cramfs: linear cramfs image appears to be 22328 KB in size
    memsz :512
    cpumsz:316
    [    1.544000] [LG Driver Open Called]
    LG Driver Mode!
    [    1.551000] writed PID : 284
    [    1.554000] virt Mem:0x2b150000 -> phys mem:0x2b150000
    [    1.560000] pMapInfo->incCnt:0x00000000
    uclibc_version:0.9.29
    000001.565610:__main()] >> Entering osadap_init(0,0)
    000001.565745:__main()] >> Structure size :: mt(36), st(28), qt(80), tt(148)
    Memory Caller Tracer is off
    000001.568613:__main()] << Exiting osadap_init()
    000001.568914:__main()] >> InitPool  ]]]  [0x2b1c6000-0x2f1c6000]
    000001.569333:__main()] SM_MAT_POOL[  8] = 0x2b1c6000(0x028000)
    000001.569454:__main()] SM_MAT_POOL[ 16] = 0x2b1ee000(0x0a0000)
    000001.569569:__main()] SM_MAT_POOL[ 32] = 0x2b28e000(0x0f0000)
    000001.569658:__main()] SM_MAT_POOL[ 64] = 0x2b37e000(0x0a0000)
    000001.569794:__main()] SM_MAT_POOL[128] = 0x2b41e000(0x640000)
    000001.569896:__main()] SM_MAT_POOL[256] = 0x2ba5e000(0x780000)
    000001.569978:__main()] >> InitBuddy ]] Addr=0x2c1de000, Size=0x2fe8000
    000001.572307:__main()] >> Total Free Heap Size = 0x3f68000
    000001.574156:__main()] MODEL NAME : DVB-BCM3556
    000001.576898:__main()] OTA_ID : HE_DTV_GP2B_AFAAABAA[HE_DTV_GP2B_AFAAABAA]
    000001.578821:RootInit] Start Root... [    1.578]
    000001.580212:Keyboard] Enter Product mode if you want exit form Product, input "debug"
    000001.580563:RootInit] *** 00:00:00.000 nexus_display_module: Using BVN Configuration ID 14
    000001.581236:RootInit] Set lvdsMappingRule to JEIDA
    000001.601533:RootInit] *** 00:00:00.021 BCHP: Strap ddr config=0x1
    000001.601773:RootInit] *** 00:00:00.021 BCHP: Strapped for 32 bit UMA
    000001.604736:RootInit] ### 00:00:00.024 nexus_platform_pinmux: SUN_TOP_CTRL_PIN_MUX_CTRL_4 00480003
    000001.604896:RootInit]
    000001.604982:RootInit] ### 00:00:00.025 nexus_platform_pinmux: SUN_TOP_CTRL_PIN_MUX_CTRL_4 00480003
    000001.605086:RootInit]
    000001.617172:RootInit] *** 00:00:00.037 BHDR_FE: Power Management is DISABLED
    000001.617655:RootInit] *** 00:00:00.037 BHDR_FE: HDMI_RX_FE_0 Block Configuration
    000001.617810:RootInit] *** 00:00:00.037 BHDR_FE: HDMI_RX_FE_0 Equalizer: 0;  External Switch: 0; 3549 HPD Pin Disconnected: 0
    000001.618055:RootInit] *** 00:00:00.038 BHDR_FE: HDMI_RX_FE_0 Equalizer is DISABLED; CTL_1 4AFF8012
    000001.620237:RootInit] *** 00:00:00.040 nexus_hdmi_input: Power Management is DISABLED...
    000001.620413:RootInit] *** 00:00:00.040 nexus_hdmi_input: Power Management is DISABLED...
    000001.621291:RootInit] *** 00:00:00.041 nexus_hdmi_input: Power Management is DISABLED...
    000001.622209:RootInit] *** 00:00:00.042 nexus_audio_module: FW download not used
    000001.635671:RootInit] *** 00:00:00.055 nexus_video_decoder: FW download not used
    000001.787295:RootInit] *** 00:00:00.207 BXVD([00]): BXVD_Open() - Firmware revision: 150320
    000001.847153:RootInit] *** 00:00:00.267 nexus_frontend_3556: Initializating 3556 demodulator core...
    000001.855307:RootInit] *** 00:00:00.275 nexus_frontend_3556: Initializating 3556 demodulator core... Done
    000001.896856:RootInit] ---------------------------------------
    000001.897022:RootInit]  Found valid NVM Backup Data at Flash
    000001.897099:RootInit]  => Use this at Bootup time!
    000001.897171:RootInit] ---------------------------------------
    000001.909620:RootInit] NVM] ID set as 0xa8 : PageSize 128
    000001.910100:RootInit] ToolOptionDB nConfig =255
    000001.910540:RootInit] cableMode: 1
    000001.910660:RootInit] cable ID: b
    000001.910878:RootInit]  [PRJ_NAME:         dvb_bb_bcm3556] <UI_MAIN_PreInitializeCountry:3048>
    000001.910967:RootInit]  [RMM_GROUP_CODE:   0x0004] <UI_MAIN_PreInitializeCountry:3050>
    000001.911056:RootInit]  [RMM_COUNTRY_CODE: 0x444555: DEU] <UI_MAIN_PreInitializeCountry:3052>
    000002.247542:tFEInit ]
    000002.247762:tFEInit ] [F_  ___] FE_InitializeModule(Germany) START
    000002.248222:tFEInit ] [F_  ___] DDI_TU_Probe()
    000002.323524:tFEInit ] [T0  DDI] Probe PLL : TUNER_Z_TDFR_G1(TUNER_LGT10)
    000002.335926:RootInit] API_DDM_INIT_HDMISW Done!
    000002.336127:RootInit] [HW port] PDP models---
    000002.336229:RootInit] [HW port] FRC NONE
    000002.336325:RootInit] [HW port] LVDS
    000002.336405:RootInit] [HW port] DDR 512MB
    000002.336481:RootInit] [HW port] FHD panel
    000002.336558:RootInit] [HW port] GIP panel
    000002.336632:RootInit] [HW port] Non-OLED
    000002.343441:RootInit] Good!!! DDI_VIDEO_BCMInit : Success
    000002.356417:tFEInit ] [T0  DDI] >>> PROBE OK : PLL <<<
    000002.356595:tFEInit ] [T0  DDI] Probe DTV (DEMOD_CXD1978)
    000002.357206:tAUDInit] BKNI_P_GetTrackAllocEntry_resize: resizing from 4096->8192
    000002.359538:tAUDInit] BKNI_Malloc(linuxuser) top users:
        blocks,   bytes, filename:line
    000002.359700:tAUDInit]       2428,  466176, commonutils/vdb/3556/C0/bvdb.c:347
    000002.359786:tAUDInit]        390,   17160, magnum/portinginterface/vdc/3556/bvdc_bufferheap_priv.c:636
    000002.359873:tAUDInit]        259,   41440, ../magnum/basemodules/mem/bmem_system.c:253
    000002.368166:tFEInit ] [T0  DDI] >>> PROBE OK : DTV <<<
    000002.368338:tFEInit ] [T0  DDI] Probe ATV : TUNER_Z_TDFR_G1(TUNER_LGT10)
    000002.395445:tFEInit ] [T0  DDI] >>> PROBE OK : ATV <<<
    000002.395603:tFEInit ] [F_  ___] FE_ATV_Initialize()
    000002.396512:tFEInit ] [T_ LGT10] SmartTuneTable4TDFRG !!!
    000002.396672:tFEInit ] [T_ LGT10] SmartTuneTable4TDFRG !!!
    000002.396764:tFEInit ] [F_  ___] FE_DTV_Initialize()
    000002.396935:tFEInit ] [F_  ___] FE_InitializeModule() END
    000002.397052:tFEInit ]
    000002.397948:tFEInit ] FE PreinitTask Done!
    Now task is exiting(88dc40)
    OSA_DeleteTask(taskId = 2a) called, tId = 2a
    _OSA_cleanup_handle. clean thread (2a:tFEInit )
    000002.405308:RootInit] Initially Suspend Good Check Task

    000002.406332:n1_006  ] VDEC_Task_CheckGoodVideo at 605> Starting on port [0][0x19cdbe8]

    000002.406764:RootInit] *** 00:00:00.826 BHDR_FE: HDMI_RX_FE_0 Block Configuration
    000002.406942:RootInit] *** 00:00:00.826 BHDR_FE: HDMI_RX_FE_0 Equalizer: 0;  External Switch: 1; 3549 HPD Pin Disconnected: 0
    000002.407199:RootInit] *** 00:00:00.827 BHDR_FE: HDMI_RX_FE_0 Equalizer is DISABLED; CTL_1 4AFF8012
    000002.411052:RootInit] BHDR_P_HotPlugConnect_isr()...........!!
    000002.411343:RootInit] *** 00:00:00.831 nexus_hdmi_input: Power Management is DISABLED...
    000002.411592:RootInit] *** 00:00:00.831 nexus_hdmi_input: CH0 Manual HdmiInput_ConfgureAfterHotPlug: 0, VideoConnected: 0
    000002.411842:RootInit] *** 00:00:00.831 BHDR: CH0 ConfigureAfterHotPlug Interrupt Status: 0
    000002.412091:RootInit] *** 00:00:00.832 BHDR: CH0 Front End (HDMI_RX_FE_0_RESET_CONTROL) held in RESET: 80000000
    000002.474438:RootInit] NEXUS_Display_SetSettings : 128, 1 >>>>>>>>>>>>>>>>>>>>
    000002.496551:RootInit]
    000002.496689:RootInit] ================================================
    000002.496778:RootInit]         Power On Mode   :     REMOTE KEY(0x20)
    000002.496860:RootInit] ================================================
    000002.498035:RootInit] ==============================================================
    000002.498139:RootInit]         System activated by POWER_ON_BY_REMOTE_KEY[20]
    000002.498219:RootInit] ==============================================================
    000002.502677:RootInit]  ++++++++++++ Enter CM_ReadMap 3PON ++++++++++++
    000002.503707:tGFXInit]  /usr/local/etc/directfbrc was created

    000002.505824:tAUDInit] AUDIO PreinitTask Done!
    Now task is exiting(88dca4)
    OSA_DeleteTask(taskId = 2d) called, tId = 2d
    _OSA_cleanup_handle. clean thread (2d:tAUDInit)
    000002.523819:tGFXInit] #################### position = 0 0 1920 1080
    000002.533641:RootInit] No FRC chip
    000002.549798:tCMNvmRd] ==>> _gCNVM_Header.numOfVCHs: 496

    000002.559401:tUiPInit] ##########_MAIN_PreInitialize :: AUTO NUMBER[ 0 ]##############
    000002.559569:tUiPInit] cableMode: 1
    000002.559658:tUiPInit] cable ID: b
    000002.563299:tUiPInit] DDI_AUDIO_SetUserAnalogMode :: gAudDrvCommon.audIsPreSourceAutoAV = 0, eMode = 0
    000002.565512:tUiPInit] DDI_PQL_InitDB [ 0]

    Now task is exiting(7e23d0)
    OSA_DeleteTask(taskId = 35) called, tId = 35
    _OSA_cleanup_handle. clean thread (35:tUiPInit)
    000002.571414:RootInit] FRC Initialize Task Done!
    [SIGCHLD]pid(310) is killed
    000002.635276:tGFXInit]  View allocation by socket: Disabled!

    000002.635454:tGFXInit]  GPU Debug Disabled!

    000002.647529:tGFXInit] <GFXOSD> EnableVirtualOSD(0)
    Now task is exiting(481df0)
    OSA_DeleteTask(taskId = 2d) called, tId = 2d
    _OSA_cleanup_handle. clean thread (2d:tCMNvmRd)
    000002.776862:tGFXInit] GFXOSD Task done!
    Now task is exiting(88dec4)
    OSA_DeleteTask(taskId = 34) called, tId = 34
    _OSA_cleanup_handle. clean thread (34:tGFXInit)
    000002.856431:RootInit] Font(/mnt/lg/res/lgfont/tt7268m_804.ttf) has opened
    000002.871848:RootInit]  country code: [0x444555]
    000002.882646:RootInit] ************************************************
    000002.882835:RootInit]  _MAIN_InitCountry [country:0x444555][RMM_COUNTRY_CODE:0x444555:DEU]
    000002.882920:RootInit] ************************************************
    000002.921597:RootInit] Set Video Block --> ON
    000002.933527:RootInit] PreprocSetMediaPath 0
    000003.082264:RootInit]  DDI_SDEC_SetInputConfig at 4937> Same Setting Type CH [0]

    000003.634112:tCMMain ] DDI_VDEC_Stop > Already Stopped. Return OK !

    000003.647237:tCMMain ] *** 00:00:02.067 BXVD_DMV2([00][00]): Display Manager: [v02.04.0001]
    000003.657147:tCMMain ] *** 00:00:02.077 nexus_audio_input: Post Processing Stage 0x2c2e0830 for destination 0x2c216eb8 (port 10)
    000003.702425:tCMMain ] *** 00:00:02.122 nexus_astm: Stc source: Adaptive
    000003.714059:tCMMain ]  NEXUS_Astm_P_Start> ASTM starting
    000003.714491:tCMMain ] DDI_VIDEO_VBI_Ttx_Enable Line[491]: Failed

    000003.723795:RootInit] ----- path control ----

    000003.743869:RootInit] Font(/mnt/lg/res/lgfont/lg_display_eu_newdingbet.ttf) has opened
    000003.986169:RootInit] MSDL(0): /mnt/addon/browser/opt/msdl &

    000004.012231:RootInit] [system(/mnt/addon/browser/opt/msdl &),  pid : 358]
    000004.104354:RootInit] MSDL(1): /mnt/addon/browser/opt/msdl -1 &

    000004.107240:RootInit] [system(/mnt/addon/browser/opt/msdl -1 &),  pid : 371]
    [0] main: init ssl
    [1] main: init ssl
     _SourcePendingCB :=========================================================
    000004.172694:n1_002  ]  FirstPts([1 0]pts 0xc55afef5, stc 0xc55a5d87 diff 918 mSec)
     _SourcePendingCB : ------------- source pending occurred -----------------
     _SourcePendingCB :=========================================================
    000004.202335:tUiMain ] Model Name = 50PK950-ZA

    000004.212936:tVIDEO  ]  S Transition(TOGGLE) !
    000004.215520:taskFE  ] [F_  CMN] ST(255), QU(255), PKE(  0), AGC(   0) ), SNR(  0), BER(4294.967295[-4])
     VIDEO_SetRTS : RTS configuration Start _____

     Frame Rate 6, refresh rate 50000[Hz]


     Display Output is non Free Run 50[Hz]

    000004.233559:n1_000  ] ### 00:00:02.653 nexus_vdb: Displayed Aspect Ratio 3, Source Aspect Ratio 6, DisplaySourceAs 0x0
    000004.273935:n1_000  ] *** 00:00:02.693 nexus_video_adj: MAD is not permitted in the current usage mode.  Disabling MAD.
    [1] server ca: /mnt/browser/etc/certstore/trusted_cas.pem
    [0] server ca: /mnt/browser/etc/certstore/trusted_cas.pem
     VIDEO_SetRTS : RTS configuration End _____
     _SourcePendingCB :=========================================================
     _SourcePendingCB : ------------- source pending occurred -----------------
     _SourcePendingCB :=========================================================
     VIDEO_SetRTS : RTS configuration Start _____

     Frame Rate 6, refresh rate 50000[Hz]

    000004.388804:n1_000  ] ### 00:00:02.808 nexus_vdb: Displayed Aspect Ratio 3, Source Aspect Ratio 6, DisplaySourceAs 0x0
    000004.389218:n1_000  ] *** 00:00:02.809 nexus_video_adj: MAD is not permitted in the current usage mode.  Disabling MAD.
    000004.412681:n1_000  ] *** 00:00:02.832 nexus_video_adj: MAD is not permitted in the current usage mode.  Disabling MAD.
     VIDEO_SetRTS : RTS configuration End _____
    000004.499207:tPQPrelo] *** 00:00:02.919 nexus_video_adj: MAD is not permitted in the current usage mode.  Disabling MAD.
    [1] TV_OpenInterface: index 1
    pidMSDL 372
    [1] TV_OpenInterface: Shared memory address 0x2ad54000
    [0] TV_OpenInterface: index 0
    pidMSDL 370
    [0] TV_OpenInterface: Shared memory address 0x2ad54000
    000004.572368:tPQPrelo] PQ PreloadTask Done!
    000004.572663:tVIDEO  ]  S Format is Vaild(GOOD) !
    Now task is exiting(88dc04)
    OSA_DeleteTask(taskId = 5c) called, tId = 5c
    _OSA_cleanup_handle. clean thread (5c:tPQPrelo)
    000004.573446:tVIDEO  ] ### 00:00:02.993 nexus_vdb: Displayed Aspect Ratio 3, Source Aspect Ratio 6, DisplaySourceAs 0x0
    000004.574044:tVIDEO  ] *** 00:00:02.994 nexus_video_adj: MAD is not permitted in the current usage mode.  Disabling MAD.
    000004.651286:tVIDEO  ] *** 00:00:03.071 nexus_video_adj: MAD is not permitted in the current usage mode.  Disabling MAD.
    000004.651836:tVIDEO  ] *** 00:00:03.071 nexus_video_adj: MAD is not permitted in the current usage mode.  Disabling MAD.
    000004.652163:tVIDEO  ] *** 00:00:03.072 nexus_video_adj: MAD is not permitted in the current usage mode.  Disabling MAD.
    000004.652516:tVIDEO  ] *** 00:00:03.072 nexus_video_adj: MAD is not permitted in the current usage mode.  Disabling MAD.
    000004.722897:n1_002  ] *** 00:00:03.142 astmlib: The presentation timer first runs. Start gethering TSM info and run the next timer after 1000 msec
    000004.732977:tVIDEO  ] *** 00:00:03.152 nexus_video_adj: MAD is not permitted in the current usage mode.  Disabling MAD.
    000004.905528:tCMMain ]  nextAudioType : 0x2 vs curAudioType : 0x4

    000004.976867:tVIDEO  ] waiting until sync form vdec 1 !
    000005.007519:tCMMain ] ADEC_Stop :: DDI_ADEC_SyncAV() & StopAstm is called!!!

    000005.008458:tCMMain ]  NEXUS_Astm_P_Stop> ASTM stopping
    000005.017437:tVIDEO  ] waiting until sync form vdec 2 !
    000005.037551:tCMMain ] *** 00:00:03.457 nexus_audio_input: Post Processing Stage 0x2c2e0830 for destination 0x2c216eb8 (port 10)
    000005.058240:tVIDEO  ] waiting until sync form vdec 3 !
    000005.070637:tCMMain ]  NEXUS_Astm_P_Start> ASTM starting
    000005.093332:tUiMain ] !!!Error BERR_INVALID_PARAMETER(0x2) at /home/work/jungkil.woo/gp2_release/trunk/os/bcm35xx_linux/nexus5.1a/nexus/modules/fr2
    000005.098953:tVIDEO  ] waiting until sync form vdec 4 !
    000005.139597:tVIDEO  ] waiting until sync form vdec 5 !
    000005.180225:tVIDEO  ] waiting until sync form vdec 6 !
    000005.181528:TIMER_E ]  LGE_FirstPtsPassed
    000005.220856:tVIDEO  ]  S DTV Format is Stable(SCREEN ON) !
    000005.252946:n1_002  ]  BCM_FirstPtsPassed([2 11]pts 0xc55b0279, stc 0xc55b1b6d diff 70 mSec aDiff 5 mSec)
    000005.557029:tUiMain ] API_AUDIO_SPDIFOutBlock():: Sleep 30 ms
    000005.644212:tVIDEO  ] ### 00:00:04.064 nexus_vdb: Displayed Aspect Ratio 3, Source Aspect Ratio 6, DisplaySourceAs 0x0
    000005.644622:tVIDEO  ] *** 00:00:04.064 nexus_video_adj: MAD is not permitted in the current usage mode.  Disabling MAD.
    000005.747710:tVIDEO  ] Set Video Block --> OFF
    000005.747897:tVIDEO  ]  INPUT CHANGE End!
    000006.072861:n1_002  ] *** 00:00:04.492 astmlib: The presentation timer first runs. Start gethering TSM info and run the next timer after 1000 msec
    000006.544058:USBHP   ] USB Input Num : 2  USB Hub Level : 1
    Checking & Importing debug symbols from file /lg/lgapp/RELEASE.sym
    Checking & Importing debug symbols from file /mnt/lg/res/lgres/RELEASE.sym
    32bit symbol Hash Mode
    nTxtSyms     = 69233    6.704000] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
    0m
    pSymTabBase  = [0x[    6.712000] ehci-brcm ehci-brcm.0: Broadcom STB EHCI
    4fc98014..0x4fd62d60)
    [    6.720000] ehci-brcm ehci-brcm.0: new USB bus registered, assigned bus number 1
    pSymHashBase = [0x4fd62d64..0x4fda6728)
    pSymStrBase  = [0x4ff8fc13..0x4bf739)
    nDwarfLst    = 1670
    pDwarfLst    = [0x4fda6738..0x4fda9b68)
    pDwarfData   = [0x4fda9b68..0x4ff8fc13)
    94 ms elapsed in importing symbols
    000006.703503:RootInit] blkdevname = /dev/mtdblock10

    000006.703711:Ro[    6.762000] ehci-brcm ehci-brcm.0: irq 34, io mem 0x10780300
    otInit] RA Old value = 256

    [    6.776000] ehci-brcm ehci-brcm.0: USB 0.0 started, EHCI 1.00
    [    6.789000] usb usb1: New USB device found, idVendor=1d6b, idProduct=0002
    [    6.796000] usb usb1: New USB device strings: Mfr=3, Product=2, SerialNumber=1
    [    6.803000] usb usb1: Product: Broadcom STB EHCI
    [    6.808000] usb usb1: Manufacturer: Linux 2.6.31-1.0 ehci_hcd
    [    6.813000] usb usb1: SerialNumber: ehci_hcd
    [    6.838000] usb usb1: configuration #1 chosen from 1 choice
    [    6.847000] hub 1-0:1.0: USB hub found
    [    6.855000] hub 1-0:1.0: 2 ports detected
    [    6.876000] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
    [    6.883000] ohci-brcm ohci-brcm.0: Broadcom STB OHCI
    [    6.889000] ohci-brcm ohci-brcm.0: new USB bus registered, assigned bus number 2
    [    6.896000] ohci-brcm ohci-brcm.0: irq 35, io mem 0x10780400
    [    6.975000] usb usb2: New USB device found, idVendor=1d6b, idProduct=0001
    [    6.982000] usb usb2: New USB device strings: Mfr=3, Product=2, SerialNumber=1
    [    6.989000] usb usb2: Product: Broadcom STB OHCI
    [    6.994000] usb usb2: Manufacturer: Linux 2.6.31-1.0 ohci_hcd
    [    7.000000] usb usb2: SerialNumber: ohci_hcd
    [    7.008000] usb usb2: configuration #1 chosen from 1 choice
    [    7.020000] hub 2-0:1.0: USB hub found
    [    7.025000] hub 2-0:1.0: 2 ports detected
    [    7.040000] Initializing USB Mass Storage driver...
    [    7.053000] usbcore: registered new interface driver usb-storage
    [    7.059000] USB Mass Storage support registered.
    000007.066578:RootInit] [system(insmod /mnt/lg/res/lgres/btusb.ko),  pid : 390]
    [    7.290000] usb 1-2: new high speed USB device using ehci-brcm and address 3
    [    7.354000] usbcore: registered new interface driver btusb
    000007.373369:RootInit] [system(insmod /mnt/lg/res/lgres/usbabs.ko),  pid : 394]
    000007.416484:RootInit] [system(insmod /mnt/lg/res/lgres/wl.ko),  pid : 397]
    [    7.425000] usb 1-2: New USB device found, idVendor=0424, idProduct=2512
    [    7.432000] usb 1-2: New USB device strings: Mfr=0, Product=0, SerialNumber=0
    [    7.447000] usb 1-2: configuration #1 chosen from 1 choice
    [    7.464000] hub 1-2:1.0: USB hub found
    [    7.470000] hub 1-2:1.0: 2 ports detected
    [    7.600000] usb 2-1: new full speed USB device using ohci-brcm and address 2
    [    8.228000] usb 2-1: New USB device found, idVendor=0a5c, idProduct=2147
    [    8.235000] usb 2-1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
    [    8.242000] usb 2-1: Product: BCM2046B1 ROM
    [    8.246000] usb 2-1: Manufacturer: Broadcom Corp
    [    8.251000] usb 2-1: SerialNumber: 001EB21A034D
    [    8.263000] usb 2-1: configuration #1 chosen from 1 choice
    [    8.289000] BTUSB device now attached to USBBT-194
    [    8.403000] usb 1-2.1: new high speed USB device using ehci-brcm and address 4
    [    8.514000] usb 1-2.1: New USB device found, idVendor=0781, idProduct=5530
    [    8.521000] usb 1-2.1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
    [    8.528000] usb 1-2.1: Product: Cruzer
    [    8.532000] usb 1-2.1: Manufacturer: SanDisk
    [    8.536000] usb 1-2.1: SerialNumber: 3349711AFAD0CC4C
    [    8.545000] usb 1-2.1: configuration #1 chosen from 1 choice
    [    8.564000] scsi0 : SCSI emulation for USB Mass Storage devices
    [    8.584000] scsi 0:0:0:0: Direct-Access     SanDisk  Cruzer           8.02 PQ: 0 ANSI: 0 CCS
    [    8.607000] sd 0:0:0:0: [sda] 7856127 512-byte logical blocks: (4.02 GB/3.74 GiB)
    [    8.617000] sd 0:0:0:0: [sda] Write Protect is off
    [    8.622000] sd 0:0:0:0: [sda] Assuming drive cache: write through
    [    8.638000] sd 0:0:0:0: Attached scsi generic sg0 type 0
    [    8.644000] sd 0:0:0:0: [sda] Assuming drive cache: write through
    [    8.650000]  sda:
    [    8.654000] scsi 0:0:0:1: CD-ROM            SanDisk  Cruzer           8.02 PQ: 0 ANSI: 0
    [    8.665000]  sda1
    [    8.681000] usb 1-2.2: new high speed USB device using ehci-brcm and address 5
    [    8.715000] scsi 0:0:0:1: Attached scsi generic sg1 type 5
    [    8.730000] sd 0:0:0:0: [sda] Assuming drive cache: write through
    [    8.737000] sd 0:0:0:0: [sda] Attached SCSI removable disk
    [    8.779000] usb 1-2.2: New USB device found, idVendor=043e, idProduct=3001
    [    8.786000] usb 1-2.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
    [    8.793000] usb 1-2.2: Product: Remote Download Wireless Adapter
    [    8.799000] usb 1-2.2: Manufacturer: Broadcom
    [    8.804000] usb 1-2.2: SerialNumber: 0
    [    8.820000] usb 1-2.2: configuration #1 chosen from 1 choice
    000010.925885:tUiMain ] <GFXOSD> DisableVirtualOSD(0)
    [   11.343000] wl: module license 'Proprietary' taints kernel.
    [   11.349000] Disabling lock debugging due to kernel taint
    [   11.821000] [dbus_usbos_probe:1002] devpath [2.2]
    [   11.827000] usbcore: registered new interface driver dbus_usbdev
    000011.847770:RootInit] [system(ifconfig eth0 up),  pid : 438]
    [   11.854000] bcmemac: eth0 NIC Link is Down
    000011.861225:RootInit] [system(ifconfig lo 127.0.0.1 netmask 255.0.0.0),  pid : 440]
    000011.890449:RootInit] networkmanager is invoked!!
    000011.897602:RootInit] network manager ret = 8195
    000011.897643:SSU_Main] [gCurVerSoftware = 0x04200011]
    000011.898109:SSU_Main] ota id ; ...HE_DTV_GP2B_AFAAABAA
    000012.056441:tUiMain ] [_MAIN_MfsPrintEventId] msg=c1002, param[0]=0, param[1]=0, param[2]=0, param[3]=0
    000012.067159:tUiMain ] [_MAIN_MfsPrintEventId] msg=c1006, param[0]=0, param[1]=4, param[2]=0, param[3]=0
    000012.077634:tUiMain ] [_MAIN_MfsPrintEventId] msg=c1009, param[0]=3, param[1]=1265396976, param[2]=0, param[3]=0
    000012.098545:RootInit] network manager ret = 0
    000012.100579:RootInit] API_NM_RegisterEventAll() = 0
    000012.105045:RootInit] MAIN PostInit Done!
    000012.108855:RootInit] MAIN_Root() Task Exit
    000012.130202:tImageCa]




     UI_MAIN_ImagePreLoadingTask start.........






    000012.130768:tImageCa]   _MAIN_InitMtxLockB.........

    000012.260996:RootInit] findSymByAddr(88e454) takes 151 ms
    Now task is exiting(MAIN_Root)
    OSA_DeleteTask(taskId = 22) called, tId = 22
    _OSA_cleanup_handle. clean thread (22:RootInit)
    Now task is exiting(BT_Task_Proc)
    OSA_DeleteTask(taskId = 62) called, tId = 62
    _OSA_cleanup_handle. clean thread (62:BtTask  )
    [   13.514000] wl0: link up (wlan0)

    ----------------------------------------------
                 Launching LGBrowser4
         Revision: 706. build_20101013_145842
    ----------------------------------------------

       ~~~~~~~~~~~~~~~~~~~~~~~~~~| DirectFB 1.2.7 |~~~~~~~~~~~~~~~~~~~~~~~~~~
            (c) 2001-2008  The world wide DirectFB Open Source Community
            (c) 2000-2004  Convergence (integrated media) GmbH
          ----------------------------------------------------------------

    (*) DirectFB/Core: Single Application Core. (2010-02-08 02:07)
    (*) DirectFB/Graphics: LG GPUDDI(DEVMEM) 0.1 (LG Electronics Inc.)
    (*) DirectFB/Core/WM: Default 0.3 (directfb.org)
    (!) [gpuddi_layer.c:212-gpuddiTestRegion]: Error, Layer[0] does not have back buffer for double-buffering(BACKVIDEO mode).
    (!) [gpuddi_layer.c:273-gpuddiTestRegion]: width:1280, height:720, dest:(0,0-0x0), source:(0,0-1280x720)
    (!) DirectFB/DirectFBCreate: Setting desktop buffer mode failed!
         -> No virtual resolution support or not enough memory?
            Falling back to system back buffer.
    000017.194120:tUiMain ] [_MAIN_MfsPrintEventId] msg=8e411, param[0]=0, param[1]=0, param[2]=0, param[3]=3835
    [   17.206000] FAT: utf8 is not a recommended IO charset for FAT filesystems, filesystem will be case sensitive!
    000017.241140:tUiMain ] [_MAIN_MfsPrintEventId] msg=8e413, param[0]=0, param[1]=255, param[2]=0, param[3]=34
    >> Used default DVB EMULATOR library!
    >>> [Browser] [lb4wk.c: 2640: main()] Browser resolution : 1280x720
    >>> [Browser] [lb4wk.c: 2655: main()] Number of args : 2; run3556 0

    (lb4wk:475): GLib-WARNING **: getpwuid_r(): failed due to unknown user id (0)

       ~~~~~~~~~~~~~~~~~~~~~~~~~~| DirectFB 1.2.7 |~~~~~~~~~~~~~~~~~~~~~~~~~~
            (c) 2001-2008  The world wide DirectFB Open Source Community
            (c) 2000-2004  Convergence (integrated media) GmbH
          ----------------------------------------------------------------

    (*) DirectFB/Core: Single Application Core. (2010-02-08 02:07)
    (*) DirectFB/Input: =====>> driver_get_info
    (*) DirectFB/Input: =====>> driver_get_available
    (*) DirectFB/Input: =====>> driver_open_device
    (*) Direct/Thread: Started 'Keyboard Input' (-1) [INPUT OTHER/OTHER 0/0] <8388608>...
    (*) DirectFB/Input: Keyboard 0.9 (directfb.org)
    (*) DirectFB/Graphics: LG GPUDDI(DEVMEM) 0.1 (LG Electronics Inc.)
    (*) DirectFB/Core/WM: Default 0.3 (directfb.org)
    (!) [gpuddi_layer.c:212-gpuddiTestRegion]: Error, Layer[0] does not have back buffer for double-buffering(BACKVIDEO mode).
    (!) [gpuddi_layer.c:273-gpuddiTestRegion]: width:1280, height:720, dest:(0,0-0x0), source:(0,0-1280x720)
    (!) DirectFB/DirectFBCreate: Setting desktop buffer mode failed!
         -> No virtual resolution support or not enough memory?
            Falling back to system back buffer.
    >>> [Browser] [gdkdisplay-directfb.c : 211: IA__gdk_display_open] width : 1280, height : 720
    000019.493721:n1_019  ] <GPU> layer4, GPU_LAYER_CONFIG_WIDTH(x:0,w:1280)
    000019.493947:n1_019  ] <GPU> layer4, GPU_LAYER_CONFIG_HEIGHT(y:0,h:720)
    (*) GDK/DirectFB: System visual ARGB
    (*) Direct/Thread: Started 'EventBufferFeed' (522) [MESSAGING OTHER/OTHER 0/0] <8388608>...
    initializeResourceMonifor initialized.
     (!!!)  *** UNIMPLEMENTED [IA__gdk_window_set_type_hint] *** [gdkwindow-directfb.c:2163]
     (!!!)  *** UNIMPLEMENTED [IA__gdk_window_enable_synchronized_configure] *** [gdkwindow-directfb.c:2627]
     (!!!)  *** UNIMPLEMENTED [IA__gdk_window_set_icon_list] *** [gdkwindow-directfb.c:1996]
     (!!!)  *** UNIMPLEMENTED [IA__gdk_window_set_icon] *** [gdkwindow-directfb.c:2010]
     (!!!)  *** UNIMPLEMENTED [IA__gdk_window_unmaximize] *** [gdkwindow-directfb.c:2145]
     (!!!)  *** UNIMPLEMENTED [IA__gdk_window_unstick] *** [gdkwindow-directfb.c:2070]
     (!!!)  *** UNIMPLEMENTED [IA__gdk_window_deiconify] *** [gdkwindow-directfb.c:2048]
     (!!!)  *** UNIMPLEMENTED [IA__gdk_window_unfullscreen] *** [gdkwindow-directfb.c:2605]
     (!!!)  *** UNIMPLEMENTED [IA__gdk_window_set_keep_above] *** [gdkwindow-directfb.c:2613]
     (!!!)  *** UNIMPLEMENTED [IA__gdk_window_set_keep_below] *** [gdkwindow-directfb.c:2621]
    >>> [Browser] [lb4wk.c: 2836: main()] browser_applicatio : 0, just open browser as BackGround!!
    >>> [Browser] [lb4wk.c: 887: load_started_cb()]
    >>> [Browser] [lb4wk.c: 2138: load_status_changed_cb()] WEBKIT_LOAD_PROVISIONAL; url : (null)
    >>> [Browser] [lb4wk.c: 2090: register_commit_timer()] For init.html and netError.html, do not set timer!!
     (!!!)  *** UNIMPLEMENTED [IA__gdk_window_configure_finished] *** [gdkwindow-directfb.c:2633]
    >>> [Browser] [lb4wk.c: 2175: load_status_changed_cb()] WEBKIT_LOAD_COMMITTED : file:///mnt/browser/pages/init.html
    >>> [Browser] [lb4wk.c: 2111: register_load_timer()] For init.html and netError.html, do not set timer!!
    >>> [Browser] [lb4wk.c: 303: progress_change_cb()] bStopped : 0; bEscaped : 0; browser_application : 0; so just RETURN
    (*) Direct/Interface: Loaded 'FT2' implementation of 'IDirectFBFont'.
    >>> [Browser] [lb4wk.c: 2189: load_status_changed_cb()] WEBKIT_LOAD_FINISHED : file:///mnt/browser/pages/init.html
    >>> [Browser] [lb4wk.c: 2235: load_done()] Loading SUCCESS; url : file:///mnt/browser/pages/init.html
    >>> [Browser] [lb4wk.c: 303: progress_change_cb()] bStopped : 0; bEscaped : 0; browser_application : 0; so just RETURN
    000031.437405:tUiMain ] [_MAIN_MfsPrintEventId] msg=c1008, param[0]=2, param[1]=52, param[2]=0, param[3]=721915904
    000036.753485:tImageCa]
    1) input list: �� 2.5MB


    000048.623699:tImageCa]
    2) emf list: �� 5.3MB


    000065.322402:tImageCa]
    3) guide: �� 0.9MB


    000078.521026:tImageCa]
    4) home menu: �� 2.5MB


    000082.455814:tImageCa]
    5) emf pnp: ��0.4MB


    Now task is exiting(UI_MAIN_ImagePreLoadingTask)
    OSA_DeleteTask(taskId = 66) called, tId = 66
    _OSA_cleanup_handle. clean thread (66:tImageCa)