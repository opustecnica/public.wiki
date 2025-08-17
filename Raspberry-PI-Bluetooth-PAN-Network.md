## Here's how you can setup a bluetooth pan on Raspbian.

This approach uses ```systemd/networkd```.

Run:

```
sudo apt-get install bluez-tools

```
Create the following files:

```
sudo vim /etc/systemd/network/pan0.netdev
```

```
[NetDev]
Name=pan0
Kind=bridge
```
```
sudo vim /etc/systemd/network/pan0.network
```

```
[Match]
Name=pan0

[Network]
# Address=172.20.1.1/24
# DHCPServer=yes
DHCP=yes
LinkLocalAddressing=yes
```

```
sudo vim /etc/systemd/system/bt-agent.service
```

```
[Unit]
Description=Bluetooth Auth Agent

[Service]
ExecStart=/usr/bin/bt-agent -c NoInputNoOutput
Type=simple

[Install]
WantedBy=multi-user.target
```
#### If authentication is desired, alter the above configuration file like this:
```
sudo vim /etc/systemd/system/bt-agent.service
```

```
[Unit]
Description=Bluetooth Auth Agent

[Service]
ExecStart=/usr/bin/bt-agent -c NoInputNoOutput -p /etc/pins.conf
ExecStartPost=/usr/bin/hciconfig hci0 sspmode 0
ExecStartPost=/usr/bin/bt-adapter -s Discoverable 1
Type=simple
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```
Configure ```sspmode 0```, for pin request: ```sudo hciconfig hci0 sspmode 0``` and create a ```pins.conf``` file:

Edit ```sudo vim /etc/pins.conf```: 
```
XX:XX:XX:XX:XX:XX 1234
# Or same PIN for all devices
* 1234
```

```
sudo vim /etc/systemd/system/bt-network.service
```

```
[Unit]
Description=Bluetooth NEP PAN
After=pan0.network

[Service]
ExecStart=/usr/bin/bt-network -s nap pan0
Type=simple

[Install]
WantedBy=multi-user.target
```
Then run

```
sudo systemctl enable systemd-networkd
sudo systemctl enable bt-agent
sudo systemctl enable bt-network
sudo systemctl start systemd-networkd
sudo systemctl start bt-agent
sudo systemctl start bt-network
```
Finally to pair, run:

```
sudo bt-adapter --set Discoverable 1
```
```
sudo bt-adapter
Usage:
  bt-adapter [OPTION…] - a bluetooth adapter manager

Version UNKNOWN

Help Options:
  -h, --help                   Show help options

Application Options:
  -l, --list                   List all available adapters
  -a, --adapter=<name|mac>     Adapter Name or MAC
  -i, --info                   Show adapter info
  -d, --discover               Discover remote devices
  -s, --set                    Set adapter property

Set Options:
  --set <property> <value>
  Where `property` is one of:
     Alias
     Discoverable
     DiscoverableTimeout
     Pairable
     PairableTimeout
     Powered
```
```bash
#!/usr/bin/bash
# ~/SetupBluetooth.sh

apt-get install bluez-tools

# Create the following files:

CONNFILE1=/etc/systemd/network/pan0.netdev
cat <<- EOF >${CONNFILE1}
[NetDev]
Name=pan0
Kind=bridge
EOF

CONNFILE2=/etc/systemd/network/pan0.network
cat <<- EOF >${CONNFILE2}
[Match]
Name=pan0

[Network]
# Address=172.20.1.1/24
# DHCPServer=yes
DHCP=yes
LinkLocalAddressing=yes
EOF

CONFILE3=/etc/systemd/system/bt-agent.service
cat <<- EOF >${CONNFILE3}
[Unit]
Description=Bluetooth Auth Agent

[Service]
ExecStart=/usr/bin/bt-agent -c NoInputNoOutput -p /etc/pins.conf
ExecStartPost=/usr/bin/hciconfig hci0 sspmode 0
ExecStartPost=/usr/bin/bt-adapter -s Discoverable 1
ExecStartPost=/usr/bin/bt-adapter --set DiscoverableTimeout 0
Type=simple
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF

PINFILE1=/etc/pins.conf 
cat <<- EOF >${PINFILE1}
# XX:XX:XX:XX:XX:XX 1234
# Or same PIN for all devices
* 1357
EOF

CONFILE4=/etc/systemd/system/bt-network.service
cat <<- EOF >${CONFILE4}
[Unit]
Description=Bluetooth NEP PAN
After=pan0.network

[Service]
ExecStart=/usr/bin/bt-network -s nap pan0
Type=simple

[Install]
WantedBy=multi-user.target
EOF

# Then run

sudo systemctl enable systemd-networkd
sudo systemctl enable bt-agent
sudo systemctl enable bt-network
sudo systemctl start systemd-networkd
sudo systemctl start bt-agent
sudo systemctl start bt-network

# Finally to pair, run:
bt-adapter --set Discoverable 1
```

Remember to verify bluetooth is enable by running ```rfkill``
If disabled, we can use:
1.  ```rfkill unblock wifi/bluetooth```
2.  ```sudo raspi-config nonint do_wifi_country XX```
3.  ```sudo raspi-config```

# How to remove paired computer
To remove a paired computer from your Raspberry Pi, you can use the remove command in the ___bluetoothctl___ utility. 
Here's how to do it:
1.  Open the terminal on your Raspberry Pi.
2.  Type ___bluetoothctl___ to start the Bluetooth command line interface.
3.  List your paired devices by typing ___devices___. (___sudo bluetoothctl devices___)
4.  Execute the command ___remove <MAC_address>___ to unpair a device. (___sudo bluetoothctl remove <MAC_address>___)
