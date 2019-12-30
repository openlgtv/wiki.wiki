This article is about NSU (Network Software Updates) sniffing for 2010
and 2011 models.

What's needed:

  - PC with any Linux (at least LiveCD - instruction covers
    Ubuntu/Kubuntu LiveCD)
  - Ethernet connection to Internet on PC, connected to the same
    Ethernet Switch as TV is

Instruction:
1\. Boot Linux on PC 2. Start Linux terminal, for example xterm:

```
ALT+F2
xterm
```
3\. Network settings - this step depends if you have DHCP or static
network settings

  - for DHCP, connection should be already set up, check it with
    command:

```
sudo ifconfig
```
output should be simmilar to this:

```
eth0      Link encap:Ethernet  HWaddr 00:11:22:aa:bb:cc  
         inet addr:192.168.0.2  Bcast:10.0.0.255  Mask:255.255.255.0
         inet6 addr: fe80::210:dead:beef:88fb/64 Scope:Link
         UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
         RX packets:1087463 errors:0 dropped:0 overruns:0 frame:0
         TX packets:140239 errors:0 dropped:0 overruns:0 carrier:0
         collisions:0 txqueuelen:1000 
         RX bytes:330796043 (330.7 MB)  TX bytes:39761996 (39.7 MB)
         Interrupt:16
```
```
lo        Link encap:Local Loopback  
         inet addr:127.0.0.1  Mask:255.0.0.0
         inet6 addr: ::1/128 Scope:Host
         UP LOOPBACK RUNNING  MTU:16436  Metric:1
         RX packets:5812 errors:0 dropped:0 overruns:0 frame:0
         TX packets:5812 errors:0 dropped:0 overruns:0 carrier:0
         collisions:0 txqueuelen:0 
         RX bytes:354766 (354.7 KB)  TX bytes:354766 (354.7 KB)
```
if you don't have 'inet addr:' set so run this command:

```
sudo dhclient eth0
```
  - for static IP settings run this command (with yours own networks
    settings, check them first on yours running system):

```
sudo ifconfig eth0 192.168.0.2 netmask 255.255.255.0
sudo route del default
sudo route add default 192.168.0.1
```
in this example 192.168.0.2 is the PC IP address, Network Mask is set
typical for home LAN networks, 192.168.0.1 is router for Internet
connection Now set DNS servers, for example with:

```
echo nameserver 208.67.222.222 | sudo tee /etc/resolv.conf
echo nameserver 208.67.220.220 | sudo tee -a /etc/resolv.conf
```
(these IPs are OpenDNS servers, so should work everywhere) 4. Check if
network works properly, for example with this command:

```
ping openlgtv.org.ru
```
You should get output like this:

```
PING openlgtv.org.ru (80.93.62.127) 56(84) bytes of data.
64 bytes from mars.z8.ru (80.93.62.127): icmp_req=1 ttl=46 time=163 ms
...
```
CTRL+C stops pinging 5. Set network translation (NAT) to Masquerade and
enable IP forwarding, for example:

```
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward
sudo iptables -t nat -s 192.168.0.3 -j MASQUERADE
```
(IP address in example (192.168.0.3) should be yours TV IP address 6.
Now set properly network settings in TV giving yours PC IP address as
gateway address (here it's 192.168.0.2 instead of 192.168.0.1) and test
connection. 7. Install Wireshark (or Tcpdump if you want, but this
article covers Wireshark instruction):

```
sudo sed -i -e 's/^#deb /deb /g' /etc/apt/sources.list
sudo apt-get update
sudo apt-get -y install wireshark
```
8\. Run Wireshark as root and ignore message that this software should
not be run as root or other error messages about missing scripts, etc:

```
sudo wireshark
```
  - choose menu "Edit" -\> "Preferences" -\> "Protocols" -\> "HTTP" -\>
    into "TCP Ports" add ",5100" at the end -\> "OK" button
  - choose "Capture Options" button
  - choose yours network interface (by default it should be eth0)
  - in "Capture Filter" type: "host 192.168.0.3" (replace the IP address
    with yours TV real IP address)
  - choose a file where to save network packet dump with "Browse" button
    -\> "Browse for other folders" -\> "File System" -\> "home" -\>
    "ubuntu" -\> and give it name so you can upload the file as user
    later -\> "OK"
  - "Start" button
  - leave wireshark running this way so it will capture packets

10\. Power off and power on TV and go into Netcast or other Network
service so TV will ask for upgrade (don't accept the upgrade\! the
firmware backup/dump will be needed first) 11. In Wireshark:

  - choose menu "Capture" -\> "Stop"
  - you may now close Wireshark

12\. Upload somewhere the gathered dump file
(/home/ubuntu/yours_named_file) using Firefox to any file upload
services. 13. Give us the link to file for analyse.