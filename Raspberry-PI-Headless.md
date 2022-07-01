## XRDP not working on RPI4 Headless
Edit ```/etc/X11/xrdp/xorg.conf```
```
# Find:
	Option "DRMDevice" "/dev/dri/renderD128"
# Change to:
	#Option "DRMDevice" "/dev/dri/renderD128"
	Option "DRMDevice" ""
```
```
sudo sed -i -e 's/\(Option *"DRMDevice"\)/#\1/' /etc/X11/xrdp/xorg.conf
```
## Set First Time Password for new images

1. Write img to an SD card using [Etcher](https://www.balena.io/etcher/).
2. Create a file named user ```userconf``` (or userconf.txt) containing the following:
```
pi:$6$c70VpvPsVNCG0YR5$l5vWWLsLko9Kj65gcQ8qvMkuOoRkEagI90qi3F/Y7rm8eNYZHW8CY6BOIKwMH7a3YYzZYL90zf304cAHLFaZE0
```
3. Place ```userconf``` (or userconf.txt) plus an empty file named ```ssh``` (or ssh.txt) in the BOOT (FAT32) partition of the SD card.
4. Insert the SD card in the Raspberry Pi and it should boot with access to user 'pi' (password : raspberry) via SSH.

## Setting up Pi Zero OTG

[libComposite](https://jon.sprig.gs/blog/post/2243)
[Serial Gadget](https://learn.adafruit.com/turning-your-raspberry-pi-zero-into-a-usb-gadget/serial-gadget)

Once Raspbian is flashed, open up the boot partition (in Windows Explorer, Finder etc) and add to the bottom of the **config.txt** file **dtoverlay=dwc2** on a new line, then save the file.

Finally, open up the **cmdline.txt**. **Be careful with this file, it is very picky with its formatting!** Each parameter is separated by a single space (it does not use newlines). Insert **modules-load=dwc2,g_ether** after **rootwait**

```bash
dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait
```
Example
```bash
dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait modules-load=dwc2,g_ether quiet init=/usr/lib/raspi-config/init_resize.sh
```


## Headless Raspberry Pi setup with WiFi

Once in a while you want to setup a new Raspberry Pi without the need to connect it to a display, keyboard or Ethernet cable. The Raspberry Pi 3 and the recently introduced Raspberry Pi Zero W have an on-board WiFi chip. This means it can run and connect to the internet without having an Ethernet cable connected to it.

```bash
$ cd /Volumes/boot
```
### Enable ssh
By default, a clean Raspbian image will have ssh disabled. You would need to boot the system, connect a keyboard and display to the Pi and enable ssh. This step will enable ssh at first boot.

In the boot drive, create a file called ssh. Just an empty file with exactly that name.
```bash
$ touch ssh
```
This will enable ssh when you Pi boots.

### Connect wifi
To make the Pi connect to your Wifi access point at first boot, store the wifi connection details on the Pi’s boot drive.
```bash
$ vim wpa_supplicant.conf
```
Paste the following content in the wpa_supplicant.conf file, adjust it with your wifi details and save it with ctrl + x. Make sure you pick the configuration that matches your Raspbian version.

### For Raspbian Jessie:
```bash
network={
    ssid="YOUR_SSID"
    psk="YOUR_WIFI_PASSWORD"
    key_mgmt=WPA-PSK
}
```
### For Raspbian Stretch and later:
```bash
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
network={
    ssid="YOUR_SSID"
    psk="YOUR_WIFI_PASSWORD"
    key_mgmt=WPA-PSK
}
```

This will use DHCP to obtain an IP address.

First boot and connect with ssh over wifi
The SD card is now ready to boot. Disconnect the SD card from your computer and put it in the Pi.

Connect a power source to the Pi and the boot sequence should begin. If all went well, after about 30 seconds the Pi should be fully booted and connected to your wifi network.

Use a terminal to connect to it over ssh:
```bash
$ ssh pi@raspberrypi.local
```
The default password for the pi-user on a clean Raspbian install is raspberry.

### Finishing up
You should be able to connect to the Pi over ssh. Run **sudo raspi-config** on the Pi to update the packages and configure everything.

### Hostname or IP?
If you would like to connect by providing an IP instead of the hostname (maybe because you’re about to change the hostname), use ping to figure out the IP that has been assigned to the Pi and use that when connecting over ssh.
```bash
$ ping raspberrypi.local
PING raspberrypi.local (10.0.1.68): 56 data bytes
In this case, the IP of the Pi is 10.0.1.68.
```
***
[CLI Rasp-Connect](https://github.com/brut0s/Rasp-Connect)
[Recover Password](https://forums.raspberrypi.com/viewtopic.php?t=319398)
