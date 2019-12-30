

# Downloads

Always the most current version of LGMOD:
<http://openlgtv.org.ru/forum/viewtopic.php?f=8&t=266>

# How to install

First of all make sure [Debug mode
connection](Debug_mode_connection "wikilink") and [Bootloader
connection](Bootloader_connection "wikilink") are enabled. Putting Debug
mode to EVENT is recommended.
Extract all downloaded LGMOD_S7 files into a LG_DTV folder on a FAT32
formatted USB drive.
Plug the drive on the TV.
Connect PC to the serial console and launch your terminal (e.g.
[Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/)). It's
recommened to enable logging.
On the terminal press F9 (Enable debug messages) and then F10 (Enter
Debug mode). You will get a Debug prompt like

    :debugMain $

Now type:

    :debugMain $ call debug_os_shell+0xb0

You will see shell prompt:

    /mnt/lg/lginit #

or

    /lgsw #

Now you have to run the installation script:

    sh /mnt/usb1/Drive1/LG_DTV/install.sh install

The *install* parameter tells the script to do backups and install
LGMOD_S7. For other parameters see the included changelog.txt file.
During the script execution you will see some messages like:

    Output directory: /mnt/usb1/Drive1/LG_DTV
    flash_eraseall $Revision: 1.22 $

    NOTE: BACKUP ...
    Backup: mtd3_rootfs ...
    Backup: mtd4_lginit ...
    ...

and, if everything goes right, at the end:

    FLASH DONE! SUCCESS! You can restart TV now.
    You could copy and save all messages above.
    Proper nvram backup is created after restart (remote control).

Because the TV is in the Debug mode it's possible to see some strage
messages, like
000253.441964:TIMER_E \] Firing EV Timer 81921, Exp=242.221,
Real=253.441, Jit=11220
000253.452092:TIMER_E \] Firing CB Timer(PQ_CheckDimmingPeriodic ) 65,
Exp=242.163, Real=253.441, Jit=11278
These are normal because the TV responds to all running components, and
do not interfere with the running script.
After installation power off the TV by the remote control. LGMOD_S7 is
now installed.

## Connect

By default (fresh install) LGMOD requires a DHCP-assigned IP address in
your home network. Watch your DHCP server and notice any new client.
This will be the IP address of your TV.
Open that address in your browser. Default user/password are **admin /
lgadmin**.Now you can configure LGMOD_S7.