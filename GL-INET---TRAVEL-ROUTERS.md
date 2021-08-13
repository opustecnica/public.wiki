## GL-MT1300 - Beryl - 

* [First Time Setup](https://docs.gl-inet.com/en/3/setup/gl-mt1300/first-time_setup/)
* [UCI](https://openwrt.org/docs/guide-user/base-system/uci)
* config files in /etc/config

#### Add Function to Side Button

* Investigate which GPIOs are available on your platform `cat /sys/kernel/debug/gpio`
* Inspect the content of the script handling the side button `cat /etc/rc.button/BTN_0`
* Add the following function to `/usr/bin/switchaction`
```sh
toggle_wifi(){
        local action=$1
        if [ "$action" = "OFF" ];then
                  uci set wireless.@wifi-iface[0].disabled=1 # 5
                  uci set wireless.@wifi-iface[1].disabled=1 # 2.4
                  uci set wireless.@wifi-iface[2].disabled=1 # 5 Guest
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
                        "wifi")
                                toggle_wifi ON
                        ;;
#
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

## OpenWRT

* Check current WiFi configuration `cat /etc/config/wireless`
* [Buttons Configuration](https://openwrt.org/docs/guide-user/hardware/hardware.button)
* [UCI](https://openwrt.org/docs/guide-user/base-system/uci)

