Broadcom platform based LG TV models are announced as 'WIFI Ready'.

That means you can plug LG AN-WF100 adapter to one of the (mostly two)
USB ports for Wifi connection instead of builtin Ethernet RJ-45 socket
for NetCast services access and network firmware upgrades.

'''WARNING: LG makes confusion with 'Wireless Ready' information -
that's different thing than 'WIFI Ready'.

''' 'Wireless Ready' longer name is 'Wireless AV Link Ready', which is
the different socket named 'Wireless Control' to plug adapter for LG
AN-WL100W Wireless Media Kit.

'''This Wireless Media Kit is used to transmit wireless HDMI signal and
has nothing to do with WIFI or other wireless networking.

There are many Saturn 7 based models announced as 'Wireless Ready' but
none of the known S7 (2010 or 2011) models support any WIFI dongles at
all.

WIFI dongles are supported by Broadcom based TV models only (the ones
that have Ethernet socket and support NetCast/SmartApps).

LG official AN-WF100 adapter has BCM4323 chip with VendorID: 0x043E and
ProductID: 0x3001.

Here's the possible list of alternatives using the same chip, which
might work (probably not all of them have been tested yet):

`   AmTRAN WU260-AM`
`   Arcadyan WN8522B`
`   Arcadyan WN8522B 1`
`   Arcadyan WN8522B 3`
`   Arcadyan WN8522B 4`
`   AzureWave AW-NU231`
`   Belkin F6D6050`
`   Belkin F7D4101`
`   Belkin F9L1101`
`   CyberTAN WU260-A1-AM`
`   LG AN-WF100`
`   LG WN8522D1`
`   LG WN8522D2`
`   Linksys AE2500`
`   Netgear WNDA3100v2`
`   Panasonic DY-WL10`
`   Roku HD XR Wireless Module`
`   Sony WU600-TS`
`   Toshiba WLM-10UB1`
`   Wistron NeWeb DNUB-B1`

Some of them are used with TVs of other vendors in simmilar way - to
access other networking services.

Other WIFI dongles (based on different chips) are not supported at all.
Maybe with alternative firmwares there will be support for more dongles
and on other platforms also (Saturn 6 and 7) in the longer future but
nothing has been done for that, yet.

'''Security Warning: when dongle is connected to TV but not configured,
TV tries to connect to any open WIFI network in range. The problem
remains even with latest firmwares for SmartTV models.