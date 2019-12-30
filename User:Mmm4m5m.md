**My Log**

Tested on: 32LD465-ZA, Saturn 7, firmware version 3.03.11

## TV menus

### "EZ ADJUST" and "IN START"

  -
    wiki LIRC codes works with "Novii Remote" (PDA WinCE)
    default password: 0413

### "TV Software Update(Expert)"

  -
    plug USB flash
    press
    <Menu>
    , open "Option" menu (select left side)
    press <FAV> x7 times

### "Installation"

  -
    hold "Menu" until (big) menu disappear
    type "1105" and <OK>

Or press "IN START", type password and press

<Menu>

## RS232 connection - quick notes

### Check [Basic RS-232C connection setup](Basic_RS-232C_connection_setup "wikilink")

  -
    compare with user manual for your TV model
    you need normal null modem (crossover/reversed) RS232 cable
    USB to RS232 device could be used
    (http://www.sparkfun.com/products/10270 - "CAB-10270" - tested under
    Ubuntu Lucis, based on chip PL-2303). Small research about
    good/preferred USB to RS232 devices for Linux: brands ATEN or FTDI,
    based on chip PL-2303 or FT232R

### Terminal programs

  -
    putty is preferred and very easy. You need to select "serial"
    connection and adjust the speed: 9600 for debug, 115200 for
    bootloader
    minicom - start it with '-s' option (setup). Under "Serial port
    settings": "9600 8N1" for debug, "115200 8N1" for bootloader.
    Hardware flow control OFF (I used 3 cables connection: TxD, RxD,
    GND). Under "Modem and dialing": clear all command strings. Note:
    minicom can't send F9/F10 (or it is not very easy)
    NOTE: rz command (zmodem file transfer) does not work\! (Saturn 6
    and Saturn 7)

### Menu "EZ-ADJUST"

Under "System 1", change "Debug Status" from "RELEASE" to "EVENT"

  -
    for bootloader - power off TV (using remote control), then power on
    and press "ESC" key. You should get command prompt: "saturn7 \#"
    for debug - simply connect RS232 cable, press "F9" (if everything is
    correct, you will see feedback on your screen). Then press "F10" to
    enter debug. Note: debug password is not needed (Saturn 7, firmware
    version 3.03.11)

## bootloader

### bootloader - "help"

`saturn7 # help`
`?       - alias for 'help'`
`base    - print or set address offset`
`bbm     - nand bad block management`
`bootm   - boot application image from memory`
`bootp   - boot image via network using BootP/TFTP protocol`
`chkmem  - memory copy test`
`cmp     - memory compare`
`cp      - memory copy`
`cp2ram  - copy to ram for partition name`
`crc32   - checksum calculation`
`dcache  - enable or disable data cache`
`debug   - debug release or event or debug`
`defaultenv      - set default env`
`dplogo  - display logo picture during bootloader`
`eraseall        - erase the whole of a MTD partition`
`estart  - EMAC start`
`go      - start application at address 'addr'`
`help    - print online help`
`i2c_init  - i2c initialization`
`i2c_r   - i2c read`
`i2c_rb  - i2c read for one byte`
`i2c_wb  - i2c write for one byte`
`iprobe  - probe to discover valid I2C chip addresses`
`load    - downlaod image file using tftp, and write on flash`
`loadz   - downlaod image file using zmodem, and write on flash`
`loop    - infinite loop on address range`
`lzo     - uncompress uImage`
`macaddr - setup EMAC MAC addr`
`md      - memory display`
`micom_i2c       - micom i2c test`
`mm      - memory modify (auto-incrementing)`
`mtdinfo - edit or add or remove mtdinfo`
`mtest   - simple RAM test`
`mw      - memory write (fill)`
`nand    - NAND sub-system`
`nanddump        - dump the contents of raw NAND chips`
`nandset - nand clock set`
`nandwrite       - write to the specified MTD device with img file`
`nboot   - boot from NAND device`
`nm      - memory modify (constant address)`
`nvmdbg  - eeprom test progrm`
`ping    - send ICMP ECHO_REQUEST to network host`
`printenv- print environment variables`
`rarpboot- boot image via network using RARP/TFTP protocol`
`reboot  - Perform RESET of the CPU`
`reset   - Perform RESET of the CPU`
`revert  - revert to normal mode`
`run     - run commands in an environment variable`
`rz      - downlaod image file,though zmodem`
`saveenv - save environment variables to persistent storage`
`setboot - set boot type(root filesystem)`
`setenv  - set environment variables`
`showdqs - get dqs value from auto dqs`
`silent  - silent all or nothing`
`swu     - downlaod epk image file from tftp, and write on flash`
`swum    - downlaod epk image file from fat32, and write on flash`
`swuz    - downlaod epk image file from zmodem, and write on flash`
`tftpboot- boot image via network using TFTP protocol`
`tick    - show time tick`
`usb     - USB sub-system`
`version - print monitor version`
`xip     - copy to ram for xip`

### bootloader - "info" commands

`saturn7 # printenv`
`bootcmd=xip lgapp; xip lgfont; cp2ram kernel 0x84000000; bootm 0x84000000`
`bootdelay=3`
`baudrate=115200`
`lserverip=165.186.175.92`
`ipaddr=192.168.0.10`
`serverip=192.168.0.1`
`gatewayip=192.168.0.1`
`netmask=255.255.255.0`
`bootargs=root=/dev/mtdblock3 lginit=/dev/mtdblock4 rootfstype=squashfs`
`userpath=`
`hostname=saturn7`
`lpj=167424`
`rootfs=flash`
`autoboot=n`
`verify=n`
`appxip=y`
`fontxip=y`
`silent=y`
`silent_app=y`
`silent_ker=y`
`lock_time=0`
`enable_probe=0`
`stdin=serial`
`stdout=serial`
`stderr=serial`
`ethact=emac`

`Environment size: 488/131068 bytes`

`saturn7 # usb`
`USB is stopped. Please issue 'usb start' first.`
`saturn7 # usb start`
`(Re)start USB...`
`USB     :`
`??? Waiting for Peripheral Connecting Fail...`
`usb init failed`
`Error, couldn't init Lowlevel part`

`saturn7 # base`
`Base Address: 0x00000000`

`saturn7 # version`

`U-Boot 1.1.6 (Jul  5 2010 - 09:59:39)`

`Build User   : olivetree.park@swfarm-l6`
`Boot 1st Ver : 3.00.01`
`Boot 2nd Ver : 0.01.16`

### bootloader - some changes

`saturn7 # silent`
`Usage:`
`silent  - silent all or nothing`

`silent [all | nothing]`

`saturn7 # silent nothing`

`Saving Environment to NAND...`
`bootargs  = root=/dev/mtdblock3 lginit=/dev/mtdblock4 rootfstype=squashfs`
`bootcmd   = xip lgapp; xip lgfont; cp2ram kernel 0x84000000; bootm 0x84000000`
`rootfs    = flash`
` `
`Erasing Nand (0x000a0000+0x00020000) ---> OK`
`Writing Nand (0x000a0000+0x00020000) ---> OK`
`Erasing Nand (0x000c0000+0x00020000) ---> OK`
`Writing Nand (0x000c0000+0x00020000) ---> OK`

`saturn7 # debug`
`Cur : EVENT`

`saturn7 # debug debug`

`Saving Environment to NAND...`
`bootargs  = root=/dev/mtdblock3 lginit=/dev/mtdblock4 rootfstype=squashfs`
`bootcmd   = xip lgapp; xip lgfont; cp2ram kernel 0x84000000; bootm 0x84000000`
`rootfs    = flash`

`Erasing Nand (0x000a0000+0x00020000) ---> OK`
`Writing Nand (0x000a0000+0x00020000) ---> OK`
`Erasing Nand (0x000c0000+0x00020000) ---> OK`
`Writing Nand (0x000c0000+0x00020000) ---> OK`

`saturn7 # debug`
`Cur : DEBUG`

### bootloader - "reboot"

`saturn7 # reboot`
`U-Boot 1.1.6 (Jul  5 2010 - 09:59:39)`

`[CP0config] 0x80040483`
`[ Baudrate] 115200`
`Board   : MSTAR TITANIA (CPU speed is 504MHz, Memory clock is 1300MHz)`
`DRAM    : 256MB`
`NAND    : 128MB`
`MIU0 DQS: 0x54, MIU1 DQS: 0x44`
`TB:0x81000000,MB:0x80f80000,GD:0x80f5ffa4,SP:0x80f5ff80`

`[ 189] BootSplash Start`
`   -> NVM OK! panelPowOnToData=20, dataToLampOn=3 pnlpwrseq.nRLOntoDimSig = 0`
`          ==> panel_on =1`
`          ==> panel retry = 1  `
`[ 242] ~BG_PowerSeqTask: Panel ON (panelPowOnToData=20, nRLOntoDimSig*10=0)`
`[ 249] Copy "logo (239104 bytes)" from 0x00920000 to 0xa2000000`
`       systemtype= 1, pnlpwm.vbrBFreq50hz=100 , pnlpwm.vbrBFreq60hz = 120`
`[ 269] Scaler REG Init: FHD Panel, S7 TCON`
`S7 TCON 32inch`
`[ 300] ~BG_PowerSeqTask: PWM & Scaler REG`
`[ 331] ~BG_PowerSeqTask: SOE/POL`
`[ 340] ...done (2627 KB/s)`
`[ 389] ~BG_PowerSeqTask: DPM/HCONV`
`[ 423] ~BG_PowerSeqTask: VDD EVEN/ODD`
`[ 468] ~BG_PowerSeqTask: VST`
`[ 484] ~BG_PowerSeqTask: GCLK`
`[ 490] BootSplash End`
`[ 492] Copy "lgapp (7186558 bytes)" from 0x01c40000 to 0x82000000`
` ==> bMirrorMode = 0x0`
`          ==> inv_on =1`
`          ==>  inv retry = 1  `
`[ 538] ~BG_PowerSeqTask: Inverter ON`
`[ 919] ...done (16830 KB/s)`
`This is not xip image!`
`[1431] Copy "kernel (2642682 bytes)" from 0x01920000 to 0x84000000`
`[1584] ...done (17272 KB/s)`
`[1587] ## Booting image at 84000000 ...`
`   Image Name:   MIPS Linux-2.6.26`
`   Image Type:   MIPS Linux Kernel Image (lzo compressed)`
`   Data Size:    2642618 Bytes =  2.5 MB`
`   Load Address: 80400000`
`   Entry Point:  806b5a60`
`   Uncompressing Kernel Image ... OK`

`[1778] Starting kernel ...`

`[    0.000000] Malformed early option 'lcdmodels'`
`[    0.000000] Wasting 80800 bytes for tracking 2525 unused pages`
`[    0.000000] Zone PFN ranges:`
`[    0.000000] DMA             0 ->   131072`
`[    0.000000] Normal     131072 ->   131072`
`[    0.000000] HighMem    131072 ->   294912`
`[    0.000000] Movable zone start PFN for each node`
`[    0.000000] early_node_map[3] active PFN ranges`
`[    0.000000] 0               0 ->     3008`
`[    0.000000] 0           22413 ->    28160`
`[    0.000000] 0          281808 ->   294912`
`[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 19555`
`[    0.000000] Kernel command line: root=/dev/mtdblock3 lginit=/dev/mtdblock4 rootfstype=squashfs host=saturn7 noinitrd ramdisk=0 console=ttyS0,115200n8r ip=165.186.175.92:192.168.0.1:192.168.0.10:192.168.0.1:255.255.255.0 appxip_addr=0x6e00000 fontxip_addr=0x0 xipfs=18 lock_time=40000 enable_probe=1 lcdmodels memsize=128 boot1stver=3.00.01 boot2ndver=0.01.16 bt=0 dvr=0 lpj=167424 start_kernel=1778`
`[    0.000000] Primary instruction cache 32kB, VIPT, 4-way, linesize 32 bytes.`
`[    0.000000] Primary data cache 32kB, 4-way, VIPT, cache aliases, linesize 32 bytes`
`[    0.000000] Writing ErrCtl register=0001fce0`
`[    0.000000] Readback ErrCtl register=0001fce0`
`[    0.000000] PID hash table entries: 128 (order: 7, 512 bytes)`
`[    0.000000] CPU freq count = 252000000`
`[    0.000000] CPU frequency 504.00 MHz`
`[    0.000000] Dentry cache hash table entries: 4096 (order: 2, 16384 bytes)`
`[    0.001000] Inode-cache hash table entries: 2048 (order: 1, 8192 bytes)`
`[    0.107000] Memory: 68048k/77336k available (2792k kernel code, 9268k reserved, 2338k data, 116k init, 52416k highmem)`
`[    0.108000] totalram_pages : 17017, num_physpages : 19334`
`[    0.109000] SLUB: Genslabs=6, HWalign=32, Order=0-3, MinObjects=0, CPUs=1, Nodes=1`
`[    0.110000] Calibrating delay loop (skipped)... 334.84 BogoMIPS preset`
`[    0.111000] Mount-cache hash table entries: 512`
`[    0.116000] net_namespace: 192 bytes`
`[    0.117000] NET: Registered protocol family 16`
`[    0.139000] SCSI subsystem initialized`
`[    0.141000] usbcore: registered new interface driver usbfs`
`[    0.143000] usbcore: registered new interface driver hub`
`[    0.144000] usbcore: registered new device driver usb`
`[    0.155000] NET: Registered protocol family 2`
`[    0.170000] IP route cache hash table entries: 1024 (order: 0, 4096 bytes)`
`[    0.178000] TCP established hash table entries: 1024 (order: 1, 8192 bytes)`
`[    0.185000] TCP bind hash table entries: 1024 (order: 0, 4096 bytes)`
`[    0.191000] TCP: Hash tables configured (established 1024 bind 1024)`
`[    0.197000] TCP reno registered`
`[    0.203000] NET: Registered protocol family 1`
`[    0.210000] highmem bounce pool size: 64 pages`
`[    0.215000] squashfs: version 3.4 (2008/08/26) Phillip Lougher`
`[    0.221000] NTFS driver 2.1.29 [Flags: R/O].`
`[    0.226000] JFFS2 version 2.2. (NAND) © 2001-2006 Red Hat, Inc.`
`[    0.232000] msgmni has been set to 30`
`[    0.236000] io scheduler noop registered (default)`
`[    0.242000] Serial: 8250/16550 driver $Revision: 1.90 $ 4 ports, IRQ sharing disabled`
`[    0.254000] serial8250: ttyS0 at I/O 0xbf201300 (irq = 8) is a 16550`
`[    0.271000] loop: module loaded`
`[    0.275000] pegasus: v0.6.14 (2006/09/27), Pegasus/Pegasus II USB Ethernet driver`
`[    0.283000] usbcore: registered new interface driver pegasus`
`[    0.289000] rtl8150: rtl8150 based usb-ethernet driver v0.6.2 (2004/08/27)`
`[    0.296000] usbcore: registered new interface driver rtl8150`
`[    0.302000] usbcore: registered new interface driver asix`
`[    0.308000] Driver 'sd' needs updating - please use bus_type methods`
`[    0.317000] Disable power down for H.264 firmware`
`[    0.322000] NAND device: Manufacturer ID: 0xad, Chip ID: 0xf1 (Hynix NAND 128MiB 3,3V 8-bit)`
`[    0.330000] redirect_size = 400000, redirect_start = 7c00000`
`[    0.337000] Loading nand bad block info(00000000+00020000)...`
`[    0.351000] Mstar nand-flash partition definition`
`[    0.356000] mtd info : # of partition = 25`
`[    0.360000] Creating 25 MTD partitions on "NAND 128MiB 3,3V 8-bit":`
`[    0.366000] 0x00000000-0x00020000 : "bbminfo"`
`[    0.372000] 0x00020000-0x000a0000 : "boot"`
`[    0.379000] 0x000c0000-0x000e0000 : "mtdinfo"`
`[    0.385000] 0x000e0000-0x007e0000 : "rootfs"`
`[    0.392000] 0x007e0000-0x00840000 : "lginit"`
`[    0.398000] 0x00840000-0x008c0000 : "boot"`
`[    0.405000] 0x008c0000-0x008e0000 : "crc32info"`
`[    0.411000] 0x00900000-0x00920000 : "model"`
`[    0.418000] 0x00920000-0x009a0000 : "logo"`
`[    0.424000] 0x07860000-0x07900000 : "cmndata"`
`[    0.431000] 0x07900000-0x07980000 : "nvram"`
`[    0.437000] 0x07980000-0x07a80000 : "user"`
`[    0.444000] 0x009a0000-0x00da0000 : "ezcal"`
`[    0.450000] 0x00da0000-0x016a0000 : "estream"`
`[    0.457000] 0x016a0000-0x01920000 : "opsrclib"`
`[    0.464000] 0x01920000-0x01c40000 : "kernel"`
`[    0.470000] 0x01c40000-0x02640000 : "lgapp"`
`[    0.477000] 0x02640000-0x03840000 : "lgres"`
`[    0.483000] 0x03840000-0x04240000 : "lgfont"`
`[    0.490000] 0x04240000-0x05940000 : "addon"`
`[    0.497000] 0x05940000-0x05c60000 : "kernel"`
`[    0.503000] 0x05c60000-0x06660000 : "lgapp"`
`[    0.510000] 0x06660000-0x07860000 : "lgres"`
`[    0.517000] 0x008e0000-0x00900000 : "cert"`
`[    0.523000] 0x07a80000-0x07b20000 : "authcxt"`
`[    0.530000] mod_nand_init is invoked`
`[    0.534000] GE driver inits`
`[    0.537000] GOP driver inits`
`[    0.539000] REG_MIPS_BASE 0xBF200000`
`[    0.543000] mod_iic_init is invoked`
`[    0.547000]`
`[    0.547000]  Check model option`
`[    0.552000] BOOTSTRAP 2d(4)`
`[    0.555000] Display Type : LCD`
`[    0.558000] NO FRC`
`[    0.560000] Mini LVDS`
`[    0.562000] DDR 256`
`[    0.564000] FHD Panel`
`[    0.567000] GIP Panel`
`[    0.569000] LCD Panel`
`[    0.575000] [SCALER][000157]     _mod_scaler_init`
`[    0.579000] [MADMOD][003318]     _mod_mad_init is invoked`
`[    0.585000] init 160`
`[    0.587000] [HVDMOD][000871]     H264 bit-stream buffer addr 0xc1b00000; size 4194304`
`[    0.595000] CI driver inits`
`[    0.598000] [TTX_DRV][00503]init 170`
`[    0.601000] [VE_DRV][00488]MDrv_VE_Module_Init is invoked`
`[    0.607000] [VE_DRV][00492]call register_chrdev_region`
`[    0.612000] [VE_DRV][00518]Init VE successfully`
`[    0.616000] MDrv_CC_Init`
`[    0.619000] init 172`
`[    0.621000] `<MHal_JPD_Initialize>
`[    0.624000] [DEMOD_DRV][00321]init 245`
`[    0.628000] [MPIF][000126]     MDrv_MPIF_ModuleInit`
`[    0.633000] [BDMA_DRV][00959]init 248`
`[    0.637000] [PROBE] buffer c4cb0000`
`[    0.642000] TCP cubic registered`
`[    0.645000] NET: Registered protocol family 17`
`[    0.650000] ieee80211: 802.11 data/management/control stack, git-1.1.13`
`[    0.656000] ieee80211: Copyright (C) 2004-2005 Intel Corporation <jketreno@linux.intel.com>`
`[    0.666000] Adding user_initcall[0] = 0x8057bd98`
`[    0.671000] Adding user_initcall[1] = 0x8057bda4`
`[    0.676000] Adding user_initcall[2] = 0x8057ecc0`
`[    0.680000] Adding user_initcall[3] = 0x805ae48c`
`[    0.688000] VFS: Mounted root (squashfs filesystem) readonly.`
`[    0.702000] VFS: Mounted lginit (squashfs filesystem) readonly.`
`[    0.709000] Freeing unused kernel memory: 116k freed`
`[    0.854000] cramfs: checking physical address 0x6e00000 for linear cramfs image`
`[    0.861000] cramfs: linear cramfs image appears to be 18236 KB in size`
`Non-LG Driver Mode!`
`MAPS_INFO_T Init Error!`
`glibc_version:2.9.00`
`000001.577631:__main()] >> Entering osadap_init(0,0)`
`000001.582670:__main()] >> Structure size :: mt(36), st(28), qt(80), tt(148)`
`Memory Caller Tracer is off`
`000001.605292:__main()] << Exiting osadap_init()`
`000001.610064:__main()] >> InitPool  ]]]  [0x2b986000-0x2d986000]`
`000001.616403:__main()] SM_MAT_POOL[  8] = 0x2b986000(0x028000)`
`000001.622397:__main()] SM_MAT_POOL[ 16] = 0x2b9ae000(0x0a0000)`
`000001.628362:__main()] SM_MAT_POOL[ 32] = 0x2ba4e000(0x0f0000)`
`000001.634253:__main()] SM_MAT_POOL[ 64] = 0x2bb3e000(0x0a0000)`
`000001.640202:__main()] SM_MAT_POOL[128] = 0x2bbde000(0x640000)`
`000001.646165:__main()] SM_MAT_POOL[256] = 0x2c21e000(0x780000)`
`000001.652110:__main()] >> InitBuddy ]] Addr=0x2c99e000, Size=0xfe8000`
`000001.659949:__main()] >> Total Free Heap Size = 0x1fce000`
`000001.667682:__main()] MODEL NAME : DVB-SATURN`
`000001.676527:__main()] OTA_ID : HE_DTV_GP2M_AAAAABAA[HE_DTV_GP2M_AAAAABAA]`
`000001.691943:RootInit] Start Root... [    1.691]`
`[    1.698000] @@@@@@ u32CpuSpeedMHz= 504 MHz`
`[    1.702000] @@@@@@ u32AdjParam= 21 MHz`
`000001.761295:RootInit] ---------------------------------------`
`000001.768054:RootInit]  Found valid NVM Backup Data at Flash`
`000001.774518:RootInit]  => Use this at Bootup time!`
`000001.780182:RootInit] ---------------------------------------`
`000001.790896:RootInit] NVM] ID set as 0xa0 : PageSize 128`
`000001.798278:RootInit]  [PRJ_NAME:         dvb_saturn7] `<UI_MAIN_PreInitializeCountry:2925>
`000001.807962:RootInit]  [RMM_GROUP_CODE:   0x0004] `<UI_MAIN_PreInitializeCountry:2927>
`000001.817208:RootInit]  [RMM_COUNTRY_CODE: 0x424752: BGR] `<UI_MAIN_PreInitializeCountry:2929>
`000001.830351:RootInit]  HDMI Order[1]= 1`
`000001.835931:RootInit]  HDMI Order[2]= 2`
`000001.841122:RootInit]  HDMI Order[3]= 4`
`000001.846282:RootInit]  HDMI Order[4]= 3`
`000001.851423:RootInit]  HDMI1 AB port (0x1243 case)`
`000001.859490:tFEInit ]`
`000001.862035:tFEInit ] [F_  ___] FE_InitializeModule(Bulgaria) START`
`000001.869605:tFEInit ] [F_  ___] DDI_TU_Probe()`
`000001.875516:RootInit] API_DDM_INIT_HDMISW Done!`
`000001.881032:RootInit] [HW port] LCD models---`
`000001.887070:RootInit] [HW port] FRC NONE`
`000001.891872:RootInit] [HW port] MiniLVDS`
`000001.896728:RootInit] [HW port] DDR 256MB`
`000001.901623:RootInit] [HW port] FHD panel`
`000001.906596:RootInit] [HW port] GIP panel`
`000001.911491:RootInit] [HW port] Non-OLED`
`[    1.926000] [MADMOD][002567]     _mod_mad_open is invoked`
`[    1.933000] [MADMOD][002672]     ioctl: receive MDrv_MAD_INITIALIZE_MODULE ....`
`[    1.951000] TSP Init : TSP Sw Reset`
`[    1.956000] TSP FW Addr=0xbc0000`
`[    1.959000] TSP FW DMA enable=1`
`[    1.962000] WB status : WB Reset = 0, 0, New WARB = 0, ECO = 8192`
`[    1.980000] TSP FW Addr=0xbc0000`
`[    1.983000] TSP FW DMA enable=1`
`[    1.986000] WB status : WB Reset = 0, 0, New WARB = 0, ECO = 8192`
`[    2.002000] [SCALER][000205]     _mod_scaler_open`
`[    2.009000]     ====== MDrv_MAD_DspLoadCode: 0x30 ======`
`[    2.015000]     PM addr: 0x161F`
`[    2.018000]     PM buf addr: 0x80853bd6`
`[    2.022000]     PM size: 0x21`
`[    2.025000]   Dsp code verify ok!!`
`[    2.029000]     CM addr: 0x780`
`[    2.032000]     CM buf addr: 0x80853bb2`
`[    2.036000]     CM size: 0x1B`
`[    2.039000]   Dsp code verify ok!!`
`[    2.042000]     PreFetch PM addr: 0x11000`
`[    2.047000]     PreFetch PM buf addr: 0x80853c0a`
`[    2.051000]     PreFetch PM size: 0x12`
`[    2.055000]     MIU of PreFetch: 0xA0C33000`
`[    2.059000]     Cache PM addr: 0xA000`
`[    2.063000]     Cache PM buf addr: 0x80853bfe`
`[    2.068000]     Cache PM size: 0x3`
`[    2.071000]     MIU of Cache: 0xA0C1E000`
`[    2.075000] MDrv_AUDSP_DspLoadCode finished(type=SE dec_none(0x30))`
`[    2.082000]     ====== MDrv_MAD_DspLoadCode: 0xa0 ======`
`[    2.087000]     PM addr: 0x3CAD`
`[    2.090000]     PM buf addr: 0x80853b82`
`[    2.094000]     PM size: 0x1E`
`[    2.097000]   Dsp code verify ok!!`
`[    2.101000]     CM addr: 0xC00`
`[    2.104000]     CM buf addr: 0x80853b52`
`[    2.108000]     CM size: 0x2A`
`[    2.111000]   Dsp code verify ok!!`
`[    2.115000]     Cache PM addr: 0xE000`
`[    2.119000]     Cache PM buf addr: 0x80853ba6`
`[    2.123000]     Cache PM size: 0x3`
`[    2.127000]     MIU of Cache: 0xA0C2A000`
`[    2.131000] MDrv_AUDSP_DspLoadCode finished(type=SE adv_none(0xa0))`
`[    2.137000]     ====== MDrv_MAD_DspLoadCode: 0x60 ======`
`[    2.142000]     PM addr: 0xFFF`
`[    2.146000]     PM buf addr: 0x808511ea`
`[    2.150000]     PM size: 0xCBA`
`[    2.155000]   Dsp code verify ok!!`
`[    2.159000]     CM addr: 0x8`
`[    2.162000]     CM buf addr: 0x8084fbe2`
`[    2.166000]     CM size: 0x1602`
`[    2.173000]   Dsp code verify ok!!`
`[    2.177000]     PreFetch PM addr: 0x10000`
`[    2.181000]     PreFetch PM buf addr: 0x8085384a`
`[    2.186000]     PreFetch PM size: 0x300`
`[    2.190000]     MIU of PreFetch: 0xA0C30000`
`[    2.194000]     Cache PM addr: 0x8000`
`[    2.198000]     Cache PM buf addr: 0x80851eaa`
`[    2.202000]     Cache PM size: 0x1998`
`[    2.206000]     MIU of Cache: 0xA0C18000`
`[    2.210000]   Dsp code verify ok!!`
`[    2.214000]   Dsp code verify ok!!`
`[    2.217000] MDrv_AUDSP_DspLoadCode finished(type=T3 SE system(0x60))`
`[    2.224000] audio DSP_SE LoadCode success..`
`[    2.228000]     ====== MDrv_MAD_DspLoadCode: 0x4b ======`
`[    2.228000]     PM addr: 0x3CAD`
`[    2.228000]     PM buf addr: 0x808a52f2`
`[    2.228000]     PM size: 0x618`
`[    2.228000]   Dsp code verify ok!!`
`[    2.228000]     CM addr: 0xC00`
`[    2.228000]     CM buf addr: 0x808a479a`
`[    2.228000]     CM size: 0xB4F`
`[    2.228000]   Dsp code verify ok!!`
`[    2.228000]     PreFetch PM addr: 0x15800`
`[    2.228000]     PreFetch PM buf addr: 0x808ab23a`
`[    2.228000]     PreFetch PM size: 0x3ddd`
`[    2.228000]     MIU of PreFetch: 0xA0C40800`
`[    2.228000]     Cache PM addr: 0xE000`
`[    2.228000]     Cache PM buf addr: 0x808a5912`
`[    2.228000]     Cache PM size: 0x5922`
`[    2.228000]     MIU of Cache: 0xA0C2A000`
`[    2.228000] MDrv_AUDSP_DspLoadCode finished(type=cv3(0x4b))`
`[    2.307000]     ====== MDrv_MAD_DspLoadCode: 0x3 ======`
`[    2.312000]     PM addr: 0xFFF`
`[    2.315000]     PM buf addr: 0x80794d9a`
`[    2.319000]     PM size: 0x1FE3`
`[    2.329000]   Dsp code verify ok!!`
`[    2.332000]     CM addr: 0x200`
`[    2.335000]     CM buf addr: 0x80793372`
`[    2.339000]     CM size: 0x1A1F`
`[    2.348000]   Dsp code verify ok!!`
`[    2.351000]     PreFetch PM addr: 0x12600`
`[    2.355000]     PreFetch PM buf addr: 0x80798826`
`[    2.360000]     PreFetch PM size: 0x1710`
`[    2.364000]     MIU of PreFetch: 0xA0D37200`
`[    2.368000]     Cache PM addr: 0x8600`
`[    2.372000]     Cache PM buf addr: 0x80796d86`
`[    2.377000]     Cache PM size: 0x1A9A`
`[    2.381000]     MIU of Cache: 0xA0D19200`
`[    2.385000] MDrv_AUDSP_DspLoadCode finished(type=mpeg(0x3))`
`[    2.390000]     ====== MDrv_MAD_DspLoadCode: 0x20 ======`
`[    2.396000]     PM addr: 0x37FF`
`[    2.399000]     PM buf addr: 0x807d7ade`
`[    2.403000]     PM size: 0xE3D`
`[    2.409000]   Dsp code verify ok!!`
`[    2.413000]     CM addr: 0xE00`
`[    2.416000]     CM buf addr: 0x807d771e`
`[    2.420000]     CM size: 0x3B7`
`[    2.424000]   Dsp code verify ok!!`
`[    2.427000]     Cache PM addr: 0x11600`
`[    2.431000]     Cache PM buf addr: 0x807d8922`
`[    2.435000]     Cache PM size: 0x1023`
`[    2.439000]     MIU of Cache: 0xA0D34200`
`[    2.443000] MDrv_AUDSP_DspLoadCode finished(type=MPEG encoder(0x20))`
`[    2.450000]     ====== MDrv_MAD_DspLoadCode: 0x50 ======`
`[    2.455000]     PM addr: 0xFF0`
`[    2.458000]     PM buf addr: 0x80792eb2`
`[    2.462000]     PM size: 0x18`
`[    2.465000]   Dsp code verify ok!!`
`[    2.469000]     CM addr: 0x8`
`[    2.472000]     CM buf addr: 0x80792b8e`
`[    2.476000]     CM size: 0x31B`
`[    2.480000]   Dsp code verify ok!!`
`[    2.483000]     Cache PM addr: 0x8000`
`[    2.487000]     Cache PM buf addr: 0x80792ed2`
`[    2.491000]     Cache PM size: 0x450`
`[    2.495000]     MIU of Cache: 0xA0D18000`
`[    2.499000]   Dsp code verify ok!!`
`[    2.503000]   Dsp code verify ok!!`
`[    2.506000] MDrv_AUDSP_DspLoadCode finished(type=T3 DEC system(0x50))`
`[    2.516000] ##########MDrv_SC_SetPanelTiming( 2 )`
`[    2.516000] 000002.536735:Keyboard] Enter Product mode if you want exit form Product, input "debug"`
`000002.547473:tFEInit ] [T0  DDI] Probe PLL : TUNER_Z_TDTJ_S0(TUNER_LGT10)`
`<4>[VE_DRV][00327]MDrv_VE_Open is invoked`
`[    2.579000] [TTX_DRV][00164]`
`[    2.582000] [TTX_DRV][00165]open 170`
`[    2.586000] [TTX_DRV][00299]VBI buffer addr 0x82bbf000`
`[    2.591000] [TTX_DRV][00300]VBI buffer parameters addr 0xa2bfef30`
`[    2.597000] [TTX_HAL][00184]Slicer buf addr:0x577e00`
`[    2.602000] [TTX_HAL][00185]Slicer buf size: 0x3ff00`
`[    2.607000] [TTX_HAL][00191]Slicer entry: 0x1550`
`[    2.612000] [TTX_HAL][00194]Slicer buf addr: 0x82bbf000`
`[    2.617000] [TTX_HAL][00195]Slicer buf size: 0x3ff00`
`[    2.622000] [TTX_HAL][00196]Slicer entry: 0x1550`
`000002.629080:tAUDInit] AUDIO PreinitTask Done!`
`Now task is exiting(945114)`
`OSA_DeleteTask(taskId = 45) called, tId = 45`
`_OSA_cleanup_handle. clean thread (45:tAUDInit)`
`[    2.664000] [SYS][000149]     MDrv_SYS_SetPanelInfo`
`000002.669201:RootInit]  DDI_VIDEO_SetDisplayFormat`
`[    2.676000] ##########MDrv_SC_SetPanelTiming( 1 )`
`[    2.676000] ####### inputsrc en=1, in vfreq=0, out vfreq=600`
`[    2.683000] ####### u16HTotal =2199, u16VTotal=1134`
`[    2.690000] <2>BUG at /home/work/dy.jin/gp2/tags/v3.03.00_r42955_ziggo/os/saturn7_linux/kernel/linux-2.6.26-saturn7/drivers/mstar/scaler/mdrv_scaler.c:5992 assert(0)`
`000002.716210:RootInit]`
`000002.719109:RootInit] ================================================`
`000002.725891:RootInit]         Power On Mode   :     REMOTE KEY(0x20)`
`000002.731669:RootInit] ================================================`
`000002.739598:RootInit] ==============================================================`
`000002.747542:RootInit]         System activated by POWER_ON_BY_REMOTE_KEY[20]`
`000002.754140:RootInit] ==============================================================`
`000002.772927:tGFXInit]  /usr/local/etc/directfbrc was created`

`000002.779982:tGFXInit] virtualStartAddr = 0x2eb6c000, physicalStartAddr = 0x00000000 in GPU_GetMemInfo()`

`[    2.790000] GE opens successfully`
`[    2.794000] GOP opens successfully`
`[    2.809000]`
`[    2.809000] [CLK_Enable]: GOP1G: 0x100`
`000002.821307:RootInit]  ++++++++++++ Enter CM_ReadMap 3PON ++++++++++++`
`[    2.869000]`
`[    2.869000] [CLK_Enable]: GOP4G: 0x0`
`[    2.886000]`
`[    2.886000] [CLK_Enable]: GOP2G: 0x0`
`[    2.891000]`
`[    2.891000]  Set GOP 2G to SC.`
`Now task is exiting(973928)`
`OSA_DeleteTask(taskId = 51) called, tId = 51`
`000003.033932:tFEInit ] [T0  DDI] >>> PROBE OK : PLL <<<`
`000003.040543:tFEInit ] [T0  DDI] Probe DTV (DEMOD_S7_DVB)`
`000003.046709:tGFXInit] `<GFXOSD>` DDI_GFXOSD_EnableVirtualOSD(0)`

`000003.079409:tFEInit ] [T0  DDI] >>> PROBE OK : DTV <<<`
`000003.085658:tFEInit ] [T0  DDI] Probe ATV : TUNER_Z_TDTJ_S0(TUNER_LGT10)`
`000003.100567:tFEInit ] [T0  DDI] >>> PROBE OK : ATV <<<`
`000003.107155:tFEInit ] [F_  ___] FE_ATV_Initialize()`
`000003.113459:tFEInit ] [T_ LGT10] SmartTuneTable Default !!!`
`000003.120043:tFEInit ] [T_ LGT10] SmartTuneTable Default !!!`
`000003.175676:tGFXInit] GFXOSD Task done!`
`Now task is exiting(9453f0)`
`OSA_DeleteTask(taskId = 48) called, tId = 48`
`_OSA_cleanup_handle. clean thread (48:tGFXInit)`
`000003.195229:tFEInit ] [F_  ___] FE_DTV_Initialize()`
`000003.201165:tFEInit ] [F_  ___] FE_InitializeModule() END`
`000003.208051:tFEInit ]`
`000003.215254:tFEInit ] FE PreinitTask Done!`
`Now task is exiting(945094)`
`OSA_DeleteTask(taskId = 43) called, tId = 43`
`_OSA_cleanup_handle. clean thread (43:tFEInit )`
`_OSA_cleanup_handle. clean thread (51:OSDUT   )`
`000003.331373:RootInit] Font(/mnt/lg/res/lgfont/tt7268m_804.ttf) has opened`
`000003.387664:tCMNvmRd] ==>> _gCNVM_Header.numOfVCHs: 59  `

`Now task is exiting(51c97c)`
`OSA_DeleteTask(taskId = 4a) called, tId = 4a`
`_OSA_cleanup_handle. clean thread (4a:tCMNvmRd)`
`000003.514709:tUiPInit] ##########_MAIN_PreInitialize :: AUTO NUMBER[ 1 ]##############`
`000003.523408:tUiPInit] cableMode: 0`
`000003.529257:tUiPInit] DDI_AUDIO_SetUserAnalogMode :: gAudDrvCommon.audIsPreSourceAutoAV = 0, eMode = 0`
`[SIGCHLD]pid(236) is killed`
`Now task is exiting(897714)`
`000003.587503:RootInit]  country code: [0x424752]`
`OSA_DeleteTask(taskId = 49) called, tId = 49`
`_OSA_cleanup_handle. clean thread (49:tUiPInit)`
`000003.613146:RootInit] ************************************************`
`000003.620777:RootInit]  _MAIN_InitCountry [country:0x424752][RMM_COUNTRY_CODE:0x424752:BGR]`
`000003.630568:RootInit] ************************************************`
`000003.643593:RootInit] Set Video Block --> ON`
`000003.659197:RootInit] API_AUDIO_SetBTConnetcion():: Sleep 10 ms`
`[    3.704000] ><><><><><><><><><><HAL_AVD_VDMCU_SoftStop`
`[    3.709000] Load DVB`
`[    3.714000]`
`[    3.714000] ^@^ DSP code loaded successfully`
`[    3.719000] Load DSP code ok`
`[    3.722000] MHal_VD_McuReset()`
`[    3.767000] MHal_VD_McuReset() END`
`[    3.770000] MHal_VD_SetHsyncWidthDetection[D9][0]=0`
`[    3.829000] [TTX_DRV][00442]VMSIZE = 0x40000`
`[    3.833000] [TTX_DRV][00443]VBI BUF SIZE = 0x3ff00`
`[    3.838000] [TTX_DRV][00450]Initial ...`
`[    3.842000] [TTX_DRV][00472]VMSTART = 0x52a4e000, VMEND = 0x52a8e000, PFN = 0x2bbf`
`[    3.850000] [TTX_DRV][00476]Done.`
`000003.853855:RootInit]  u8TrackingSpeed range=0!`
`[    3.880000]`
`[    3.880000]  etPreStandard=7 etDetectedStandard=0`
`[    4.010000] 3D SPEED UP OPEN`
`[    4.013000]`
`[    4.013000]  etPreStandard=0 etDetectedStandard=7`
`[    4.022000]     ====== MDrv_MAD_DspLoadCode: 0xb3 ======`
`[    4.022000]     PM addr: 0x161F`
`[    4.022000]     PM buf addr: 0x8089b9e6`
`[    4.022000]     PM size: 0x31CE`
`[    4.022000]   Dsp code verify ok!!`
`[    4.022000]     CM addr: 0x780`
`[    4.022000]     CM buf addr: 0x8089ac8a`
`[    4.022000]     CM size: 0xD56`
`[    4.022000]   Dsp code verify ok!!`
`[    4.022000]     Cache PM addr: 0xA000`
`[    4.022000]     Cache PM buf addr: 0x8089ebba`
`[    4.022000]     Cache PM size: 0xE4F`
`[    4.022000]     MIU of Cache: 0xA0C1E000`
`[    4.022000] MDrv_AUDSP_DspLoadCode finished(type=PAL-SUM(0xb3))`
`[    4.089000]`
`[    4.089000]  etPreStandard=7 etDetectedStandard=0`
`000004.239380:RootInit] ----- path control ----`

`000004.268665:RootInit] Font(/mnt/lg/res/lgfont/lg_display_eu_newdingbet.ttf) has opened`
`000004.338520:tFRCInit] No FRC chip`
`000004.342901:tFRCInit] manualMode = 0`
`000004.347512:tFRCInit] =====================37inch VcomPGamma value ======================`

`000004.356447:tFRCInit] MAX9668 test read reg addr=0x2, val=0x35e`

`000004.363076:tFRCInit] MAX9668 test read reg addr=0x3, val=0x335`

`000004.369736:tFRCInit] MAX9668 test read reg addr=0x4, val=0x2f2`

`000004.376410:tFRCInit] MAX9668 test read reg addr=0x5, val=0x27e`

`000004.383140:tFRCInit] MAX9668 test read reg addr=0x6, val=0x186`

`000004.389691:tFRCInit] MAX9668 test read reg addr=0x7, val=0x10e`

`000004.396371:tFRCInit] MAX9668 test read reg addr=0xb, val=0xcd`

`000004.402901:tFRCInit] MAX9668 test read reg addr=0xc, val=0xa2`

`000004.409224:tFRCInit] Pgamma Data is same....`

`000004.414049:tFRCInit] =====================VcomPGamma aleady updated======================`

`000004.422725:tFRCInit] Tcon init..............`

`000004.427511:tFRCInit] 60Hz aTest11ODtbl OD table loading....`

`000004.434919:tFRCInit] ODC table upload.....`

`000004.442675:tFRCInit] FRC Initialize Task Done!`
`Now task is exiting(945178)`
`OSA_DeleteTask(taskId = 49) called, tId = 49`
`_OSA_cleanup_handle. clean thread (49:tFRCInit)`
`[    4.463000]`
`[    4.463000]  isr_inputCnt reset for SC_ACTIVE_FLG_FMT_CHG`
`[    4.463000] <4>[TTX_HAL][00099]PAL`
`[    4.476000] ####### inputsrc en=1, in vfreq=500, out vfreq=500`
`[    4.476000] ####### u16HTotal =2199, u16VTotal=1361`
`[    4.485000]`
`[    4.505000]  +++++++++++++MDrv_SC_SetFreerun Disabled+++++++++++++`
`[    4.505000] 000004.515215:tVIDEO  ]  S Transition(TOGGLE) !`
`000004.534839:tVIDEO  ]  E Transition(TOGGLE) !`
`000004.580357:tVIDEO  ]  S Format is Vaild(GOOD) !`

`[    4.589000]  isr_inputCnt reset for SC_ACTIVE_FLG_FMT_CHG`
`[    4.589000] 000004.598259:tVIDEO  ]  E Format is Vaild(GOOD) !`
`<4>==>start  _bCheckSwingThreshold=0`
`[    4.694000] 3D SPEED UP OPEN`
`000004.760229:tUiMain ] Model Name = 32LD465-ZA`

## debug

Press F10 and you get a command prompt: "1:debugMain $"

### debug - "help"

`1:debugMain $ help`
`    help,?   Print this help message`
`    ============================================================`
`  * show     Show Various status`
`    ver      Show VERsion data`
`    md       Memory dump`
`    mm       Modify memory`
`    mf       Memory fill`
`    mmap     Map kernel physical memory to user vitrual memory`
`    dsm      Disassemble memory`
`    regs     Dump current exception registers`
`    i2cd     Dump I2C Device`
`    i2cm     Modify I2C Device`
`    nvmd     Dump NVRAM Device`
`    nvmm     Modify NVRAM Device`
`    nvmclr   Clear(Reset) NVRAM`
`    num      Print number in hex/dec/bin`
`    uptime   Print system up time`
`    pdm      XX_PRINTF() off/on control`
`    call     Call a function`
`    reset    Reset system`
`    mtd      Show current MTD. map info.`
`    cfg      Show current CFG. set value`
`  * orgm     Enter Org style debug menu`
`    chkesc   Toggle check ESC on/off`
`    ------ debugMain    ----------------------------------------`
`  * sys      System debug`
`  * test     Test basic functions`
`  * info     Sample hard link menu`
`  > mprof    Set Msg Profile(per MQ)  ---> mprof@debugSystem`
`  > gcmt     Set memory check threshold ---> gcmt@debugSystem`
`  > gcmo     Set memory check option  ---> gcmo@debugSystem`
`  > tcmo     Set memory check option(per task) ---> tcmo@debugSystem`
`  * soc      SOC Menu`
`  * eme      EME debug`
`  * emp      EMP debug`
`  * mlm      MLM debug`
`    ============================================================`
`    exit     Exit from debugMain menu`

`1:debugMain $ show`

`2:systemInfo $ help`
`   help,?   Print this help message`
`   ============================================================`
` * show     Show Various status`
`   ver      Show VERsion data`
`   md       Memory dump`
`   mm       Modify memory`
`   mf       Memory fill`
`   mmap     Map kernel physical memory to user vitrual memory`
`   dsm      Disassemble memory`
`   regs     Dump current exception registers`
`   i2cd     Dump I2C Device`
`   i2cm     Modify I2C Device`
`   nvmd     Dump NVRAM Device`
`   nvmm     Modify NVRAM Device`
`   nvmclr   Clear(Reset) NVRAM`
`   num      Print number in hex/dec/bin`
`   uptime   Print system up time`
`   pdm      XX_PRINTF() off/on control`
`   call     Call a function`
`   reset    Reset system`
`   mtd      Show current MTD. map info.`
`   cfg      Show current CFG. set value`
` * orgm     Enter Org style debug menu`
`   chkesc   Toggle check ESC on/off`
`   ------ systemInfo   ----------------------------------------`
`   task     Show OSA Task status`
`   sema     Show OSA Sema4 status`
`   msg      Show OSA MsgQ status`
`   rcode    Show current region code`
`   ============================================================`
`   exit     Exit from systemInfo menu`

### debug - "info" commands

`2:systemInfo $ ver`
`  --------------------------------------------------------------------------------------------`
`  Package  Version     DateOfCompilation     builder@computer:/directory`
`  UserApp  V42955      Sep 29 2010, 12:37:37 dy.jin@swfarm-l12:/home/work/dy.jin/gp2/tags/v3.03.00_r42955_ziggo/src/apps/prj/dvb_saturn7`
`  -------  SVN r42955`
`  --------------------------------------------------------------------------------------------`

`2:systemInfo $ task`
`    Show OSA Task status`
`    Usage: task taskId|taskName|-1`
`         : Use -1 to display all task information`

`2:systemInfo $ sema`
`    Show OSA Sema4 status`
`    Usage: sema semaId|semaName|-1`
`         : Use -1 to display all sema4 information`

`2:systemInfo $ mtd`
`mtd00: 2af73578-2aadf010 ▒S▒*▒|▒*ؚ▒*`
`mtd00: 00020000-00020000 bbminfo`
`mtd01: 00080000-00020000 boot`
`mtd02: 00020000-00020000 mtdinfo`
`mtd03: 00700000-00020000 rootfs`
`mtd04: 00060000-00020000 lginit`
`mtd05: 00080000-00020000 boot`
`mtd06: 00020000-00020000 crc32info`
`mtd07: 00020000-00020000 model`
`mtd08: 00080000-00020000 logo`
`mtd09: 000a0000-00020000 cmndata`
`mtd10: 00080000-00020000 nvram`
`mtd11: 00100000-00020000 user`
`mtd12: 00400000-00020000 ezcal`
`mtd13: 00900000-00020000 estream`
`mtd14: 00280000-00020000 opsrclib`
`mtd15: 00320000-00020000 kernel`
`mtd16: 00a00000-00020000 lgapp`
`mtd17: 01200000-00020000 lgres`
`mtd18: 00a00000-00020000 lgfont`
`mtd19: 01700000-00020000 addon`
`mtd20: 00320000-00020000 kernel`
`mtd21: 00a00000-00020000 lgapp`
`mtd22: 01200000-00020000 lgres`
`mtd23: 00020000-00020000 cert`
`mtd24: 000a0000-00020000 authcxt`

`2:systemInfo $ cfg`
`001031.654266:Keyboard] eDebugMode                    :            0000001(0x00000001)`
`001031.663617:Keyboard] eDispType                     :            0000001(0x00000001)`
`001031.672852:Keyboard] eToolType                     :            0000001(0x00000001)`
`001031.682118:Keyboard] eModuleInchType               :            0000004(0x00000004)`
`001031.691354:Keyboard] eModuleMakerType              :            0000000(0x00000000)`
`001031.700609:Keyboard] eModuleVersionType            :            0000001(0x00000001)`
`001031.709813:Keyboard] eBackLightType                :            0000000(0x00000000)`
`001031.719061:Keyboard] eDispResolution               :            7865400(0x00780438)`
`001031.728286:Keyboard] eDispLvdsType                 :            0000000(0x00000000)`
`001031.737414:Keyboard] eAMPType                      :            0000052(0x00000034)`
`001031.746841:Keyboard] eAMPChipType                  :            0000000(0x00000000)`
`001031.755973:Keyboard] eAnalogDemodType              :            0000001(0x00000001)`
`001031.765347:Keyboard] eOSDResolution                :            5595904(0x00556300)`
`001031.774479:Keyboard] eFrcChipType                  :            0000002(0x00000002)`
`001031.783787:Keyboard] eHDMISwitchType               :            0000000(0x00000000)`
`001031.792943:Keyboard] eMainBoardType                :            0000000(0x00000000)`
`001031.802303:Keyboard] eEventBoardType               :            0000003(0x00000003)`
`001031.811467:Keyboard] eJackBoardType                :            0000000(0x00000000)`
`001031.820726:Keyboard] eMICOMType                    :            0000002(0x00000002)`
`001031.829897:Keyboard] eFrontDispType                :            0000000(0x00000000)`
`001031.839258:Keyboard] ePIPType                      :            0000000(0x00000000)`
`001031.848426:Keyboard] eBoardVer                     :            0000000(0x00000000)`
`001031.857758:Keyboard] nMaxNumOfMediaPath            :            0000001(0x00000001)`
`001031.866917:Keyboard] nMaxNumOfTvPath               :            0000001(0x00000001)`
`001031.876132:Keyboard] nMaxNumOfTVInput              :            0000004(0x00000004)`
`001031.885377:Keyboard] nMaxNumOfSCARTInput           :            0000001(0x00000001)`
`001031.894543:Keyboard] nNumOfUSBInput                :            0000001(0x00000001)`
`001031.903830:Keyboard] nMaxNumOfAVInput              :            0000001(0x00000001)`
`001031.913067:Keyboard] nMaxNumOfAUTOAVInput          :            0000001(0x00000001)`
`001031.922339:Keyboard] nMaxNumOfCOMPInput            :            0000001(0x00000001)`
`001031.931535:Keyboard] nMaxNumOfRGBInput             :            0000001(0x00000001)`
`001031.940791:Keyboard] nMaxNumOfHDMIInput            :            0000002(0x00000002)`
`001031.950056:Keyboard] nMaxNumOfTVTuner              :            0000001(0x00000001)`
`001031.959313:Keyboard] bSupportSideSVHS              :            0000000(0x00000000)`
`001031.968528:Keyboard] nHDMIPortSwapOrder            :            0000000(0x00000000)`
`001031.977748:Keyboard] bSupportEMF                   :            0000001(0x00000001)`
`001031.986934:Keyboard] bSupportDIVX                  :            0000001(0x00000001)`
`001031.996113:Keyboard] bSupportBT                    :            0000000(0x00000000)`
`001032.005436:Keyboard] bSupportDigitalEye            :            0000000(0x00000000)`
`001032.014574:Keyboard] bSupportHeadPhone             :            0000001(0x00000001)`
`001032.023868:Keyboard] bSupportEPA                   :            0000000(0x00000000)`
`001032.033095:Keyboard] bSupportEManual               :            0000001(0x00000001)`
`001032.042391:Keyboard] bSupportBlueback              :            0000001(0x00000001)`
`001032.051548:Keyboard] bSupportInternalADC           :            0000001(0x00000001)`
`001032.060827:Keyboard] bSupportSpreadSpectrumSpanContol:            0000001(0x00000001)`
`001032.070159:Keyboard] bSupportSPIBoot               :            0000001(0x00000001)`
`001032.079446:Keyboard] bSupportGpioI2C               :            0000000(0x00000000)`
`001032.088609:Keyboard] bSupportLEDVersion            :            0000001(0x00000001)`
`001032.098042:Keyboard] bSupportInternalMicomIrLock   :            0000000(0x00000000)`
`001032.107201:Keyboard] bSupportWarmStandby           :            0000001(0x00000001)`
`001032.116357:Keyboard] eDigitalDemodType             :            0000013(0x0000000d)`
`001032.125643:Keyboard] eLangGroupType                :            0000000(0x00000000)`
`001032.134820:Keyboard] bSupportLangGroup             :            0000000(0x00000000)`
`001032.144085:Keyboard] bSupportAnaBooster            :            0000000(0x00000000)`
`001032.153291:Keyboard] bSupportGameMode              :            0000001(0x00000001)`
`001032.162513:Keyboard] bUSBPowerOn                   :            0000000(0x00000000)`
`001032.171711:Keyboard] ePDPModuleID                  :            0000000(0x00000000)`
`001032.180936:Keyboard] sTempThreshold.DnLow          :            0000023(0x00000017)`
`001032.190191:Keyboard] sTempThreshold.DnHigh         :            0000065(0x00000041)`
`001032.199468:Keyboard] sTempThreshold.UpLow          :            0000020(0x00000014)`
`001032.208669:Keyboard] sTempThreshold.UpHigh         :            0000070(0x00000046)`
`001032.217950:Keyboard] bSupportNewPowerSave          :            0000000(0x00000000)`
`001032.227185:Keyboard] bSupportAutoStoreMode         :            0000000(0x00000000)`
`001032.236310:Keyboard] bSupportTHX                   :            0000000(0x00000000)`
`001032.245605:Keyboard] bSupportPictureWizard         :            0000001(0x00000001)`
`001032.254740:Keyboard] bSupportISF                   :            0000001(0x00000001)`
`001032.264073:Keyboard] bSupportChBrowser             :            0000000(0x00000000)`
`001032.273235:Keyboard] bSupportMouseRC               :            0000000(0x00000000)`
`001032.282556:Keyboard] bSupportDimmingCtrl           :            0000001(0x00000001)`
`001032.291718:Keyboard] bSupportLocalDimming          :            0000000(0x00000000)`
`001032.301043:Keyboard] eBreathingLEDType             :            0000001(0x00000001)`
`001032.310191:Keyboard] sPqlConfig.eDisplayModule     :                             -1`
`001032.319515:Keyboard] sPqlConfig.ePipType           :            0000000(0x00000000)`
`001032.328665:Keyboard] bSupport2Hd                   :            0000000(0x00000000)`
`001032.338050:Keyboard] bSupportSubWoofer             :            0000000(0x00000000)`
`001032.347208:Keyboard] eFanType                      :            0000000(0x00000000)`
`001032.356370:Keyboard] sSpreadSpecturm.bSSEnable     :            0000000(0x00000000)`
`001032.365639:Keyboard] sSpreadSpecturm.nSSPercent    :            0000001(0x00000001)`
`001032.374809:Keyboard] sSpreadSpecturm.nSSPeriod     :            0000020(0x00000014)`
`001032.384083:Keyboard] bSupportTruM                  :            0000000(0x00000000)`
`001032.393289:Keyboard] bSupportVcomPgamma            :            0000001(0x00000001)`
`001032.402496:Keyboard] bSupportStartupSound          :            0000001(0x00000001)`
`001032.411710:Keyboard] bSupportCIFS                  :            0000000(0x00000000)`
`001032.420926:Keyboard] bSupportDLNA                  :            0000000(0x00000000)`
`001032.430177:Keyboard] nWhiteBalanceNpoint           :            0000010(0x0000000a)`
`001032.439472:Keyboard] bSupportLVDSSwap              :            0000000(0x00000000)`
`001032.448680:Keyboard] bSupportMediaDirector         :            0000000(0x00000000)`
`001032.457950:Keyboard] bSupportDVR_Ready             :            0000000(0x00000000)`
`001032.467204:Keyboard] bSupportBootLog               :            0000001(0x00000001)`
`001032.476326:Keyboard] bSupportWirelessReady         :            0000000(0x00000000)`
`001032.485592:Keyboard] bSupportEDBMS                 :            0000000(0x00000000)`
`001032.494723:Keyboard] bSupportMiniLVDS              :            0000000(0x00000000)`
`001032.504065:Keyboard] bSupportHighDDRSize           :            0000000(0x00000000)`
`001032.513232:Keyboard] eComponentPosition            :            0000000(0x00000000)`
`001032.522559:Keyboard] eAVLinkPosition               :            0000001(0x00000001)`
`001032.531722:Keyboard] eHDMILinkPosition             :            0000001(0x00000001)`
`001032.540996:Keyboard] eHardwareVersion              :            0000001(0x00000001)`
`001032.550205:Keyboard] nLevelOfUSBHub                :            0000000(0x00000000)`
`001032.559524:Keyboard] bSupportChBrowser             :            0000000(0x00000000)`
`001032.568681:Keyboard] bSupportMouseRC               :            0000000(0x00000000)`
`001032.578067:Keyboard] bSupportTVLink                :            0000001(0x00000001)`
`001032.587231:Keyboard] bSupportMirrorMode            :            0000000(0x00000000)`
`001032.596384:Keyboard] bSupportCompRCACommon         :            0000000(0x00000000)`
`001032.605636:Keyboard] bSupportNetflix               :            0000000(0x00000000)`
`001032.614809:Keyboard] bSupportGIPPanel              :            0000000(0x00000000)`
`001032.624094:Keyboard] bSupportFHDModule             :            0000000(0x00000000)`
`001032.633322:Keyboard] bSupportPSUPowerBD            :            0000000(0x00000000)`
`001032.642595:Keyboard] bSupportOrange                :            0000000(0x00000000)`
`001032.651797:Keyboard] bSupportNetCast               :            0000000(0x00000000)`
`001032.661048:Keyboard] eRemoconType                  :            0000000(0x00000000)`
`001032.670261:Keyboard] bSupportInstantBoot           :            0000000(0x00000000)`
`001032.679545:Keyboard] bSupportComponentSwap         :            0000000(0x00000000)`
`001032.688756:Keyboard] bSupportWiFi                  :            0000000(0x00000000)`
`001032.697946:Keyboard] bSupportSkype                 :            0000000(0x00000000)`

`2:systemInfo $ 001032.709440:TIMER_E ] Firing EV Timer 81921, Exp= 32.154, Real= 32.709, Jit=555`
`001032.786362:TIMER_E ] Firing CB Timer(PQ_CheckDimmingPeriodic             ) 65, Exp= 31.672, Real= 32.709, Jit=1037`

`2:systemInfo $ msg`
` MI[UiMsgQ  ] id=50,user= 6e,max= 128,len= 20,nQ=   0, [tUiTimer,89]snd=  2344, [tUiMain ,75]rcv=  2344, err=0`
` MI[ssuMainQ] id=51,user= 72,max= 100,len= 16,nQ=   0, [tUiMain ,75]snd=     1, [SSU_Main,90]rcv=     1, err=0`
` MI[qCMMain ] id=52,user= 4b,max= 100,len= 16,nQ=   0, [tVIDEO  ,90]snd=     4, [tCMMain ,70]rcv=     4, err=0`
` MI[qCMStatu] id=53,user=  0,max= 100,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[MfsMainQ] id=54,user=  0,max= 100,len= 28,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[MfsSched] id=55,user=  0,max= 100,len= 28,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[EMEMSG  ] id=56,user=  0,max= 100,len= 48,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[TXTQD   ] id=57,user=  0,max= 256,len= 32,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[TXTQVT  ] id=58,user=  0,max= 256,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[TXTQVV  ] id=59,user=  0,max= 256,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[TXTQA   ] id=5a,user=  0,max=  16,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[SiMainQ ] id=5b,user= 51,max= 128,len= 20,nQ=   0, [SSU_Main,90]snd=     2, [siMain  ,79]rcv=     2, err=0`
` MI[SBTQ    ] id=5c,user=  0,max= 256,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[CICASQ  ] id=5d,user=  0,max= 200,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[CIMMIQ  ] id=5e,user=  0,max= 200,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[CIPAPPMM] id=5f,user=  0,max= 200,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[CIPCCQ  ] id=60,user=  0,max= 200,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[CIPUPGRA] id=61,user=  0,max= 200,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[CIAIQ   ] id=62,user=  0,max= 200,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[UI2HCQ  ] id=63,user=  0,max= 200,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[ISR2CIQ ] id=64,user= 5a,max= 200,len= 16,nQ=   0, [CIDetect,45]snd=     1, [CITask  ,45]rcv=     1, err=0`
` MI[GLBTQ   ] id=65,user=  0,max= 200,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[OC_Q    ] id=66,user=  0,max= 200,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[ME_Q    ] id=67,user=  0,max= 200,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[nn2MK_Q ] id=68,user=  0,max= 200,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[DC_Q    ] id=69,user=  0,max= 200,len= 24,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[FIN_Q   ] id=6a,user=  0,max= 200,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[MHEGMQ  ] id=6b,user=  0,max=  50,len=  4,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[A_RQ    ] id=6c,user=  0,max= 256,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[A_RQ    ] id=6d,user=  0,max= 256,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[A_RQ    ] id=6e,user=  0,max= 256,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[SMgr    ] id=6f,user=  0,max= 256,len= 16,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` MI[AniMsgQ ] id=70,user=  0,max= 128,len= 20,nQ=   0, [Keyboard,99]snd=     0, [Keyboard,99]rcv=     0, err=0`
` Total 33 Message Queues`
` `
`2:systemInfo $ 001671.312499:TIMER_E ] Firing CB Timer(PQ_CheckDimmingPeriodic             ) 65, Exp=671.002, Real=671.311, Jit=309`

`2:systemInfo $ rcode`
`001683.376371:Keyboard]   <  > Group {c[0x0001:KR] f[Korea, Republic of]}`
`001683.383285:Keyboard]    +<  > Country {c[0x4b4f52:KR] 4[0] 5[0] C[0] O[0] L[0] V[0] N[0] D[1] A[1] dvr[1] ttx[0] acms[0] dAboost[0] mono[0] i/ii[0] cip[0] f[Korea, Republic of]}`
`001683.399615:Keyboard]   <  > Group {c[0x0002:US] f[United States]}`
`001683.406044:Keyboard]    +<  > Country {c[0x555341:US] 4[0] 5[0] C[0] O[0] L[0] V[0] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[0] mono[0] i/ii[0] cip[0] f[United States]}`
`001683.421915:Keyboard]    +<  > Country {c[0x43414e:CA] 4[0] 5[0] C[0] O[0] L[0] V[0] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[0] mono[0] i/ii[0] cip[0] f[Canada]}`
`001683.437247:Keyboard]    +<  > Country {c[0x4d4558:MX] 4[0] 5[0] C[0] O[0] L[0] V[0] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[0] mono[0] i/ii[0] cip[0] f[Mexico]}`
`001683.452321:Keyboard]   <  > Group {c[0x0003:BR] f[Brazil]}`
`001683.458155:Keyboard]    +<  > Country {c[0x425241:BR] 4[1] 5[0] C[0] O[1] L[0] V[0] N[0] D[1] A[0] dvr[1] ttx[0] acms[0] dAboost[0] mono[0] i/ii[0] cip[0] f[Brazil]}`
`001683.473262:Keyboard]    +<  > Country {c[0x43484c:CL] 4[1] 5[0] C[0] O[1] L[0] V[0] N[0] D[1] A[0] dvr[1] ttx[0] acms[0] dAboost[0] mono[0] i/ii[0] cip[0] f[Chile]}`
`001683.488442:Keyboard]    +<  > Country {c[0x504552:PE] 4[1] 5[0] C[0] O[1] L[0] V[0] N[0] D[1] A[0] dvr[1] ttx[0] acms[0] dAboost[0] mono[0] i/ii[0] cip[0] f[Peru]}`
`001683.503477:Keyboard]    +<  > Country {c[0x415247:AR] 4[1] 5[0] C[0] O[1] L[0] V[0] N[0] D[1] A[0] dvr[1] ttx[0] acms[0] dAboost[0] mono[0] i/ii[0] cip[0] f[Argentina]}`
`001683.518941:Keyboard]   <  > Group {c[0x000b:XA] f[[VIRTUAL] A-CSA]}`
`001683.525548:Keyboard]    +<  > Country {c[0x584141:XA] 4[0] 5[0] C[0] O[0] L[0] V[0] N[0] D[0] A[0] dvr[0] ttx[0] acms[0] dAboost[0] mono[0] i/ii[0] cip[0] f[[VIRTUAL] A-CSA]}`
`001683.541571:Keyboard]   `<TC>` Group {c[0x0004:EU] f[EU]}`
`001683.546995:Keyboard]    +<  > Country {c[0x474252:UK] 4[0] 5[1] C[1] O[1] L[1] V[0] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[United Kingdom]}`
`001683.562967:Keyboard]    +<  > Country {c[0x465241:FR] 4[0] 5[0] C[1] O[0] L[1] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[France]}`
`001683.578274:Keyboard]    +<  > Country {c[0x444555:DE] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Germany]}`
`001683.593463:Keyboard]    +<  > Country {c[0x495441:IT] 4[0] 5[0] C[1] O[0] L[1] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Italy]}`
`001683.608677:Keyboard]    +<  > Country {c[0x455350:ES] 4[1] 5[0] C[1] O[1] L[0] V[0] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Spain]}`
`001683.623829:Keyboard]    +<  > Country {c[0x535745:SE] 4[0] 5[0] C[1] O[1] L[1] V[1] N[1] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Sweden]}`
`001683.639085:Keyboard]    +<  > Country {c[0x46494e:FI] 4[0] 5[0] C[1] O[1] L[1] V[1] N[1] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Finland]}`
`001683.654348:Keyboard]    +<  > Country {c[0x415554:AT] 4[1] 5[0] C[1] O[1] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Austria]}`
`001683.669543:Keyboard]    +<  > Country {c[0x42454c:BE] 4[1] 5[0] C[1] O[1] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Belgium]}`
`001683.684892:Keyboard]    +<  > Country {c[0x435a45:CZ] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Czech Republic]}`
`001683.700874:Keyboard]    +<  > Country {c[0x444e4b:DK] 4[0] 5[0] C[1] O[1] L[1] V[1] N[1] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Denmark]}`
`001683.716290:Keyboard]    +<  > Country {c[0x475243:GR] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Greece]}`
`001683.731375:Keyboard]    +<  > Country {c[0x4c5558:LU] 4[1] 5[0] C[1] O[1] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Luxembourg]}`
`001683.746959:Keyboard]    +<  > Country {c[0x4e4c44:NL] 4[1] 5[0] C[1] O[1] L[1] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Netherlands]}`
`001683.762691:Keyboard]    +`<TC>` Country {c[0x424752:BG] 4[1] 5[0] C[1] O[0] L[0] V[0] N[0] D[0] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Bulgaria]}`
`001683.778149:Keyboard]    +<  > Country {c[0x485256:HR] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Croatia]}`
`001683.793332:Keyboard]    +<  > Country {c[0x48554e:HU] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Hungary]}`
`001683.808668:Keyboard]    +<  > Country {c[0x49524c:IE] 4[0] 5[1] C[1] O[1] L[1] V[1] N[1] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Ireland]}`
`001683.824044:Keyboard]    +<  > Country {c[0x4e4f52:NO] 4[0] 5[0] C[1] O[0] L[1] V[1] N[1] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Norway]}`
`001683.839342:Keyboard]    +<  > Country {c[0x504f4c:PL] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Poland]}`
`001683.854603:Keyboard]    +<  > Country {c[0x505254:PT] 4[1] 5[0] C[1] O[0] L[1] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Portugal]}`
`001683.869882:Keyboard]    +<  > Country {c[0x524f55:RO] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Romania]}`
`001683.885216:Keyboard]    +<  > Country {c[0x525553:RU] 4[1] 5[0] C[1] O[0] L[0] V[0] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Russian Federation]}`
`001683.901485:Keyboard]    +<  > Country {c[0x535242:RS] 4[1] 5[0] C[1] O[0] L[0] V[0] N[0] D[0] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Serbia]}`
`001683.916716:Keyboard]    +<  > Country {c[0x53564e:SI] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Slovenia]}`
`001683.931976:Keyboard]    +<  > Country {c[0x434845:CH] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Switzerland]}`
`001683.947646:Keyboard]    +<  > Country {c[0x545552:TR] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Turkey]}`
`001683.962896:Keyboard]    +<  > Country {c[0x4d4152:MA] 4[1] 5[0] C[1] O[0] L[1] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Morocco]}`
`001683.978273:Keyboard]    +<  > Country {c[0x554b52:UA] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Ukraine]}`
`001683.993448:Keyboard]    +<  > Country {c[0x4b415a:KZ] 4[1] 5[0] C[1] O[0] L[0] V[0] N[0] D[0] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Kazakhstan]}`
`001684.009124:Keyboard]    +<  > Country {c[0x4c5455:LT] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Lithuania]}`
`001684.024615:Keyboard]    +<  > Country {c[0x455354:EE] 4[1] 5[0] C[1] O[0] L[1] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Estonia]}`
`001684.039920:Keyboard]    +<  > Country {c[0x4c5641:LV] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Latvia]}`
`001684.055230:Keyboard]    +<  > Country {c[0x53564b:SK] 4[1] 5[0] C[1] O[0] L[0] V[0] N[0] D[0] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Slovakia]}`
`001684.070511:Keyboard]    +<  > Country {c[0x414c42:AL] 4[1] 5[0] C[1] O[0] L[0] V[0] N[0] D[0] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Albania]}`
`001684.085844:Keyboard]    +<  > Country {c[0x424948:BA] 4[1] 5[0] C[1] O[0] L[0] V[0] N[0] D[0] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[Bosnia and Herzegovina]}`
`001684.102437:Keyboard]    +<  > Country {c[0x5f5f5f:__] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[1] f[__]}`
`001684.117291:Keyboard]   <  > Group {c[0x0005:CN] f[China]}`
`001684.122974:Keyboard]    +<  > Country {c[0x584341:CNBJ] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[China Beijing]}`
`001684.139109:Keyboard]    +<  > Country {c[0x584342:CHANGCHUN] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[China Changchun Cable]}`
`001684.156269:Keyboard]    +<  > Country {c[0x584343:CHANGSHA] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[China Changsha PN]}`
`001684.172831:Keyboard]    +<  > Country {c[0x584344:CHENGDU] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[China Chengdu XW]}`
`001684.189308:Keyboard]    +<  > Country {c[0x584345:DALIAN] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[China Dalian TT]}`
`001684.205646:Keyboard]    +<  > Country {c[0x584346:FUZHOU] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[China Fuzhou Cable]}`
`001684.222270:Keyboard]    +<  > Country {c[0x584347:GUANGZHOU] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[China Guangzhou PN]}`
`001684.239157:Keyboard]    +<  > Country {c[0x584348:HEBEI] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[China Hebei PN]}`
`001684.255352:Keyboard]    +<  > Country {c[0x584349:HEFEI] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[China Hefei Cable]}`
`001684.271657:Keyboard]    +<  > Country {c[0x58434a:JILIN] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[China JiLin PN]}`
`001684.287823:Keyboard]    +<  > Country {c[0x58434b:NINGBO] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[China Ningbo Cable]}`
`001684.304438:Keyboard]    +<  > Country {c[0x58434c:SHENYANG] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[China Shenyang Cable]}`
`001684.321395:Keyboard]    +<  > Country {c[0x58434d:WUHAN] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[China Wuhan GD]}`
`001684.337569:Keyboard]    +<  > Country {c[0x58434e:XIAN] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[China Xian PN]}`
`001684.353434:Keyboard]    +<  > Country {c[0x58434f:XIAMEN] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[China Xiamen Cable]}`
`001684.370083:Keyboard]    +<  > Country {c[0x584350:ZHENGZHOU] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[China Zhengzhou Cable]}`
`001684.387213:Keyboard]    +<  > Country {c[0x584351:ZHUHAI] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[China Zhuhai Cable]}`
`001684.403826:Keyboard]    +<  > Country {c[0x58465a:CNO] 4[1] 5[0] C[1] O[0] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[China Others]}`
`001684.419671:Keyboard]    +<  > Country {c[0x484b47:HK] 4[0] 5[1] C[0] O[0] L[1] V[0] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[0] cip[0] f[Hong Kong]}`
`001684.435143:Keyboard]   <  > Group {c[0x000c:XB] f[[VIRTUAL] A-ASIA]}`
`001684.441784:Keyboard]    +<  > Country {c[0x584142:XB] 4[0] 5[0] C[0] O[0] L[0] V[0] N[0] D[0] A[0] dvr[0] ttx[2] acms[1] dAboost[0] mono[0] i/ii[0] cip[0] f[[VIRTUAL] A-ASIA]}`
`001684.457806:Keyboard]   <  > Group {c[0x0006:AU] f[Australia]}`
`001684.463832:Keyboard]    +<  > Country {c[0x415553:AU] 4[0] 5[0] C[0] O[1] L[1] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[0] cip[0] f[Australia]}`
`001684.479314:Keyboard]    +<  > Country {c[0x4e5a4c:NZ] 4[0] 5[1] C[0] O[1] L[1] V[0] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[0] cip[0] f[New Zealand]}`
`001684.494942:Keyboard]   <  > Group {c[0x0007:SG] f[Singapore]}`
`001684.501064:Keyboard]    +<  > Country {c[0x534750:SG] 4[1] 5[0] C[0] O[1] L[1] V[0] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[1] cip[0] f[Singapore]}`
`001684.516509:Keyboard]   <  > Group {c[0x0008:ZA] f[South Africa]}`
`001684.522809:Keyboard]    +<  > Country {c[0x5a4146:ZA] 4[1] 5[1] C[0] O[1] L[0] V[0] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[1] cip[0] f[South Africa]}`
`001684.538521:Keyboard]   <  > Group {c[0x0009:VN] f[Viet Nam]}`
`001684.544464:Keyboard]    +<  > Country {c[0x564e4d:VN] 4[1] 5[0] C[0] O[1] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[1] cip[0] f[Viet Nam]}`
`001684.559814:Keyboard]   <  > Group {c[0x000a:TW] f[Taiwan]}`
`001684.565575:Keyboard]    +<  > Country {c[0x54574e:TW] 4[1] 5[0] C[0] O[1] L[0] V[0] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[Taiwan]}`
`001684.580775:Keyboard]    +<  > Country {c[0x434f4c:CO] 4[1] 5[0] C[0] O[1] L[0] V[0] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[Colombia]}`
`001684.596189:Keyboard]    +<  > Country {c[0x50414e:PA] 4[1] 5[0] C[0] O[1] L[0] V[0] N[0] D[1] A[0] dvr[0] ttx[0] acms[0] dAboost[1] mono[0] i/ii[1] cip[0] f[Panama]}`
`001684.611261:Keyboard]   <  > Group {c[0x000d:IL] f[Israel]}`
`001684.617107:Keyboard]    +<  > Country {c[0x495352:IL] 4[1] 5[0] C[0] O[1] L[0] V[0] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[0] cip[0] f[Israel]}`
`001684.632182:Keyboard]   <  > Group {c[0x000e:ID] f[Indonesia]}`
`001684.638309:Keyboard]    +<  > Country {c[0x49444e:ID] 4[1] 5[0] C[0] O[1] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[1] cip[0] f[Indonesia]}`
`001684.653637:Keyboard]   <  > Group {c[0x000f:MY] f[Malaysia]}`
`001684.659750:Keyboard]    +<  > Country {c[0x4d5953:MY] 4[1] 5[1] C[0] O[1] L[1] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[1] cip[0] f[Malaysia]}`
`001684.675143:Keyboard]   <  > Group {c[0x0010:IR] f[Iran]}`
`001684.680743:Keyboard]    +<  > Country {c[0x49524e:IR] 4[1] 5[0] C[0] O[1] L[0] V[1] N[0] D[1] A[0] dvr[0] ttx[0] acms[1] dAboost[1] mono[0] i/ii[1] cip[0] f[Iran]}`
`001684.695728:Keyboard]    >> gnRmmNumOfGroup [16] gnRmmNumOfCountryInGroup[37] : Num of Cuntry in This Group[1]`
`001684.705943:Keyboard]    >> RGN[0x04424752] GRP[0x0004 : EU - EU] COUNTRY[0x424752 : BG - Bulgaria]`

`2:systemInfo $ 001684.717770:TIMER_E ] Firing EV Timer 81921, Exp=683.770, Real=684.717, Jit=947`
`001684.727147:TIMER_E ] Firing CB Timer(PQ_CheckDimmingPeriodic             ) 65, Exp=683.392, Real=684.717, Jit=1325`