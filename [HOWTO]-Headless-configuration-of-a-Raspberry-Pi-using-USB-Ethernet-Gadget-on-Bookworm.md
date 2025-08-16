[[HOWTO] Headless configuration of a Raspberry Pi using USB Ethernet Gadget on Bookworm](https://forums.raspberrypi.com/viewtopic.php?t=376578#p2252557)
[Thu Sep 12, 2024 4:51 pm](https://forums.raspberrypi.com/viewtopic.php?p=2252557&sid=20666244b13d9a47c4f5a9425d18c102#p2252557)

A method to get a headless configuration of a Raspberry Pi using USB Ethernet Gadget on Bookworm

Summary
This method should allow you to write a fresh Raspberry Pi OS Bookworm image, edit some files on the ‘bootfs’ FAT32 volume, boot the Raspberry Pi using a USB cable connected to a PC (Windows, Linux or MacOS), and have a USB Ethernet connection to the Raspberry Pi to connect using SSH.

This method is very similar to others I’ve seen, but has some advantages:
Doesn’t require other access, such as local console, SSH over Ethernet, or over Wi-Fi, to edit files, or make changes.
Uses the native Network-Manager system to manage the connection.
Supports DHCP, and if not available, falls back to a Link-Local address.
Supports IPv6.
Supports mDNS (hostname works).
Questions, feedback and suggestions for improvement are welcome.

## Notes
Edit ‘config.txt’ and add ___“dtoverlay=dwc2”___. I added it to the “[ALL]” section at the end. It should look something like this:

```bash
[all]
dtoverlay=dwc2
```
Edit ‘cmdline.txt’ and add ___“modules-load=dwc2,g_ether”___ to the single line, after "rootwait", and before "quiet". It should look something like 
```
[snip] rootwait modules-load=dwc2,g_ether quiet [snip]
```
Edit ___‘firstrun.sh’___ and add the following text to the file immediately above the line ___"rm -f /boot/firstrun.sh"___:

# Remove the rule setting gadget devices to be unmanagend
```bash
cp /usr/lib/udev/rules.d/85-nm-unmanaged.rules /etc/udev/rules.d/85-nm-unmanaged.rules
sed 's/^[^#]*gadget/#\ &/' -i /etc/udev/rules.d/85-nm-unmanaged.rules

# Create a NetworkManager connection file that tries DHCP first
CONNFILE1=/etc/NetworkManager/system-connections/usb0-dhcp.nmconnection
UUID1=$(uuid -v4)
cat <<- EOF >${CONNFILE1}
	[connection]
	id=usb0-dhcp
	uuid=${UUID1}
	type=ethernet
	interface-name=usb0
	autoconnect-priority=100
	autoconnect-retries=2
	[ethernet]
	[ipv4]
	dhcp-timeout=3
	method=auto
	[ipv6]
	addr-gen-mode=default
	method=auto
	[proxy]
	EOF

# Create a NetworkManager connection file that assigns a Link-Local address if DHCP fails
CONNFILE2=/etc/NetworkManager/system-connections/usb0-ll.nmconnection
UUID2=$(uuid -v4)
cat <<- EOF >${CONNFILE2}
	[connection]
	id=usb0-ll
	uuid=${UUID2}
	type=ethernet
	interface-name=usb0
	autoconnect-priority=50
	[ethernet]
	[ipv4]
	method=link-local
	[ipv6]
	addr-gen-mode=default
	method=auto
	[proxy]
	EOF

# NetworkManager will ignore nmconnection files with incorrect permissions so change them here
chmod 600 ${CONNFILE1}
chmod 600 ${CONNFILE2}
```
```
pi@raspberrypi:~ $ nmcli connection show
NAME       UUID                                  TYPE      DEVICE
lo         82fb1681-3a2b-4360-8354-4552515850f4  loopback  lo
usb0-ll    ce0de487-20b6-4c5d-9b03-c5cc371d752e  ethernet  usb0
usb0-dhcp  2503e7c1-8272-41d5-8fc3-12bab49e0e4c  ethernet  --
pi@raspberrypi:~ $ ip address
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: usb0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether xx:xx:xx:xx:xx:xx brd ff:ff:ff:ff:ff:ff
    inet 169.254.143.52/16 brd 169.254.255.255 scope link noprefixroute usb0
       valid_lft forever preferred_lft forever
    inet6 fe80::2e41:2a92:aca1:69e8/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
3: wlan0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc pfifo_fast state DOWN group default qlen 1000
    link/ether yy:yy:yy:yy:yy:yy brd ff:ff:ff:ff:ff:ff
```
The MAC address of the usb0 device will change on every boot
This may cause problems with DHCP allocation when you are rebooting often. On my Windows 11 network sharing DHCP server I am getting a DHCP lease time of 604800 seconds, which is one week. It's possible to statically set the MAC addresses so that they persist over reboots to avoid this issue. I've slightly modified a single liner found [here](https://forums.raspberrypi.com/viewtopic.php?t=171791) to write the last allocated MAC addresses to the relevant config file:
```
echo 'options g_ether host_addr='$(dmesg | awk '/: HOST MAC/{print $NF}' | tail -1)' dev_addr='$(dmesg | awk '/: MAC/{print $NF}' | tail -1) | sudo tee /etc/modprobe.d/g_ether.conf
```
```
pi@raspberrypi:~ $ echo $((0x`hexdump -C /proc/device-tree/chosen/power/max_current | head -1 | awk '{print $4$5}'`))mA
```
