Here is how :

1\. Connexion 2. What to backup 3. extraction

1\. Connexion See [connect to tv](connect_to_tv "wikilink").

2\. what to backup 2.1 how many MTD partiction to backup, enter "ls
/dev/mtd\*" and you'll get all the MTD partition (flash partitions). i.e
on my firmware (50pk250, version 3.14) there are 21 partition from
/dev/mtd0 to /dev/mtd20

3\. extraction 3.1 plug usb key into usb port (better test it before on
TV with some mp3 ot jpg), this should be mounted on /mnt/usb1/Drive1 3.2
copy each mtd partition to usb key, that is for each mtd partition have
a command like : "cat /dev/mtd0 \> /mnt/usb1/Drive1/0_bbminfo".
0_bbminfo is the name of the file that will be created on usb key. So
if you have 21 mtd partition like me, you'll have to issue : cat
/dev/mtd0 \> /mnt/usb1/Drive1/0_bbminfo cat /dev/mtd1 \>
/mnt/usb1/Drive1/1_boot cat /dev/mtd2 \> /mnt/usb1/Drive1/2_mtdinfo
cat /dev/mtd3 \> /mnt/usb1/Drive1/3_rootfs cat /dev/mtd4 \>
/mnt/usb1/Drive1/4_model cat /dev/mtd5 \> /mnt/usb1/Drive1/5_emanual
cat /dev/mtd6 \> /mnt/usb1/Drive1/6_ezcal cat /dev/mtd7 \>
/mnt/usb1/Drive1/7_kernel cat /dev/mtd8 \> /mnt/usb1/Drive1/8_lgapp
cat /dev/mtd9 \> /mnt/usb1/Drive1/9_lgres cat /dev/mtd10 \>
/mnt/usb1/Drive1/10_lgfont cat /dev/mtd11 \>
/mnt/usb1/Drive1/11_kernel cat /dev/mtd12 \> /mnt/usb1/Drive1/12_lgapp
cat /dev/mtd13 \> /mnt/usb1/Drive1/13_lgres cat /dev/mtd14 \>
/mnt/usb1/Drive1/14_lgfont cat /dev/mtd15 \> /mnt/usb1/Drive1/15_cert
cat /dev/mtd16 \> /mnt/usb1/Drive1/16_authcxt cat /dev/mtd17 \>
/mnt/usb1/Drive1/17_recdb cat /dev/mtd18 \> /mnt/usb1/Drive1/18_system
cat /dev/mtd19 \> /mnt/usb1/Drive1/19_user cat /dev/mtd20 \>
/mnt/usb1/Drive1/20_reserved 3.3 wait for all this to finish.... 3.4
unmount your usb key with command "umount /dev/sda1" 3.5 copy the files
0_bbminfo to 20_reserved on your PC =\> this is the backup of your
firmware

If you own a TV from the series 42/50PJ2\*\*, 42/50PJ3\*\*,42/50PJ5\*\*,
42/50PJ6\*\*, 50/60PK2\*\*,50PK3\*\*, 50/60PK5\*\*, 50PK7\*\* I would
like to get a copy of it as I own a 50pk250 EU with firmware 3.14 and
would like to compare with yours.

//Lyricist Arno.