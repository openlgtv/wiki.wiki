this comes from xeros:

  - make a copy of 'browser_application.txt' and 'config.xml' and maybe
    'run3556' (browser starting script) to any writable partition (in my
    case it's on /mnt/user) - do it on TV via busybox shell on rs232

<!-- end list -->

  - then unpack a backup of mtd15 (addon) and mtd18 (browser) on PC
    (need to do that on Linux)

<!-- end list -->

  - remove or just change the name of browser_application.txt and
    config.xml on these unpacked partition dumps

<!-- end list -->

  - after removing the files make links to new location by for example
    'ln -sf /mnt/user/browser_application.txt'

<!-- end list -->

  - then pack them with 'mksquashfs' 4.0 (most recent Linux
    distributions have the right version now)

<!-- end list -->

  - put them on pendrive and make 'flash_eraseall /dev/mtd15; cat
    /mnt/usb1/Drive1/mtd15(how did you named it) \> /dev/mtd15'

<!-- end list -->

  - reboot