The LD920 is a Saturn6 based passive 3D TV with CCFL backlight.

Disclaimer: Flashing non-official firmware to your TV could cause damage
or failure of your TV. Do not attempt modifications unless you accept
liability for this.

Special thanks to lprot for the following information.

A full backup of existing V03.00.00 firmware and NVRAM is recommended
before any modifications are attempted. Further information on acheiving
full firmware and NVRAM dumps can be found elsewhere on the wiki.

Newer firmware:

The LD920 ships with firmware V03.00.00, with no updates released by LG
to date.

The latest firmware found to run successfully on this model is V3.70.03,
which can be found on the forum.
[1](http://openlgtv.org.ru/forum/viewtopic.php?f=7&t=60) The new
firmware EPK file should be extracted and placed on a FAT32 formatted
USB drive in a directory named "LG_DTV". Turning on the TV and using
the remote to call the menu, navigating to highlight the "Option" menu
(but not entering this menu) and then pressing "Fav" button on the
remote seven times should cause the expert firmware flash dialog to
appear. select the new firmware and press "OK". The new firwmare will be
flashed and the TV will reboot. Once rebooted, check the version of the
running firmware by pressing "Menu" \> "Setup" \> "Diagnostics". You
should see "Software Version: V03.70.03".

Potential issues with newer firmware:

Once firmware V03.70.03 has been flashed, pressing the "Energy Saving"
button the remote may display a 'green eye check' dialog rather than the
expected "Energy Saving" dialog. This can be corrected by entering debug
mode and executing "call SUMODE_CreateInStopWindow". You will see an
'instop' dialog flash on the TV screen, then the TV will enter standby
mode. Turning the TV back on should exectute the initial TV setup
wizard. The "Energy Saving" button should now work as expected.

Potential issues with LGMOD:

After installation of LGMOD v1.6.9, errors may be visible in the boot
log regarding a missing "httpd.conf" file. This error is due to a
problem with the jffs2 partition mounted at "/mnt/lg/user/lgmod/". The
dev node for this partition should be "/dev/mtd17". This can be
confirmed with the "mount" command:

\# mount |grep user /dev/mtdblock17 on /mnt/lg/user type jffs2 (rw)

If this is the case, then format the partition before rebooting, using
the following commands: \# flash_eraseall -j /dev/mtd17 \# sync \#
reboot

After rebooting, the missing "httpd.conf" errors should be gone and
LGMOD should function correctly.