After pressing Ctrl+C while the TV on, we go into the console. In this
case, the picture freezes while the sound remains.

On the button F9 enabled output debug information.

bootlog attached. It not from beginning, because I have no time to press
F9 at time.

When turn on TV and press Ctrl+C power LED starts blinking, loading does
not work, but on the command in the terminal there is no answer.

[LD750 Bootlog](LD750_Bootlog "wikilink")

  - Found CFE sources and binaries on Broadcom site
    <http://www.broadcom.com/support/communications_processors/downloads.php>

<!-- end list -->

  - Documentation is also included in the source package...
    <http://xinu.mscs.mu.edu/wiki/images/3/39/Cfe-broadcom.pdf>

`To enter CFE you need to press Ctrl+C only when powering a device.`
`You should see something like this below:`

`BCM76300010`
`Setting NAND Params`
` `
`CFE starting from ROM`
`Chip specific init`
`TLB init`
`Board init`
`Starting memory configuration `
`Valid memory config = D3128256`
`Disable refresh - set byte lane 8`
`Setting up PLL`
`Setting up memory controller`
`Enable DDR encryption`
`SoooooooooooooooR`
`Preparing to copy code to RAM`
`Prepare for NAND loading`
` `

`Starting code in RAM`
`Booting Secured CFE...`
` `
` `
`BCM97630 B0-SEC-lg8_100126r0  CFE v2.11.10 (CFE core v2.11, BSP_REV 10), Endian Mode: Little`
`Build Date: 2010. 01. 26. (í) 11:36:34 KST (khy2766@nexus)`
`Copyright (C) Broadcom Corporation.`
` `
` `
`*jjc* PROD_REVISION is 0x76300010`
`*jjc* is 7630`
` `
`DDR                        : Bank0:128MB@667MHz | Bank1:256MB@667MHz`
`NAND Boot                  : FlashSize 256MB on CS0, BlkSize 128KB, PgSize 2048B`
`NAND vendor timing         : 98da9015 Toshiba TC58NVG1S3ETA00 SLC  t1(33535233) t2(80000b98)`
`Secure boot                : Enabled`
`Port lock                  : Enabled`
`  `
`doupdatecheck: nothing new and no try_count`
` `
`Timestamp started ... `
`booting ARM...`
`Reading flash0.ofefw.1 to V:0x80000000 from offset 0 len 1048576`
`validating ofe fw_ldt@0x800fffb0 ...`
`parsed fw_ldt@800fffb0 : ws0_sadr=0xc0000 ws0_eadr=0xdffff prodid:BD READER R02`
`parsed fw_ws @800c0000 : vendor: LGH08SAN prodid: LG H08SAN BC7630`
`Reading flash0.ofews.1 to V:0x80100000 from offset 0 len 131072`
`parsed  WS@80100000 :  Vendor:LGH08SAN Prodid:LG H08SAN BC7630`
`updating fw_ws@800c0000 with flash0.ofews.1`
`ws was updated in the fw image succesfully`
`booting ARM...ofefw@0x2fd00000`
`done`
` `
`Elapsed time  263mS (263280 uS)`
` `
` `
`Automatic startup canceled via Ctrl-C`
`CFE> ^C`

in CFE please write a commandline:

CFE\> splash -576p; boot -z -elf flash0.kernel: 'root=/dev/romblock10 ro
rootfstype=squashfs videotype=PAL memcfg=384 OFE_SB=y verbose
console=0,115200n8'

and hit <enter> on pc - your player will start and you will see a fast
rolling screen output from console.

please take a look on page bd560.000space.com