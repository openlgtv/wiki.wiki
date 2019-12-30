How to modify Saturn 7 firmware

Introduction In this article we assume that you are familiar with the
process of modifying Saturn 6 firmware, so we'll speak for the most part
about differences between Saturn 6 and Saturn 7.

Models LD3xx (except of LD320), LD4xx, LD5xx, LE3xxx, LE53xx and
26LE55xx.

Firmware At first, the debug-mode and the u-boot mode are forbidden in
new firmwares (after 03.02.x). These firmwares are common in 2010yr
models. So while this fact holds true, you have to find an older
firmware which will fit your model, and use it instead. 03.01.08 is a
good pick, you can find one \[LINK\]here. The situation with the new
firmwares might change in the future.

Preparations Also, there is no production-ready solution like
.epk-packed lgmod yet. You have to do the stuff with a good-old RS-232
cable.

Backup When you finish to build your workspace environment, do not
forget to backup your firmware\! The backup process for Saturn 6 is
described in the article \[LINK\], but numbers of your mtd devices and
numbers in the article are not going to match. So you shall pick the
right numbers. You can find them in an output of the command 'mtd' in
debug menu (not in the shell).

Diving in One of the most notable differences is the initialization
process. In Saturn 6, bootstrap process looks like this: U-Boot calls
linux kernel, kernel calls /sbin/init (init is a part of the busybox
tool). /sbin/init reads usual (for linux) configuration files and
executes usual startup scripts, such as /etc/init.d/rcS. So it goes. In
Saturn7, /sbin/init is substituted by custom LG init, which is called
lginit and is stored in mtd 'lginit'. No usual linux startup script is
executed during that process. One of the ways to fix the situation is to
use /sbin/init instead of lginit. This will require some changes. The
second way is to substitute RELEASE app in the 'lgapp' mtd by your own
script which will serve as a proxy (do what you want and start RELEASE
then). But the second way is not tested, so we will speak about the
first one.

Images If you are not willing to spend your time with all these details
and just want to see it working, you can get images with enabled CIFS
and NFS \[LINK\]here. They aren't guaranteed to work, however. Are you
not seeking short paths? Welcome then to the world of bad english and
free firmware.

Lginit Lginit mtd is a squashfs with one file. Unpack this squashfs and
rename or remove this file. Pack new lginit image with squashfs (use
3.1-3.4 version of squash-tools, later versions won't work). Now kernel
can not find lginit during bootstrap and starts /sbin/init - the next in
kernel's list of inits. Flash the new lginit image.

Rootfs Mostly all of the instructions below are related to the
modification of rootfs image. Unpack it, modify, pack it again and flash
it via RS-232.

Fstab With /sbin/init on charge, all of standard linux configs start
working. But they are wrong, that is the problem. Remember your list of
mtd devices with numbers and fix those numbers in /etc/fstab, file which
is responsible for mounting file system on the start. Be care, there are
two kinds of mtds in the list - one for the main partition and one for
reserved partition. The main one is the first one. For example, if you
have lgres on 17 and on 22, then 17 is desired number. For your
convenience, there is an example of /etc/fstab\[LINK\]. It may not work
on your system and is here for example purposes only.

Rc.local Startup scripts are all called from /etc/init.d/rcS. Some
things, like mounting all file systems from /etc/fstab, are called from
/etc/rc.d/rc.sysinit, and almost all other things, like environment
variables setup, are done in /etc/rc.d/rc.local. Add some additional
variables here for RELEASE app, comment out non-needed things,
explicitly allow AUTORUN and do other minor things. You also can enable
any of your custom commands and scripts here. An example of
/etc/rc.d/rc.local\[LINK\]:

Kernel modules Add all modules you needed to the rootfs. For example,
for the CIFS support it is cifs.ko, NFS support are provided by
sunrpc.ko, lockd.ko, nfs.ko. Load NFS modules in the listed order. You
can also compile a new kernel with all the options you needed and flash
it in kernel mtd. Compiled modules for NFSv3 and CIFS support are
here\[LINK\]. To compile custom modules you need a) Saturn 7 toolchain,
b) sources of Saturn 7 kernel, c) linux (other unix) system, native or
virtualized. Link to an archive with the broken kernel but working
toolchain is on [Opensource packages
list](Opensource_packages_list "wikilink") page. Pick up a working
kernel for your model at that page. Export path to toolchain's bin/
directory to your PATH environment. Use config-flash as a basis for your
.config file. 'make' will compile it, mkclean.sh will clean the results
of previous builds. If you encounter strange errors like non-presence of
'ccdv', find those utils somewhere (in u-boot tools directory, for
example) and copy it to the desired place.

That's all, add your script to tie the things together or add other
modification you want and you are done. An example of the shell-script
for auto-mounting: \[LINK\]

Other differences: - Binaries in Saturn 7 original firmware are linked
dynamically, not statically. There is a whole bunch of .so files in
/lib. - The new thing in Saturn 7 is DirectFB system. It is a powerful
thing and can serve as a basis for many interesting modifications. -