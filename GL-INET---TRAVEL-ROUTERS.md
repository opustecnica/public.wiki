---
## BE3600

__Preserve Data Across Updates__
```cat /etc/sysupgrade.conf```
```bash
## This file contains files and directories that should
## be preserved during an upgrade.

# /etc/example.conf
# /etc/openvpn/
/etc/config/gl_nas/
/root/
```

__Remember the GLI.Net routers do not have scp nor sftp.  CAT the files instead__

```bash
cat ./localfile.txt | ssh root@remote_host "cat > ~/remotefile.txt"
```

___/etc/rc.button/switch___

```bash
#!/bin/sh
. /lib/functions/gl_util.sh

logger -t "gl-switch" "$BUTTON ${ACTION}"

action=off

[ "$ACTION" = "pressed" ] && action=on

[ -e /proc/gl-hw-info/screen -a -z "$SERVICE" ] && {
    /usr/bin/screen_disp_switch $action
}

func=$(uci -q get switch-button.@main[0].func) || {
    logger -t "gl-switch" "no config"
    exit 0
}

[ -x /etc/gl-switch.d/$func.sh ] || {
    logger -t "gl-switch" "/etc/gl-switch.d/$func.sh can't be exec"
    exit 0
}

[ $(ubus call repeater status | jsonfilter -e "@.portal") = true ] && conflict=1
[ $(uci -q get mptun.global.enable) = "1" ] && conflict=1

if [ "$action" = "on" ]; then
    if [ "$func" = "wireguard" ]; then
      [ "$conflict" = "1" ] && exit 0 || mcu_send_message "Turning WG ON" "wireguard"
    elif [ "$func" = "openvpn" ]; then
      [ "$conflict" = "1" ] && exit 0 || mcu_send_message "Turning OVPN ON" "openvpn"
    elif [ "$func" = "tor" ]; then
      [ "$conflict" = "1" ] && exit 0 || mcu_send_message "Turning TOR ON"
    elif [ "$func" = "adguardhome" ]; then
      [ "$conflict" = "1" ] && exit 0
    elif [ "$func" = "wireless" ]; then
      [ "$conflict" = "1" ] && exit 0 || mcu_send_message "Turning WIRELESS ON" "Wireless"
    fi
elif [ "$action" = "off" ]; then
    if [ "$func" = "wireguard" ]; then
      mcu_send_message "Turning WG OFF" "wireguard"
    elif [ "$func" = "openvpn" ]; then
      mcu_send_message "Turning OVPN OFF" "openvpn"
    elif [ "$func" = "tor" ]; then
      mcu_send_message "Turning TOR OFF"
    elif [ "$func" = "wireless" ]; then
      mcu_send_message "Turning WIRELESS OFF" "Wireless"
    fi
fi

flock /var/lock/gl-switch.lock "/etc/gl-switch.d/$func.sh" $action &
```

___/etc/gl-switch.d/wireless.sh___


```bash
#!/bin/sh

. /lib/functions/gl_util.sh

action=$1

if [ "$action" = "on" ];then
        uci set wireless.@wifi-iface[0].disabled=0 # 2.4
        uci set wireless.@wifi-iface[1].disabled=0 # 5
        uci set wireless.@wifi-iface[2].disabled=1 # 2.4 Guest
        uci set wireless.@wifi-iface[3].disabled=1 # mlo
        uci set wireless.@wifi-iface[4].disabled=1 # mlo Guest
        uci set wireless.@wifi-iface[5].disabled=1 # 5 Guest
        uci set wireless.@wifi-iface[6].disabled=1 # mlo
        uci set wireless.@wifi-iface[7].disabled=1 # mlo Guest
        # uci set wireless.@wifi-iface[8].disabled=0 # Repeater
fi

if [ "$action" = "off" ];then
        uci set wireless.@wifi-iface[0].disabled=1 # 2.4
        uci set wireless.@wifi-iface[1].disabled=1 # 5
        uci set wireless.@wifi-iface[2].disabled=1 # 2.4 Guest
        uci set wireless.@wifi-iface[3].disabled=1 # mlo
        uci set wireless.@wifi-iface[4].disabled=1 # mlo Guest
        uci set wireless.@wifi-iface[5].disabled=1 # 5 Guest
        uci set wireless.@wifi-iface[6].disabled=1 # mlo
        uci set wireless.@wifi-iface[7].disabled=1 # mlo Guest
        # uci set wireless.@wifi-iface[8].disabled=0 # Repeater
fi
uci commit wireless
wifi
```
---


## GL-MT1300 - Beryl - 

#### Add Function to Side Button

* Investigate which GPIOs are available on your platform `cat /sys/kernel/debug/gpio`
* Inspect the content of the script handling the side button `cat /etc/rc.button/BTN_0`
* Add the following function to `/usr/bin/switchaction`
```sh
toggle_wifi(){
        local action=$1
        hidden_five=$(uci get wireless.@wifi-iface[0].hidden)
        hidden_two=$(uci get wireless.@wifi-iface[1].hidden)
        uci set wireless.@wifi-iface[2].hidden=${hidden_five} # match ssid status guest 5.0 SSID
        uci set wireless.@wifi-iface[3].hidden=${hidden_two} # match ssid status guest 2.4 SSID
        if [ "$action" = "OFF" ];then
                  uci set wireless.@wifi-iface[0].disabled=1 # 5.0
                  uci set wireless.@wifi-iface[1].disabled=1 # 2.4
                  uci set wireless.@wifi-iface[2].disabled=1 # 5.0 Guest
                  uci set wireless.@wifi-iface[3].disabled=1 # 2.4 Guest
                  # uci set wireless.@wifi-iface[4].disabled=1 # Repeater/WWAN
        else
                  uci set wireless.@wifi-iface[0].disabled=0 # 5
                  uci set wireless.@wifi-iface[1].disabled=0 # 2.4
                  uci set wireless.@wifi-iface[2].disabled=0 # 5 Guest
                  uci set wireless.@wifi-iface[3].disabled=0 # 2.4 Guest
                  # uci set wireless.@wifi-iface[4].disabled=1 # Repeater/WWAN
        fi
        uci commit wireless
        wifi
}
```
* Add WiFi options to the __case__ statement in the __set_function__ function
```sh
# ON Section
                        "wifi")
                                toggle_wifi ON
                        ;;
# OFF Section
                        "wifi")
                                toggle_wifi OFF
                        ;;
```
* Edit the `/etc/config/glconfig` file to include:
```sh
config service 'switch_button'
	option enable '1'
	option function 'wifi'
```
---

## GL-AR750S-Ext - Slate -

[First Time Setup](https://docs.gl-inet.com/en/3/setup/slate/first-time_setup/)
---
## AX1800

__Remember the GLI.Net routers do not have scp nor sftp.  CAT the files instead__

```bash
cat ./localfile.txt | ssh root@remote_host "cat > ~/remotefile.txt"
```

___/etc/rc.button/switch___

```bash
#!/bin/sh
. /lib/functions/gl_util.sh

logger -t "gl-switch" "$BUTTON ${ACTION}"

action=off

[ "$ACTION" = "pressed" ] && action=on

func=$(uci -q get switch-button.@main[0].func) || {
    logger -t "gl-switch" "no config"
    exit 0
}

[ -x /etc/gl-switch.d/$func.sh ] || {
    logger -t "gl-switch" "/etc/gl-switch.d/$func.sh can't be exec"
    exit 0
}

if [ "$action" == "on" ]; then
    if [ "$func" == "wireguard" ]; then
      mcu_send_message "Turning WG ON" "wireguard"
    elif [ "$func" == "openvpn" ]; then
      mcu_send_message "Turning OVPN ON" "openvpn"
    elif [ "$func" == "wireless" ]; then
      mcu_send_message "Turning Wireless ON" "Wireless"
    elif [ "$func" == "tor" ]; then
      mcu_send_message "Turning TOR ON"
    fi
elif [ "$action" == "off" ]; then
    if [ "$func" == "wireguard" ]; then
      mcu_send_message "Turning WG OFF" "wireguard"
    elif [ "$func" == "openvpn" ]; then
      mcu_send_message "Turning OVPN OFF" "openvpn"
    elif [ "$func" == "wireless" ]; then
      mcu_send_message "Turning Wireless OFF" "wireless"
    elif [ "$func" == "tor" ]; then
      mcu_send_message "Turning TOR OFF"
    fi
fi

flock /var/lock/gl-switch.lock "/etc/gl-switch.d/$func.sh" $action &
```

___/etc/gl-switch.d/wireless.sh___


```bash
#!/bin/sh

action=$1

if [ "$action" = "on" ];then
        uci set wireless.@wifi-iface[0].disabled=0 # 5
        uci set wireless.@wifi-iface[1].disabled=0 # 2.4
        uci set wireless.@wifi-iface[2].disabled=1 # 5 Guest
        uci set wireless.@wifi-iface[3].disabled=1 # 2.4 Guest
        # uci set wireless.@wifi-iface[4].disabled=1 # Repeater/WWAN
fi

if [ "$action" = "off" ];then
        uci set wireless.@wifi-iface[0].disabled=1 # 5.0
        uci set wireless.@wifi-iface[1].disabled=1 # 2.4
        uci set wireless.@wifi-iface[2].disabled=1 # 5.0 Guest
        uci set wireless.@wifi-iface[3].disabled=1 # 2.4 Guest
        # uci set wireless.@wifi-iface[4].disabled=1 # Repeater/WWAN
fi
uci commit wireless
wifi
```
---
## OpenWRT

* [Buttons Configuration](https://openwrt.org/docs/guide-user/hardware/hardware.button)
* [UCI](https://openwrt.org/docs/guide-user/base-system/uci)
* [First Time Setup](https://docs.gl-inet.com/en/3/setup/gl-mt1300/first-time_setup/)

#### Notes
```
# Check current WiFi configuration 
cat /etc/config/wireless
# OR
uci show wireless
# OR 
uci show wireless.@wifi-iface[0]
# config files 
ls -las /etc/config
```

## WG not allowing access to services running on server IP
```ip rule del from all fwmark 0x6000/0x60000 lookup 31```
The iptables rule that is injected that sets the mark is in the WG_DDNS chain.
