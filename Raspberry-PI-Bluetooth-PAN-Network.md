Install a few required packages:

`$ sudo apt-get -y install bridge-utils bluez python-dbus python-gobject`

Download these two indispensable python scripts.

* [blueagent5.py by Douglas6](https://github.com/opustecnica/public/blob/master/raspberrypi/PAN/blueagent5.py) 
* [bt-pan.py by fgtk](https://github.com/opustecnica/public/blob/master/raspberrypi/PAN/bt-pan.py)

Copy the 2 files to their final destination:

```
$ cp ./blueagent5.py ./bt-pan.py /usr/local/bin/
$ chmod 755 /usr/local/bin/*.py
```

Let's create a couple of convenient symlinks just for convenience:

```
$ sudo ln -s /usr/local/bin/blueagent5.py /usr/local/bin/blueagent5
$ sudo ln -s /usr/local/bin/bt-pan.py /usr/local/bin/bt-pan
```
Now, we need a bridge. Add the following to the end of ***/etc/network/interfaces***

```
auto pan0
iface pan0 inet manual 
    bridge_ports none
    bridge_stp off
```

In order to make sure the services start at boot, we will now create 3 systemd services.

***/etc/systemd/system/blueagent5.service***
```
[Unit]
Description=BlueAgent5 service
After=bluetooth.service
Requires=bluetooth.service
 
[Service]
ExecStart=/usr/local/bin/blueagent5 --pin 1234 
 
[Install]
WantedBy=multi-user.target
```

Enable the service:

`$ sudo systemctl enable blueagent5`

***/etc/systemd/system/bt-pan.service***
```
[Unit]
Description=bt-pan service
After=bluetooth.service
Requires=bluetooth.service
 
[Service]
ExecStart=/usr/local/bin/bt-pan server pan0
 
[Install]
WantedBy=multi-user.target
```

Enable the service:

`$ sudo systemctl enable bt-pan`

This last service needs to start absolutely last.  First thing we need to do is to create a new custom target

***/etc/systemd/system/custom.target***
```
[Unit]
Description=Custom Target
Requires=multi-user.target
After=multi-user.target
AllowIsolate=yes
```
Make your new target default

`$ sudo systemctl list-units --type target --all`

Should show you the complete list of available targets, with your ***custom.target*** being inactive

`$ sudo systemctl isolate custom.target`

Will switch your current target to your custom.target. Good time to see if it's working and debug.

`$ sudo ln -sf /etc/systemd/system/custom.target /etc/systemd/system/default.target`

Will switch your custom target to the default.

Finally, create a new file containing the last few bits necessary to bring up the BT interface and join the previously created bridge: 

***/usr/local/bin/pan-network.sh***
```
#!/bin/sh -e
# BlooeTooth PAN Setup
/sbin/modprobe bnep
/bin/hciconfig hci0 lm master,accept
/sbin/ip link set pan0 up
/bin/hciconfig hci0 sspmode 0
# end BlueTooth
```

***/etc/systemd/system/pan-network.service***
```
[Unit]
Description=pan-network service
After=multi-user.target
 
[Service]
Type=simple
ExecStart=/usr/local/bin/pan-network.sh 
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=propanel
User=root
Group=root

[Install]
WantedBy=custom.target
```

Enable the service:

`$ sudo systemctl enable pan-network`

Edit ***/etc/sysctl.conf*** and uncomment ***forwarding***
```
# Uncomment the next line to enable packet forwarding for IPv6
#  Enabling this option disables Stateless Address Autoconfiguration
#  based on Router Advertisements for this host
net.ipv6.conf.all.forwarding=1
```

If you want to change the bluetooth device name permanently, you have to create a file called ***/etc/machine-info*** which should have the following content:
```
PRETTY_HOSTNAME=device-name
```
Then issue "***service bluetooth restart***" after that