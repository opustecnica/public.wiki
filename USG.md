## USG Advanced DNSMASQ Configuration 
```bash
% sudo vi /etc/dnsmasq.d/dnsmasq.static.conf
```
EDIT 
```
address=/microsoft.com/192.168.1.20
address=/ubnt.com/192.168.1.100
address=/myhost.com/192.168.1.110
```
RELOAD DAEMON
```bash 
sudo /etc/init.d/dnsmasq force-reload
```
It works even after usg reprovisioning


---
