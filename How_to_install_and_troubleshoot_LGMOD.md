This information is extracted from numerous sources, primarily
<http://www.lg-hack.info> and <http://openlgtv.org.ru> but doesnt see to
be in a single place so I have taken the liberty of compiling it to a
central location

You need a USB Flash Drive and a USB to Network adapter supported by the
drivers as detailed at <http://www.lg-hack.info/cgi-bin/sn_forumr.cgi>?

fid=2679\&cid=2675\&tid=2854\&pg=1\&sc=20\&x=0

On a fat32 formatted USB flash drive

If you dont have DHCP for your network or want a static IP then create a
file called network Its content should be IPAddress SubnetMask
DefaultGateway (ie 192.168.1.10 255.255.255.0 192.168.1.254) (Note to
change back to DHCP delete TWO files from the flash drive, network and
network_used)

Create the following directories LG_DTV cdrom nfs smb upnp

Copy the LGMOD%version%.epk to the LG_DTV directory (download from
.......)

Connect a USB hub to the USB port on the TV with the USB stick inserted
and if you have one a USB to Network Adapter

If the TV does not auto load the firmware update menu press menu,
highlight (but dont select Options) press FAV on the remote control 9
times and follow the

on screen instructions to apply the epk file.

If you do not get network connectivity follow these steps:

```
   Connect the serial port on a PC to the serial port on the TV using a standard null modem cable (as used for Cisco routers etc)
   Configure the terminal emulator on your PC to 9600 baud, 8 data bits, no parity, 1 stop bit, no flow control
   Initiate the connection
   type d to enter debug mode (you may need to enter this multiple times until a menu scrolls through)
   type sh to enter the shell
   type ifconfig to display the network config, this should show the network device and IP address if present as an entry for eth0
```
If there is not a network adapter shown as eth0 then type dmesg, this
should show whether the device was detected and hopefully give further
clues as to why

its not working. In the output from DMESG you should see the USB port on
the TV detected, then the USB hub, then the usb to network adapater and
flash drive

If eth0 is shown without an IP address from DHCP or with the static one
specified in the file called network then it is likely that the problem
is a driver

issue between the included driver and the hardware, you have 2 options:

1\) try different hardware for the USB to Network adapter

```
    or
```
2\) try updating the driver using these steps staying in the cmd shell
above type lsusb which will list the USB devices and IDs If your device
is an ASIX AX88718 (lsmod shows this as ID 0B95:1780) then there seem to
be some issues with the driver currently included with LSMOD

(If your device is ASIX AX88718 based but not identified as such by
lsmod and not detected with a name in DMSEG then you could try using the
SROM Programming

Tool from ASIX to reprogramme the Vendor and Product ID to match the
generic ASIX ones - there is no guarantee that this will work however
you can

reprogramme it back again so should be safe to try)

To update the driver included in LSMOD requires you to be able to unpack
and repack LSMOD or maybe copy the new file over - instructions to
follow as I work

them out