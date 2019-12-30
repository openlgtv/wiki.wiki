# How to enable USB Hub in Saturn 7

*Tested and works on: LG 32LD465, Saturn7, firmware version 3.03.11*

## Enable USB hub from "EZ-ADJUST" menu

By default, USB hub is disabled for some LG TV models. For example, TV
32LG465, have a single USB port. If you want to connect more devices
(like flash drive together with usb2net), then you need USB hub.

Follow the steps below to enable it:

1\. Open "EZ-ADJUST" menu

2\. Open "Tool Option2" sub-menu

3\. Find "USB Count" (down) and set value to "2"

4\. Open "EZ-ADJUST" menu

5\. Open "Tool Option5" sub-menu

6\. Find "USB Hub Count" and set value to "1"

Note: Currently, only USB hub ports 1 and 2 are accepted by LG firmware.
If your USB hub have more ports (usually, 4 or more), then you have to
connect flash drive to every port, one by one, until it is recognized
and accepted by media player.

***lprot**: hotplug manager monitors /proc/bus/usband. When usb drive is
plugged, it sends some message to RELEASE (program). RELEASE sets some
flag (somewhere) and decides that /mnt/usb1/Drive1 is populated.*