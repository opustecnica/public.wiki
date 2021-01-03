- [EdgeRouter Add commands to EdgeOS](https://help.ubnt.com/hc/en-us/articles/204976224-EdgeRouter-Add-commands-to-EdgeOS)
- [EdgeRouter L2TP IPsec VPN Server](https://help.ubnt.com/hc/en-us/articles/204950294-EdgeRouter-L2TP-IPsec-VPN-Server)
- [EdgeRouter L2TP IPsec VPN Server using RADIUS](https://help.ubnt.com/hc/en-us/articles/115010359067-EdgeRouter-L2TP-IPsec-VPN-Server-using-RADIUS)
- [UniFi managing radius authentication](https://blog.ubnt.com/2016/11/04/managing-radius-authentication-unifi/)
- [UniFi Using VLANs with UniFi Wireless, Routing & Switching Hardware](https://help.ubnt.com/hc/en-us/articles/219654087-UniFi-Using-VLANs-with-UniFi-Wireless-Routing-Switching-Hardware)
- [Intro to Networking - AAA, 802.1X, EAP & RADIUS](https://help.ubnt.com/hc/en-us/articles/115007253447-Intro-to-Networking-AAA-802-1X-EAP-RADIUS)
- [EdgeRouter OpenVPN Server](https://help.ubnt.com/hc/en-us/articles/115015971688-EdgeRouter-OpenVPN-Server)
- [EdgeRouter OpenVPN Server w/ multi-factor authentication (Google Authenticator)](https://community.ubnt.com/t5/EdgeRouter/Secure-OpenVPN-server-setup-with-multi-factor-authentication/td-p/1240405)
- [EdgeRouter OpenVPN Server w/ PAM and OpenVPN IOS Client configuration](https://community.ubnt.com/t5/EdgeRouter/OpenVPN-server-with-PAM-and-OpenVPN-IOS-Client-configuration/m-p/451987/highlight/true#M7933)
- [2 Factor Auth](https://community.ubnt.com/t5/EdgeMAX-Feature-Requests/Google-Authenticator-2-factor-authentication/idi-p/601597#comments)
***

## Install Extra Packages
```bash
#!/bin/bash

packages='iftop iptraf bmon htop ipcalc wakeonlan unzip'

echo -e "Installing and/or updating:  ${packages}\n"
if [ "$1" == "update" ] || [ "$1" == "force" ]; then
  sudo apt-get update
  sudo apt-get install -y ${packages}
else
  for PACKAGE in ${packages}
  do
    if ! type ${PACKAGE} >& /dev/null; then
      if [ -z ${UPDATE} ]; then
        sudo apt-get update
        UPDATE="1"
      fi
      sudo apt-get install -y ${PACKAGE}
    else
      echo "${PACKAGE} is already installed."
    fi
  done
fi

exit 0
```
***
## Convert Configuration File to Configuration Commands
```basb
./ubnt_config2commands.pl <FILE>
```
What's great about this script, is being able to generate a command set from a local config.boot file on any system with perl installed, without having to use the router itself.

**OR**
```basb
cli-shell-api --show-commands --show-cfg1 /dev/null --show-cfg2 /config/config.boot showConfig
```
***
## SSH notes
```bash
ssh adm@router 'mca-ctrl -t dump-cfg > config.txt; cat config.txt' > 20190212_config.json
ssh adm@router '/opt/vyatta/bin/vyatta-op-cmd-wrapper show configuration commands' > EdgeRouter-20180407.conf

```
***

## BCAST-RELAY

* [Forum Post](https://community.ubnt.com/t5/EdgeRouter/Multicast-Sonos-Phorus-amp-Play-Fi-Broadcast-255-255-255-255-lt/td-p/1259616)
* [ubnt-bcast-relay.tgz](https://community.ubnt.com/ubnt/attachments/ubnt/EdgeMAX/67208/1/ubnt-bcast-relay.tgz)
* [ubnt-bcast-relay_ER-X.tgz](https://community.ubnt.com/ubnt/attachments/ubnt/EdgeMAX/67208/2/ubnt-bcast-relay_ER-X.tgz)
* [Distilled Instructions](http://www.cron.dk/edgerouter-and-chromecast/)
* [Britannic GitHub](https://github.com/britannic/ubnt-bcast-relay)
* [udp-broadcast-relay](http://www.joachim-breitner.de/udp-broadcast-relay/)
---
***