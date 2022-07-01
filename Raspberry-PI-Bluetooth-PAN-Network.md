## Here's how you can setup a bluetooth pan on Raspbian.

[Check for --PIN](https://forums.raspberrypi.com/viewtopic.php?t=195090&sid=d2e1a0d482cd675d1d2db2a86c1780e6&start=25)

1.  Configure ```sspmode 0```, for pin request: ```hciconfig hci0 sspmode 0```

2.  Using ```bt-agent``` as deamon:
```
bt-agent -c NoInputNoOutput -p /root/pins.conf
```
Edit ```/root/pins.conf```, for example: 
```
XX:XX:XX:XX:XX:XX 1234
# Or same PIN for all devices
* 1234
```
---
This approach uses ```systemd/networkd```.

Run:

```
sudo apt-get install bluez-tools

```
Create the following files:

```sudo vim /etc/systemd/network/pan0.netdev```

```
[NetDev]
Name=pan0
Kind=bridge
```
```sudo vim /etc/systemd/network/pan0.network```

```
[Match]
Name=pan0

[Network]
Address=172.20.1.1/24
DHCPServer=yes
```
```sudo vim /etc/systemd/system/bt-agent.service```

```
[Unit]
Description=Bluetooth Auth Agent

[Service]
ExecStart=/usr/bin/bt-agent -c NoInputNoOutput
Type=simple

[Install]
WantedBy=multi-user.target
```
```sudo vim /etc/systemd/system/bt-network.service```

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
Remember to verify bluetooth is enable by running ```rfkill``
If disabled, we can use:
1.  ```rfkill unblock wifi/bluetooth```
2.  ```sudo raspi-config nonint do_wifi_country XX```
3.  ```sudo raspi-config```