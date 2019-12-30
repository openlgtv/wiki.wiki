# \~

\~=\~=\~=\~=\~=\~=\~=\~=\~=\~= PuTTY log 2010.10.13 22:05:18
=\~=\~=\~=\~=\~=\~=\~=\~=\~=\~=\~=

BusyBox v1.2.1 (2009.11.25-11:02+0000) Built-in shell (ash) Enter 'help'
for a list of built-in commands.

/ $ help

Built-in commands:

-----

. : \[ \[\[ alias bg break cd chdir command continue echo eval exec exit
export false fg getopts hash help jobs kill let local pwd read readonly
return set shift source test times trap true type ulimit umask unalias
unset wait

/ $ pwd / / $ export export HOME='/' export PWD='/' export TERM='linux'
export appxip_addr='0x2400000' export bcmrac='3' export bver='1.02.11'
export mem='316M' export migration_cost='1000' export
start_kernel='2275' / $ set HOME='/' IFS=' ' OPTIND='1'
PATH='/usr/local/bin:/usr/bin:/sbin:/bin' PPID='1' PS1='\\w \\$ '
PS2='\> ' PS4='+ ' PWD='/' TERM='linux' _='export'
appxip_addr='0x2400000' bcmrac='3' bver='1.02.11' mem='316M'
migration_cost='1000' start_kernel='2275' / $ ls bin etc init lib mnt
root sys usr dev home lg linuxrc proc sbin tmp var / $ moun t t
/dev/root on / type squashfs (ro,relatime) /dev/mtdblock4 on
/mnt/lg/lginit type squashfs (ro,relatime) proc on /proc type proc
(rw,relatime) tmp on /tmp type ramfs (rw,relatime) sysfs on /sys type
sysfs (rw,relatime) usbfs on /proc/bus/usb type usbfs (rw,relatime) bt
on /mnt/lg/bt type tmpfs (rw,relatime,size=10240k) /dev/mtdblock5 on
/mnt/lg/model type squashfs (ro,relatime) /dev/mtdblock10 on
/mnt/lg/res/lgres type squashfs (ro,relatime) /dev/mtdblock12 on
/mnt/lg/res/ezcal type squashfs (ro,relatime) /dev/mtdblock13 on
/mnt/lg/res/estreamer type squashfs (ro,relatime) /dev/mtdblock14 on
/usr/local type squashfs (ro,relatime) tmpfs on /usr/local/etc type
tmpfs (rw,relatime,size=1024k) /dev/mtdblock15 on /mnt/addon type
squashfs (ro,relatime) /dev/mtdblock23 on /mnt/lg/ciplus/cert type
squashfs (ro,relatime) /dev/mtdblock24 on /mnt/lg/ciplus/authcxt type
yaffs2 (rw,relatime) /dev/mtdblock7 on /mnt/lg/cmn_data type yaffs2
(rw,noatime) /dev/mtdblock7 on /mnt/flash/data type yaffs2 (rw,noatime)
/dev/mtdblock25 on /mnt/user type jffs2 (rw,relatime) /dev/mtdblock16 on
/mnt/game type squashfs (ro,relatime) /dev/mtdblock17 on
/mnt/cache/flash type yaffs2 (rw,noatime) /dev/mtdblock18 on
/mnt/browser type squashfs (ro,relatime) /dev/mtdblock19 on
/mnt/cache/browser type yaffs2 (rw,noatime) /dev/mtdblock19 on /home
type yaffs2 (rw,noatime) lgapp_xip on /mnt/lg/lgapp type cramfs
(ro,relatime) /dev/mtdblock11 on /mnt/lg/res/lgfont type squashfs
(ro,relatime) / $ exit

BusyBox v1.2.1 (2009.11.25-11:02+0000) Built-in shell (ash) Enter 'help'
for a list of built-in commands.

/ $ exit

^\[\[20\~Enabling display debug message

  -   - 00:00:00.018 BCHP: Strap ddr config=0x1

000000.384065:RootInit\] \*\*\* 00:00:00.018 BCHP: Strapped for 32 bit
UMA 000000.386433:RootInit\] \#\#\# 00:00:00.021
nexus_platform_pinmux: SUN_TOP_CTRL_PIN_MUX_CTRL_4 00480003
000000.386582:RootInit\] 000000.386655:RootInit\] \#\#\# 00:00:00.021
nexus_platform_pinmux: SUN_TOP_CTRL_PIN_MUX_CTRL_4 00480003
000000.386765:RootInit\] 000000.396444:RootInit\] \*\*\* 00:00:00.031
BHDR_FE: Power Management is DISABLED 000000.396807:RootInit\] \*\*\*
00:00:00.031 BHDR_FE: HDMI_RX_FE_0 Block Configuration
000000.396933:RootInit\] \*\*\* 00:00:00.031 BHDR_FE: HDMI_RX_FE_0
Equalizer: 0; External Switch: 0; 3549 HPD Pin Disconnected: 0
000000.397178:RootInit\] \*\*\* 00:00:00.032 BHDR_FE: HDMI_RX_FE_0
Equalizer is DISABLED; CTL_1 4AFF8012 000000.398983:RootInit\] \*\*\*
00:00:00.033 nexus_hdmi_input: Power Management is DISABLED...
000000.399154:RootInit\] \*\*\* 00:00:00.034 nexus_hdmi_input: Power
Management is DISABLED... 000000.399781:RootInit\] \*\*\* 00:00:00.034
nexus_hdmi_input: Power Management is DISABLED...
000000.400276:RootInit\] \*\*\* 00:00:00.035 nexus_audio_module: FW
download not used 000000.410901:RootInit\] \*\*\* 00:00:00.045
nexus_video_decoder: FW download not used 000000.559715:RootInit\]
\*\*\* 00:00:00.194 BXVD(\[00\]): BXVD_Open() - Firmware revision:
150320 000000.603850:RootInit\] \*\*\* 00:00:00.238
nexus_frontend_3556: Initializating 3556 demodulator core...
000000.611705:RootInit\] \*\*\* 00:00:00.246 nexus_frontend_3556:
Initializating 3556 demodulator core... Done 000000.651770:RootInit\]
--------------------------------------- 000000.651904:RootInit\] Found
valid NVM Backup Data at Flash 000000.651969:RootInit\] =\> Use this at
Bootup time\! 000000.652071:RootInit\]
--------------------------------------- 000000.664502:RootInit\] NVM\]
ID set as 0xa8 : PageSize 128 000000.664861:RootInit\] ToolOptionDB
nConfig =255 000000.665191:RootInit\] cableMode: 1
000000.665293:RootInit\] cable ID: 1 000000.665432:RootInit\]
\[PRJ_NAME: dvb_bb_bcm3556\] <UI_MAIN_PreInitializeCountry:2899>
000000.665511:RootInit\] \[RMM_GROUP_CODE: 0x0004\]
<UI_MAIN_PreInitializeCountry:2901> 000000.665586:RootInit\]
\[RMM_COUNTRY_CODE: 0x46494e: FIN\]
<UI_MAIN_PreInitializeCountry:2903> 000000.666446:tFEInit \]
000000.666564:tFEInit \] \[F_ ___\] FE_InitializeModule(Finland)
START 000000.666807:tFEInit \] \[F_ ___\] DDI_TU_Probe()
000000.733588:RootInit\] API_DDM_INIT_HDMISW Done\!
000000.733684:RootInit\] \[HW port\] LCD models---
000000.733754:RootInit\] \[HW port\] FRC_CHIP_URSA3_EXTERNAL
000000.733824:RootInit\] \[HW port\] MiniLVDS 000000.733891:RootInit\]
\[HW port\] DDR 512MB 000000.733956:RootInit\] \[HW port\] FHD panel
000000.734041:RootInit\] \[HW port\] GIP panel 000000.734109:RootInit\]
\[HW port\] Non-OLED 000000.747594:RootInit\] Good\!\!\!
DDI_VIDEO_BCMInit : Success 000000.759689:RootInit\]
BKNI_P_GetTrackAllocEntry_resize: resizing from 4096-\>8192
000000.761611:RootInit\] BKNI_Malloc(linuxuser) top users:

```
   blocks,   bytes, filename:line
```
000000.761732:RootInit\] 2428, 466176,
commonutils/vdb/3556/C0/bvdb.c:347 000000.761809:RootInit\] 390, 17160,
magnum/portinginterface/vdc/3556/bvdc_bufferheap_priv.c:636
000000.761885:RootInit\] 261, 41760,
../magnum/basemodules/mem/bmem_system.c:253 000000.795234:RootInit\]
Initially Suspend Good Check Task

000000.797192:RootInit\] \*\*\* 00:00:00.432 BHDR_FE: HDMI_RX_FE_0
Block Configuration 000000.797676:RootInit\] \*\*\* 00:00:00.432
BHDR_FE: HDMI_RX_FE_0 Equalizer: 0; External Switch: 1; 3549 HPD Pin
Disconnected: 0 000000.798146:RootInit\] \*\*\* 00:00:00.433 BHDR_FE:
HDMI_RX_FE_0 Equalizer is DISABLED; CTL_1 4AFF8012
000000.802788:RootInit\] BHDR_P_HotPlugConnect_isr()...........\!\!
000000.803097:RootInit\] \*\*\* 00:00:00.437 nexus_hdmi_input: Power
Management is DISABLED... 000000.803353:RootInit\] \*\*\* 00:00:00.438
nexus_hdmi_input: CH0 Manual HdmiInput_ConfgureAfterHotPlug: 0,
VideoConnected: 0 000000.803606:RootInit\] \*\*\* 00:00:00.438 BHDR: CH0
ConfigureAfterHotPlug Interrupt Status: 0 000000.803857:RootInit\]
\*\*\* 00:00:00.438 BHDR: CH0 Front End
(HDMI_RX_FE_0_RESET_CONTROL) held in RESET: 80000000
000000.805373:tFEInit \] \[T0 DDI\] Probe PLL :
TUNER_Z_TDFR_G1(TUNER_LGT10) 000000.806436:n1_006 \]
VDEC_Task_CheckGoodVideo at 605\> Starting on port \[0\]\[0x1ba997c\]

000000.837070:tFEInit \] \[T0 DDI\] \>\>\> PROBE OK : PLL \<\<\<
000000.837174:tFEInit \] \[T0 DDI\] Probe DTV (DEMOD_CXD1978)
000000.847705:tFEInit \] \[T0 DDI\] \>\>\> PROBE OK : DTV \<\<\<
000000.847787:tFEInit \] \[T0 DDI\] Probe ATV :
TUNER_Z_TDFR_G1(TUNER_LGT10) 000000.862554:tAUDInit\] AUDIO
PreinitTask Done\! Now task is exiting(838554) OSA_DeleteTask(taskId =
2d) called, tId = 2d _OSA_cleanup_handle. clean thread (2d:tAUDInit)
000000.867182:RootInit\] NEXUS_Display_SetSettings : 128, 1
\>\>\>\>\>\>\>\>\>\>\>\>\>\>\>\>\>\>\>\> 000000.874493:tFEInit \] \[T0
DDI\] \>\>\> PROBE OK : ATV \<\<\< 000000.874594:tFEInit \] \[F_
___\] FE_ATV_Initialize() 000000.875381:tFEInit \] \[T_ LGT10\]
SmartTuneTable4TDFRG \!\!\! 000000.875476:tFEInit \] \[T_ LGT10\]
SmartTuneTable4TDFRG \!\!\! 000000.875548:tFEInit \] \[F_ ___\]
FE_DTV_Initialize() 000000.875680:tFEInit \] \[F_ ___\]
FE_InitializeModule() END 000000.875746:tFEInit \]
000000.875936:tFEInit \] FE PreinitTask Done\! Now task is
exiting(8384f0) OSA_DeleteTask(taskId = 2a) called, tId = 2a
_OSA_cleanup_handle. clean thread (2a:tFEInit )
000000.891600:RootInit\] 000000.891693:RootInit\]
================================================
000000.891766:RootInit\] Power On Mode: LOCAL KEY(0x22)
000000.891835:RootInit\]
================================================
000000.892949:RootInit\]
==============================================================
000000.893050:RootInit\] System activated by
POWER_ON_BY_LOCAL_KEY\[22\] 000000.893121:RootInit\]
==============================================================
000000.895463:tGFXInit\] /usr/local/etc/directfbrc was created

000000.906203:tGFXInit\] \#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#\#
position = 0 0 1920 1080 000000.930911:RootInit\] ++++++++++++ Enter
CM_ReadMap 3PON ++++++++++++ 000000.933729:RootInit\] ============Start
FRC Initialize...================

#### \[ 0.934:RootInit\]

\=====================================

```
Warning at DDI_CMNIO_I2C_Read()@cmnio/cmnio_i2c_ddi.c:369
```
-----

I2cRead error \[No ACK\] : channel 4, device 1E
======================================================================
000000.934549:RootInit\] Not support localdimming\!
000000.935315:tCMNvmRd\] ==\>\> _gCNVM_Header.numOfVCHs: 87

Now task is exiting(464330) OSA_DeleteTask(taskId = 35) called, tId =
35 _OSA_cleanup_handle. clean thread (35:tCMNvmRd)
000000.961854:tUiPInit\] \#\#\#\#\#\#\#\#\#\#_MAIN_PreInitialize ::
AUTO NUMBER\[ 1 \]\#\#\#\#\#\#\#\#\#\#\#\#\#\# 000000.961966:tUiPInit\]
cableMode: 1 000000.962088:tUiPInit\] cable ID: 1
000000.968333:RootInit\]

leftskew = 0 , rightskew = 0

versionFromReg = 0x150 versionFromBin = 0x150 000000.973108:RootInit\]
FRC Firmware Version is Same (Current Ver. 150)

000000.975593:tUiPInit\] DDI_AUDIO_SetUserAnalogMode ::
gAudDrvCommon.audIsPreSourceAutoAV = 0, eMode = 0
000000.977587:tUiPInit\] DDI_PQL_InitDB \[ 1\]

-----

\[PQ_GetSrcFmt, 2836\] PQ_GetPqlInputType isn't correct \!\!:
\[PQ_GetSrcFmt, 2837\] \*ret = -1, 0xffffffff \[PQ_GetSrcFmt, 2838\]
nPqlInputTypeIdx = 0, 0x0 Now task is exiting(7902a8)
OSA_DeleteTask(taskId = 34) called, tId = 34 _OSA_cleanup_handle.
clean thread (34:tUiPInit) 000000.980715:RootInit\] End FRC
Initialize... 000000.980852:RootInit\] manualMode = 0
000000.980925:RootInit\] =====================42inch VcomPGamma value
======================

000000.981869:RootInit\] MAX9668 test read reg addr=0x2, val=0x36e

000000.982354:RootInit\] MAX9668 test read reg addr=0x3, val=0x342

000000.983585:RootInit\] MAX9668 test read reg addr=0x4, val=0x303

000000.984775:RootInit\] MAX9668 test read reg addr=0x5, val=0x28d

000000.985728:RootInit\] MAX9668 test read reg addr=0x6, val=0x189

000000.986151:RootInit\] MAX9668 test read reg addr=0x7, val=0x109

000000.986888:RootInit\] MAX9668 test read reg addr=0xb, val=0xc4

000000.987415:RootInit\] MAX9668 test read reg addr=0xc, val=0x98

000000.988505:RootInit\] Pgamma Data is same....

000000.988585:RootInit\] =====================VcomPGamma aleady
updated======================

000000.988661:RootInit\] Tcon init..............

000000.988740:RootInit\] 120Hz aTest15ODtbl OD table loading....

000000.988812:RootInit\] ODC table upload.....

000001.009195:tGFXInit\] View allocation by socket: Disabled\!

000001.009317:tGFXInit\] GPU Debug Disabled\!

000001.020321:tGFXInit\] <GFXOSD> EnableVirtualOSD(0)
000001.052081:RootInit\] FRC Initialize Task Done\! \[SIGCHLD\]pid(301)
is killed 000001.138253:tGFXInit\] GFXOSD Task done\! Now task is
exiting(838744) OSA_DeleteTask(taskId = 33) called, tId = 33
_OSA_cleanup_handle. clean thread (33:tGFXInit)
000001.178350:RootInit\] Font(/mnt/lg/res/lgfont/tt7268m_804.ttf) has
opened 000001.182668:RootInit\] country code: \[0x46494e\]
000001.203186:RootInit\]
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
000001.203303:RootInit\] _MAIN_InitCountry
\[country:0x46494e\]\[RMM_COUNTRY_CODE:0x46494e:FIN\]
000001.203375:RootInit\]
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*
000001.277107:RootInit\] Set Video Block --\> ON
000001.287294:RootInit\] API_AUDIO_SetBTConnetcion():: Sleep 10 ms
000001.294156:RootInit\] \#\#\# 00:00:00.928 nexus_vdb: Displayed
Aspect Ratio 3, Source Aspect Ratio 2, DisplaySourceAs 0x0
000001.312812:RootInit\] EU

```
_SourcePendingCB :=========================================================
_SourcePendingCB : ------------- source pending occurred -----------------
_SourcePendingCB :=========================================================
VIDEO_SetRTS : RTS configuration Start _____
```
```
Frame Rate 6, refresh rate 50000[Hz] 
```
```
Display Output is non Free Run 50[Hz] 
```
000001.455576:n1_000 \] \#\#\# 00:00:01.090 nexus_vdb: Displayed
Aspect Ratio 3, Source Aspect Ratio 2, DisplaySourceAs 0x0
000001.524077:RootInit\] \*\*\* 00:00:01.158 nexus_audio_input: Post
Processing Stage 0x2bc49830 for destination 0x2bb81eb8 (port 10)

```
VIDEO_SetRTS : RTS configuration End _____
```
000001.667592:RootInit\] \[WSS Disable\] 000001.723395:RootInit\] -----
path control ----

000001.742560:RootInit\]
Font(/mnt/lg/res/lgfont/lg_display_eu_newdingbet.ttf) has opened
000001.896827:RootInit\] \[system(/mnt/addon/browser/opt/msdl &), pid :
348\] pidMSDL 361 TV_OpenInterface: Shared memory address 0x2ab58000
000002.078674:tUiMain \] Model Name = 42LD750-ZA

000002.130411:tVIDEO \] S Transition(TOGGLE) \! 000002.130557:tVIDEO \]
E Transition(TOGGLE) \!

```
_SourcePendingCB :=========================================================
_SourcePendingCB : ------------- source pending occurred -----------------
_SourcePendingCB :=========================================================
VIDEO_SetRTS : RTS configuration Start _____
```
```
Frame Rate 6, refresh rate 50000[Hz] 
```
000002.163754:n1_000 \] \#\#\# 00:00:01.798 nexus_vdb: Displayed
Aspect Ratio 3, Source Aspect Ratio 2, DisplaySourceAs 0x0
000002.164466:tPQPrelo\] PQ PreloadTask Done\! Now task is
exiting(8384b4) OSA_DeleteTask(taskId = 5d) called, tId = 5d
_OSA_cleanup_handle. clean thread (5d:tPQPrelo)

```
VIDEO_SetRTS : RTS configuration End _____
_SourcePendingCB :=========================================================
_SourcePendingCB : ------------- source pending occurred -----------------
_SourcePendingCB :=========================================================
VIDEO_SetRTS : RTS configuration Start _____
```
```
Frame Rate 6, refresh rate 50000[Hz] 
```
000002.350676:n1_000 \] \#\#\# 00:00:01.985 nexus_vdb: Displayed
Aspect Ratio 3, Source Aspect Ratio 2, DisplaySourceAs 0x0
000002.357656:tCMMain \] \*\*\* 00:00:01.992 nexus_audio_input: Post
Processing Stage 0x2bc49830 for destination 0x2bb81eb8 (port 10)

```
VIDEO_SetRTS : RTS configuration End _____
```
000002.484046:n1_002 \] \#\# noisePresent\[1\], stereo\[0\], sap\[0\],
dualMono\[0\], nicam\[0\] \#\#\#\#\#\#

000002.585187:tVIDEO \] S Format is Vaild(GOOD) \! 000002.604418:tVIDEO
\] \#\#\# 00:00:02.239 nexus_vdb: Displayed Aspect Ratio 3, Source
Aspect Ratio 2, DisplaySourceAs 0x0 000002.670439:tVIDEO \] E Format is
Vaild(GOOD) \! 000002.877977:n1_002 \] \#\# noisePresent\[0\],
stereo\[0\], sap\[0\], dualMono\[0\], nicam\[0\] \#\#\#\#\#\#

000002.993531:tVIDEO \] S Format is Stable(SCREEN ON) \!
000002.993705:tVIDEO \] ======\> sent good message\!

000002.993784:tVIDEO \] E Format is Stable(SCREEN ON) \!
000003.027256:tVIDEO \] \#\#\# 00:00:02.662 nexus_vdb: Displayed Aspect
Ratio 3, Source Aspect Ratio 2, DisplaySourceAs 0x0 000003.074078:tVIDEO
\] Set Video Block --\> OFF 000003.074241:tVIDEO \] INPUT CHANGE End\!
000003.316085:tUiMain \] API_AUDIO_SetBTConnetcion():: Sleep 10 ms
000003.538645:tUiMain \] API_AUDIO_SPDIFOutBlock():: Sleep 30 ms
000003.561732:tUiMain \] API_AUDIO_SetBTConnetcion():: Sleep 10 ms
Checking & Importing debug symbols from file /lg/lgapp/RELEASE.sym
Checking & Importing debug symbols from file
/mnt/lg/res/lgres/RELEASE.sym 32bit symbol Hash Mode nTxtSyms = 74636
4.619000\] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
0m pSymTabBase = \[0x\[ 4.628000\] ehci-brcm ehci-brcm.0: Broadcom STB
EHCI 4f5c0014..0x4f69aaa4) \[ 4.636000\] ehci-brcm ehci-brcm.0: new USB
bus registered, assigned bus number 1 pSymHashBase =
\[0x4f69aaa8..0x4f6e38d8) pSymStrBase = \[0x4f8df0fc..0x4f7512)
nDwarfLst = 1859 pDwarfLst = \[0x4f6e38e4..0x4f6e72fc) pDwarfData =
\[0x4f6e72fc..0x4f8df0fc) 102 ms elapsed in importing symbols
000004.619055:RootInit\] blkdevname = /dev/m\[ 4.677000\] ehci-brcm
ehci-brcm.0: irq 34, io mem 0x10780300 tdblock10

000004.619215:RootInit\] RA Old value \[ 4.689000\] ehci-brcm
ehci-brcm.0: USB 0.0 started, EHCI 1.00 = 256

\[ 4.702000\] usb usb1: New USB device found, idVendor=1d6b,
idProduct=0002 \[ 4.708000\] usb usb1: New USB device strings: Mfr=3,
Product=2, SerialNumber=1 \[ 4.716000\] usb usb1: Product: Broadcom STB
EHCI \[ 4.721000\] usb usb1: Manufacturer: Linux 2.6.31-1.0 ehci_hcd \[
4.726000\] usb usb1: SerialNumber: ehci_hcd \[ 4.755000\] usb usb1:
configuration \#1 chosen from 1 choice \[ 4.761000\] hub 1-0:1.0: USB
hub found \[ 4.767000\] hub 1-0:1.0: 2 ports detected \[ 4.785000\]
ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver \[ 4.791000\]
ohci-brcm ohci-brcm.0: Broadcom STB OHCI \[ 4.797000\] ohci-brcm
ohci-brcm.0: new USB bus registered, assigned bus number 2 \[ 4.804000\]
ohci-brcm ohci-brcm.0: irq 35, io mem 0x10780400 \[ 4.882000\] usb usb2:
New USB device found, idVendor=1d6b, idProduct=0001 \[ 4.888000\] usb
usb2: New USB device strings: Mfr=3, Product=2, SerialNumber=1 \[
4.896000\] usb usb2: Product: Broadcom STB OHCI \[ 4.901000\] usb usb2:
Manufacturer: Linux 2.6.31-1.0 ohci_hcd \[ 4.906000\] usb usb2:
SerialNumber: ohci_hcd \[ 4.920000\] usb usb2: configuration \#1 chosen
from 1 choice \[ 4.929000\] hub 2-0:1.0: USB hub found \[ 4.934000\] hub
2-0:1.0: 2 ports detected 000004.938398:USBHP \] USB Input Num : 2 USB
Hub Level : 1 \[ 4.950000\] Initializing USB Mass Storage driver... \[
4.960000\] usbcore: registered new interface driver usb-storage \[
4.966000\] USB Mass Storage support registered. 000004.975818:RootInit\]
\[system(insmod /mnt/lg/res/lgres/usbabs.ko), pid : 379\]
000005.017546:RootInit\] \[system(insmod /mnt/lg/res/lgres/wl.ko), pid :
382\] \[ 5.087000\] usb 1-2: new high speed USB device using ehci-brcm
and address 2 \[ 5.216000\] usb 1-2: New USB device found,
idVendor=0424, idProduct=2512 \[ 5.222000\] usb 1-2: New USB device
strings: Mfr=0, Product=0, SerialNumber=0 \[ 5.233000\] usb 1-2:
configuration \#1 chosen from 1 choice \[ 5.241000\] hub 1-2:1.0: USB
hub found \[ 5.246000\] hub 1-2:1.0: 2 ports detected
000008.481658:tUiMain \] <GFXOSD> DisableVirtualOSD(0) \[ 8.824000\] wl:
module license 'Proprietary' taints kernel. \[ 8.830000\] Disabling lock
debugging due to kernel taint \[ 8.875000\] usbcore: registered new
interface driver dbus_usbdev 000008.895646:RootInit\] \[system(ifconfig
eth0 up), pid : 389\] 000008.901501:RootInit\] \[system(ifconfig lo
127.0.0.1 netmask 255.0.0.0), pid : 391\] 000008.924945:RootInit\]
networkmanager is invoked\!\! 000008.940930:RootInit\] network manager
ret = 8195 000008.942252:SSU_Main\] \[gCurVerSoftware = 0x03041301\]
000008.942345:SSU_Main\] ota id ; ...HE_DTV_GP2B_AFAAABAA
000009.141316:RootInit\] network manager ret = 0
000009.141941:RootInit\] API_NM_RegisterEventAll() = 0
000009.142311:RootInit\] MAIN PostInit Done\! 000009.143453:RootInit\]
MAIN_Root() Task Exit 000009.148405:tImageCa\]

```
UI_MAIN_ImagePreLoadingTask start.........
```
000009.148560:tImageCa\] _MAIN_InitMtxLockB.........

000009.225568:RootInit\] findSymByAddr(838cb0) takes 82 ms Now task is
exiting(MAIN_Root) OSA_DeleteTask(taskId = 22) called, tId = 22
_OSA_cleanup_handle. clean thread (22:RootInit)

```
  11:42, 7 December 2010 (MSK)11:42, 7 December 2010 (MSK)11:42, 7 December 2010 (MSK)11:42, 7 December 2010 (MSK)11:42, 7 December 2010 (MSK)~| DirectFB 1.2.7 |11:42, 7 December 2010 (MSK)11:42, 7 December 2010 (MSK)11:42, 7 December 2010 (MSK)11:42, 7 December 2010 (MSK)11:42, 7 December 2010 (MSK)~
       (c) 2001-2008  The world wide DirectFB Open Source Community
       (c) 2000-2004  Convergence (integrated media) GmbH
     ----------------------------------------------------------------
```
(\*) DirectFB/Core: Single Application Core. (2009-12-04 08:57) (\*)
DirectFB/Graphics: LG GPUDDI(DEVMEM) 0.1 (LG Electronics Inc.) (\*)
DirectFB/Core/WM: Default 0.3 (directfb.org) (\*) Direct/Interface:
Loaded 'FT2' implementation of 'IDirectFBFont'. 000013.571157:n1_018 \]
<GPU> layer4, GPU_LAYER_CONFIG_WIDTH(x:0,w:1280)
000013.571300:n1_018 \] <GPU> layer4,
GPU_LAYER_CONFIG_HEIGHT(y:0,h:720) 000022.842462:tUiMain \]
\[_MAIN_MfsPrintEventId\] msg=c1008, param\[0\]=2, param\[1\]=48,
param\[2\]=0, param\[3\]=19005440 000031.338802:tImageCa\] 1) input
list: ѕа 2.5MB

000041.181774:tImageCa\] 2) emf list: ѕа 5.3MB

000057.567319:tImageCa\] 3) guide: ѕа 0.9MB

000069.634473:tImageCa\] 4) home menu: ѕа 2.5MB

000072.939433:tImageCa\] 5) emf pnp: ѕа0.4MB

Now task is exiting(UI_MAIN_ImagePreLoadingTask)
OSA_DeleteTask(taskId = 63) called, tId = 63 _OSA_cleanup_handle.
clean thread (63:tImageCa) o 01 NG00x