Broadcom platform models have builtin Telnet daemon already but it's not
started by default.
For starting it you need BusyBox shell access,
so before you'll read it read carefully the related posts here:
[Basic_RS-232C_connection_setup](Basic_RS-232C_connection_setup "wikilink")
[Debug_mode_connection](Debug_mode_connection "wikilink")

There are only two commands needed to temporarily (working up to next
reboot or start of TV) enable Telnet daemon:

    mount devpts -t devpts /dev/pts
    PATH=/usr/sbin:$PATH /usr/sbin/start_telnetd

Now you should be able to telnet to yours TV using it's IP address via
network, for example via command (IP address is just an example, change
it to yours TV IP address):

    telnet 192.168.0.2

Login: root
without password
... and voila, you have BusyBox shell access via network.

For permanent change to start telnet daemon at TV start you'll need to
modify one of the partitions and include these commands in any script
started at TV boot: [Partition_Editing](Partition_Editing "wikilink")