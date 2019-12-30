**WORK IN PROGRESS... NOT FINISHED YET\!\!\!**

This article covers editing of read-only squashfs partitions on Linux.
For doing anything posted in this instruction there's need of access to
BusyBox shell in TV as all the commands need to be executed from it,
so before you'll read it read carefully the related posts here:
Basic_RS-232C_connection_setup[1](http://openlgtv.org.ru/wiki/index.php/Basic_RS-232C_connection_setup)
Debug_mode_connection[2](http://openlgtv.org.ru/wiki/index.php/Debug_mode_connection)
At least basic Linux knowledge is needed, too.
The procedure is rather common for all models, althrough it's based on
Broadcom model editing, and some of the platform has specific features,
so really be careful.

**Partitions List**

You can list partitions in TVs NAND Flash by command:

    cat /proc/mtd

You should see something like this:

    dev:    size   erasesize  name
    mtd0: 000c0000 00020000 "boot"
    mtd1: 00040000 00020000 "mtdinfo"
    mtd2: 00040000 00020000 "crc32info"
    mtd3: 00300000 00020000 "rootfs"
    mtd4: 00040000 00020000 "lginit"
    mtd5: 00040000 00020000 "model"
    mtd6: 00080000 00020000 "logo"
    mtd7: 00800000 00020000 "data"
    mtd8: 00300000 00020000 "kernel"
    mtd9: 01000000 00020000 "lgapp"
    mtd10: 01800000 00020000 "lgres"
    mtd11: 01000000 00020000 "lgfont"
    mtd12: 00400000 00020000 "ezcal"
    mtd13: 00800000 00020000 "estream"
    mtd14: 00800000 00020000 "opensrc"
    mtd15: 05000000 00020000 "addon"
    mtd16: 02800000 00020000 "game"
    mtd17: 00300000 00020000 "fladata"
    mtd18: 02000000 00020000 "browser"
    mtd19: 02000000 00020000 "brodata"
    mtd20: 01400000 00020000 "vcsdata"
    mtd21: 00100000 00020000 "nvram"
    mtd22: 00040000 00020000 "idfile"
    mtd23: 00080000 00020000 "cert"
    mtd24: 00180000 00020000 "authcxt"
    mtd25: 00180000 00020000 "user"
    mtd26: 00a00000 00020000 "sdpdata"
    mtd27: 00040000 00020000 "lginit"
    mtd28: 00300000 00020000 "kernel"
    mtd29: 01000000 00020000 "lgapp"
    mtd30: 01800000 00020000 "lgres"
    mtd31: 00800000 00020000 "opensrc"
    mtd32: 05000000 00020000 "addon"
    mtd33: 02000000 00020000 "browser"
    mtd34: 00e00000 00020000 "remain"
    mtd35: 00040000 00020000 "hist"
    mtd36: 00040000 00020000 "env_nvm"
    mtd37: 00040000 00020000 "macadr"
    mtd38: 00400000 00020000 "bbminfo"
    mtd39: 01000000 00020000 "reserved"
    mtd40: 20000000 00020000 "total"

First column lists '/dev/mtdXX' devices (partitions) and last one
assigned names of the partitions.
As you can see there are some partitions named the same twice, these are
backup partitions, which keep last used firmware before latest
upgrade.
The 'total' partition contains all the data from other partitions.
Be sure to not touch these partitions or you could break TV
unrecoverably:

    mtd0: 000c0000 00020000 "boot"
    mtd1: 00040000 00020000 "mtdinfo"
    mtd2: 00040000 00020000 "crc32info"
    mtd38: 00400000 00020000 "bbminfo"
    mtd39: 01000000 00020000 "reserved"

We don't tell you that other partitions are safe for editing, but these
are most critical for hardware device work\!

You can list which of these are squashfs partitions by running this
command:

    mount

You should get result simmilar to this one:

    /dev/root on / type squashfs (ro,relatime)
    /dev/mtdblock4 on /mnt/lg/lginit type squashfs (ro,relatime)
    proc on /proc type proc (rw,relatime)
    tmp on /tmp type ramfs (rw,relatime)
    sysfs on /sys type sysfs (rw,relatime)
    usbfs on /proc/bus/usb type usbfs (rw,relatime)
    bt on /mnt/lg/bt type tmpfs (rw,relatime,size=10240k)
    /dev/mtdblock5 on /mnt/lg/model type squashfs (ro,relatime)
    /dev/mtdblock10 on /mnt/lg/res/lgres type squashfs (ro,relatime)
    /dev/mtdblock12 on /mnt/lg/res/ezcal type squashfs (ro,relatime)
    /dev/mtdblock13 on /mnt/lg/res/estreamer type squashfs (ro,relatime)
    /dev/mtdblock14 on /usr/local type squashfs (ro,relatime)
    tmpfs on /usr/local/etc type tmpfs (rw,relatime,size=1024k)
    /dev/mtdblock15 on /mnt/addon type squashfs (ro,relatime)
    /dev/mtdblock23 on /mnt/lg/ciplus/cert type squashfs (ro,relatime)
    /dev/mtdblock24 on /mnt/lg/ciplus/authcxt type yaffs2 (rw,relatime)
    /dev/mtdblock7 on /mnt/lg/cmn_data type yaffs2 (rw,noatime)
    /dev/mtdblock7 on /mnt/flash/data type yaffs2 (rw,noatime)
    /dev/mtdblock25 on /mnt/user type jffs2 (rw,relatime)
    /dev/mtdblock16 on /mnt/game type squashfs (ro,relatime)
    /dev/mtdblock17 on /mnt/cache/flash type yaffs2 (rw,noatime)
    /dev/mtdblock18 on /mnt/browser type squashfs (ro,relatime)
    /dev/mtdblock19 on /mnt/cache/browser type yaffs2 (rw,noatime)
    /dev/mtdblock19 on /home type yaffs2 (rw,noatime)
    lgapp_xip on /mnt/lg/lgapp type cramfs (ro,relatime)
    /dev/mtdblock11 on /mnt/lg/res/lgfont type squashfs (ro,relatime)

Take a look at partitions mounted as squashfs.
'mtdblockXX' are just different representation of 'mtdXX' devices with
the difference that 'mtdblockXX' are block devices and 'mtdXX' are
character devices. 'mtdblockXX' devices are needed for mounting and only
'mtdXX' devices are used in this article for dump and flash.
**Partition Dump**

For dump partitions you can use the 'cat' command, for example to dump
'addon' partition to first partition of USB stick/disk you'll do:

    cat /dev/mtd15 > /mnt/usb1/Drive1/mtd15_addon

You should see no output after that but just go back to shell after it's
finished.
'/mnt/usb1/Drive1/' is the path where first partition if first USB stick
device connected to USB1 port is mounted in TV.
Next, safely disconnect the USB device from TV using TV remote and
connect it to PC

**Partition Unpacking**

On yours Linux PC you can use
Epk2extract[3](http://openlgtv.org.ru/wiki/index.php/Firmware_unpack_tools),
great universal tool for LG TV firmware extraction by sirius, using
command:

    epk2extract mtd15_addon

You should get a new directory named 'mtd15_addon.unsquashfs' with
unpacked contents of this partition.
Now you can make changes to files on this partition.

**Partition Packing**

At the moment for partition packing you'll need 'mksquashfs' command
from squashfs-tools (**be sure to use version 3.1 for Saturn 6 & 7
devices and 4.0 for Broadcom platform devices\!**),
for example this way:

    mksquashfs mtd15_addon.unsquashfs mtd15_addon_mod.sqf

If you've get no errors, then 'mtd15_addon_mod.sqf' file should
contain all the files from mtd15_addon.unsquashfs directory.
Now, put the file on USB stick, disconnect it from PC and connect it to
TV.

**Partition Flashing**

Now the most fragile part.
This part is based on Broadcom models, and on Saturn 6 & 7 devices there
might be additional things to do to correctly prepare partition to be
flashed to NAND Flash\!
The partition flashing needs two steps:
1\. Partition erasing - it's needed as with trying to flash without
erasing first you'll get ECC errors and corrupted partition\!:

    flash_eraseall /dev/mtd15

Be sure that there's no error after executing this command\!
You should get output simmilar to this:

    Erasing 128 Kibyte @ 0 --  0 % complete."

up to...

    Erasing 128 Kibyte @ 7e0000 -- 98 % complete."

and get back to shell.

2\. Partition flashing:

    cat /mnt/usb1/Drive1/mtd15_addon_mod.sqf > /dev/mtd15

As in previous step, be sure that there's no error message\! </br> After
a while you should get back to the shell without any output from the
command above. </br> That's it\! Now just reboot TV using 'reboot'
command and you should have modified partition contents mounted.