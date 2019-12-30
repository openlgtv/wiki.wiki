At 23 March 2011 I've started project named OpenLGTV BCM - OpenLGTV for
Broadcom platform based TVs.

It's early stage but already works for at least two people and should
work for all _Broadcom_ based _European_ TV models. From version
0.2.0 and up there's support for _US_ models, too. (DO NOT TRY IT ON
OTHER PLATFORMS OR OTHER ATSC MODELS THAN US)

Be careful trying it as the flashing method is somekind risky\! Before
trying it make backup of yours current firmware first\!

Compared to original rootfs it has included (status at 0.1.0): 1.
Binaries: - second busybox binary ('busybox-1.18.0' + adapted LG
patches) + all it's possible built-in tools which I could compile -
keept LG 'busybox' 1.2.1 + it's tools for safe reason, and second
busybox binary + additional tools as separate binary and links - added
'libevent' and 'libz' to /lib for use by other tools - added 'tmux'
binary - added 'dropbear' ssh server, client, key generator binaries -
added 'haserl' - added 'empty' - added 'file' - added 'lsof' - added
'strace', 'ltrace' and 'ldd' - added 'terminfo' most popular terminal
configs, - added: wireless connection manging tools (taken from real
OpenLGTV): 'iwconfig', 'iwgetid', 'iwlist', 'iwpriv', 'iwspy' - to be
able to setup WLAN network on different WLAN cards (kernel modules
needed) - fixed 'swapon' and 'swapoff' - fixed 'awk' as linking it to
new busybox binary (LG busybox awk tool had problems with some scripts)
2. 'rcS' script: - rewritten 'rcS' script does everything what 'lginit'
does (env variables set, mount partitions and start 'RELEASE') and
more... - keept compatibility of rcS with other 'auto' CFE modes, like
'auto 4' instead of 'auto 2' - extend PATH and LD_LIBRARY_PATH
variables to all used dirs - setup /var dir for logs, etc... - make
initial network configuration based on kernel cmdline options, next try
NetworkManager config (RELEASE menu network setup), could handle dhcp
query - as last resort, when no any network configuration found make
default network configuration: IP: 192.168.100.99, SERVER_IP/GATEWAY:
192.168.100.1, NETMASK: 255.255.255.0 - search for 'passwd', 'shadow',
'dropbear', 'motd' configs in /mnt/user/etc/ dir and link them to /etc/
and /usr/etc/ dirs - if there are no -^- files in /mnt/user/etc/ dir
copy defaults from /etc/\*.org to /mnt/user/etc/ and use them as links
in /etc/ and /usr/etc/ dirs - if there's no 'dropbear' keys dir in
/mnt/user/etc/ the new SSH RSA and DSA keys are beeing generated and
linked to /usr/etc/dropbear/ and /etc/dropbear/ - start 'portmap'
service - start 'telnetd' server - start 'dropbear' ssh server - setup
hostname to 'bcm35xx' - NVRAM dump to /tmp/nvram file - RELEASE erases
the mtd21 (nvram) partition after it reads data from it, so it's hard to
get dump of it with RELEASE running - if there's new btusb.ko driver in
/mnt/user/modules/ then use this driver instead of the one on 'lgres'
partition - copy and use NetCast service configs in /mnt/user/netcast/
dir. - search for custom additional init scripts in /mnt/user/init.d/
dir and if it finds them, execute in ascending order - the custom
additional init files in /mnt/user/init.d/ dir should be named as for
example: 01_first, 02_second, 03_third,... have executable bit set
and get back to console without locking console as RELEASE could not
start then - start 'RELEASE' - after quit from 'RELEASE' the rs232
console gets into shell 3. other functionality - after first start
there's possibility to login via telnet as 'root' without password, but
not ssh yet - at first login change password using 'passwd' utility, the
password will be saved encrypted in /mnt/user/etc/shadow file - after
password change there's possibility to login via both telnet and ssh
using the created password - there's possibility to add more users,
althrough not tested, yet - motd can be changed in /mnt/user/etc/motd -
the dropbear keys are keept /mnt/user/etc/dropbear/ dir, so can be easly
removed and recreated again when needed - the additional custom init
scripts in /mnt/user/init.d/ are started before RELEASE, so can use
fwchange.sh even for RELEASE version which have second start problem or
even start RELEASE in tmux, so debug menu can be accessible via ssh
(already tested and works) - there's possibility to add USB init scripts
in /mnt/user/init.d/ and use additional init scripts from USB
stick/disk, too - 'lgapp' partition (/dev/mtdblock9) can be squashfs
instead of lzo-cramfs-xip, too - loading of additional aliases, commands
to run at telnet/ssh login from /mnt/user/etc/profile if the file exists

Found bugs/issues, still remaining in current version: - does not setup
WLAN network settings at init (RELEASE does it later) and needs testing
network settings where there's WLAN network set as the script might try
to assign WLAN IPs to Ethernet card (I don't have access to supported
WLAN card in TV, so could not test it) - after flashed network update
from LG 'lginit' would be used instead of custom init script, so need to
erase lginit after update to have telnet, ssh and other init scripts
executed at boot.

Installation instruction: 1. Unpack zip file to USB stick (prefered
FAT16 or FAT32 partition to be able get backups and logs from
installation). 2. Safetly disconnect USB stick from PC, connect it to TV
and run the installation script by running command from busybox shell:
/mnt/usb1/Drive1/install.sh 3. Read logs and follow the installation
instruction 3. After successful flash reboot TV using 'reboot' command
4. After successful TV boot connect via telnet as 'root' without
password and set new root password using 'passwd' command. (leaving
telnet enabled without 'root' password set it's asking for troubles in
open networks like LAN, WAN or WLAN) 5. Report success (or failure) in
this thread.

New version: 0.1.0 (first public release) Changelog: 0.0.1: - initial
release, had problems running init rcS script 0.0.1 -\> 0.0.2: - FIX:
checking of /proc/cmdline after mounting /proc filesystem so all the
commands in init rcS script can be executed 0.0.2 -\> 0.0.3: - FIX:
fixed 'tmux' compilation and 'terminfo' dirs - FIX: recompiled
'dropbear' ssh as multi-binary, fixed 'scp' - FIX: after exit from
RELEASE there's running busybox shell on rs232 console - UPDATE: updated
'dropbear' from 0.52 to 0.53.1 - UPDATE: updated 'tmux' from 1.3 to 1.4
- INFO: short image size by 80kB 0.0.3 -\> 0.0.3a: - FIX: fixed
'dropbear' starting command ('-E' parameter not supported by 'dropbear'
compiled without syslog support, thanks DeadMan) 0.0.3a -\> 0.0.4: -
FIX: fixed error messages from creating dirs on not writable /var dir,
now /var/log and /var/run are symlinks to /tmp/log and /tmp/run dirs -
FIX: fixed 'file' depenency on libmagic.so.1 - FIX: fixed /sbin PATH
search with adding environment variables from rcS to /etc/profile - FIX:
fixed 'awk' as linking it to new busybox binary (LG busybox awk tool had
problems with some scripts) - ADD: added 'strace' tool ver. 4.6 (now we
can get strace logs from RELEASE at it's first start (might be useful to
see what it does to USB, too) - this need a script to start straced
RELEASE in /mnt/user/init.d/) - ADD: added 'ltrace' tool compiled from
GIT (2011-03-25) - ADD: added 'libelf.so\*' lib as needed by 'ltrace' -
ADD: added some useful (at least for me) aliases in /etc/profile (vim,
screen, src, unmount (tries to umount all the USB devices from
/mnt/usb1&2/...), reboot (unmounts USB, syncs and reboots)) - ADD: added
check for /mnt/user being writable, just in case of not mounted or
broken partition, it should still start and setup users and passwords in
tmpfs instead - CHANGE: motd is now being regenerated as a copy in /tmp/
with new version number of OpenLGTV BCM if it finds it's 'welcome'
header - CHANGE: rcS script does now some logging at start to both rs232
console and to /var/log/OpenLGTV_BCM.log file (which is cleaned after
reboot) - CHANGE: telnet server is started before dropbear SSH server,
just in case to be able to login if SSH server would be broken and stops
boot process - CHANGE: strip more libs and tools for getting more space
- REMOVE: removed gettext libs/tools as they were not useful as gettext
didn't fit to partition image - REMOVE: removed some unused tools, like
'blkid', 'uuidgen', 'uuidd' - INFO: partition image size grow by 80KB
again compared to 0.0.3a, up to max size of the partition - INFO: I'm
thinking about publishing this project soon, so this is release
candidate for version 0.1.0 0.0.4 -\> 0.0.5 - FIX: fixed /etc/fstab to
properly mount partitions even in different 'auto' modes from CFE (lgapp
mounted from NFS must be in /share/global_platform/bcm35xx share) -
FIX: fixed 'swapon' and 'swapoff' links - busybox released by LG does
not have these tools compiled in (LG bug) - tested, swap on USB hdd
works - ADD: starting from version 0.0.5 there's 'install.sh' script
provided that takes care of flashing procedure and md5 checksum of the
file to flash no need to use the procedure for erasing and flashing,
just run /mnt/usb1/Drive1/install.sh it would used as autoflash script
later after more testing - it should take care about easy upgrades in
the future - ADD: 'ldd' tool - ADD: wireless connection manging tools
(taken from real OpenLGTV): 'iwconfig', 'iwgetid', 'iwlist', 'iwpriv',
'iwspy' - to be able to setup WLAN network on different WLAN cards
(kernel modules needed) - ADD: NVRAM dump to /tmp/nvram file - RELEASE
erases the mtd21 (nvram) partition after it reads data from it, so it's
hard to get dump of it with RELEASE running - ADD: auto mount-binding
/mnt/user/modules/btusb.ko to /mnt/lg/res/lgres/btusb.ko, so if you have
new/modified driver for bluetooth dongle you can just put in
/mnt/user/modules/ and it will be used at start - ADD: copy from
original places and bind-mount browser_application.txt, config.xml,
addon_mgr.bat from /mnt/user/{browser,contents,addon} dirs if the
'addon' and 'browser' partitions are not modifed so the files can be
changed without making modifications to those partitions (if all of
those files are links already they wont be touched) - REMOVE: 'wall',
'badblocks', 'utmpdump', 'logsave', 'mklost+found' tools (none of them
were on original rootfs and are more likely not to be used, they might
come back after we'll make use of 'remain' partition for our tools
storage. 0.0.5 -\> 0.1.0 - CHANGE: /mnt/user/netcast/ dir is used for
browser_addon.txt, config.xml and addon_mgr.bat files instead of
/mnt/user/{addon,browser,contents}/ dirs

Plans for next versions (it's not sorted by priority): - enable USB
devices before executing scripts from /mnt/user/init.d dir (need more
strace & ltrace logs from RELEASE and lgdriver driver code analysis to
be able fully start USB storage before starting RELEASE) - integrate
scripted ability for automated flashing partitions from USB stick/disk
when there are new upgrades ( for both LG firmware updates and OpenLGTV
BCM ) - ^- maybe integrate it for use of TFTP server path, too - try add
virtual USB storage driver from Samygo (not sure if it would work, it
doesn't work on older LG TVs) - started first testing and at current
stage loading 'dummy_hci.ko' driver segfaults, - when virtual USB
driver would work, make NFS and CIFS automounting for multimedia
playback without need of connecting USB stick/disk - use busybox httpd +
builtin web browser to add some web menus via NetCast services, for
example better video player (netcast video player is capable of better
scalling videos), NFS/CIFS mounting option via web menu, some structure
for simplify yahoo widgets integration, integrate LGMod web UI.

Any feedback as comments, bug reports, feature requests are always
welcome.