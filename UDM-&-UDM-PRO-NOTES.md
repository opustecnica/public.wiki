### Address Firewall Logs Missing "DROP" and "ACCEPT" Tags

For reasons that I frankly don't understand, while both **UDM** and **UDMP** have the capability to log any firewall action, none of the generated logs include `"tagging"` that allow to discriminate **DROP** vs **ALLOW** packets and even more importantly which rule/flow generated the log.
Lack of tagging makes any meaningful firewall configuration quite difficult if not impossible. What follows is my solution.  Not perfect, but it enables me to perform appropriate debugging.  The solution encompasses two scripts `ipt-enable-logs.sh` and `ipt-enable-logs-launch.sh`.  Respectively the performer and the caller. 

My preference is to store these two scripts in a writable area of the **UDM/UDMP**: `/mnt/data/scripts/`.  The caller script requires execution every time a firewall change is performed.  I am looking for a _"hook"_ in order to call the script automatically every time the iptables are modified.  For convenience purposes, the launcher should be called at boot time in order to make log reporting useful.  To achieve this I suggest heading to [boostchicken](https://github.com/boostchicken/udm-utilities/blob/master/on-boot-script/README.md).  Following the _on-boot-script_ installation, I suggest creating a symbolic link like `ln -s /mnt/data/scripts/ipt-enable-logs-launch.sh /mnt/data/on_boot.d/30-ipt-enable-logs-launch.sh`.  One more note, when executed interactively, a summary of the implemented changes is displayed to STDIO.

**/mnt/data/scripts/ipt-enable-logs.sh**

```bash
#!/bin/bash

# [TODO] Convert this script to use #!/bin/sh (ash) to avoid interaction with unifi-os container.
# [NOTE] Standard environment has the iptables utilities, but bash is only available in the unifi-os container.
# [NOTE] Bash has a a cleaner way to deal with arrays.
# [NOTE] Need to find a hook to run this script not only at startup but every time time the firewall is modified.

# Collect existing iptables configuration into an array.
IPTABLES=()
while IFS= read -r line; do
    IPTABLES+=( "$line" )
done < <( ssh -q -o StrictHostKeyChecking=no root@127.0.1.1 'iptables-save' )

# Clear existing ipt-save if it exists.
FILE=/data/ipt-save
if test -f "$FILE"; then
  rm -f $FILE
fi

for i in ${!IPTABLES[@]}; do
  x=$((i + 1))
  if [[ ${IPTABLES[$i]} =~ LOG$ ]]
    then
      ACTION=`echo "${IPTABLES[$x]}" | sed -E "s/.*-j\s(.*)$/\1/"`
      if [[ $ACTION =~ ^RETURN$ ]]; then ACTION='ACCEPT'; fi
      echo -e "${IPTABLES[$i]}" | sed -E "s/^-A\sUBIOS_(\S+)\s.*-j LOG$/& --log-prefix \"[${ACTION}_\1] \"/" >> $FILE
      # echo lines that are affected by the changes to STDOUT
      echo "${i} ${IPTABLES[$i]}" | sed -E "s/^\w+\s-A\sUBIOS_(\S+)\s.*-j LOG$/& --log-prefix \"[${ACTION}_\1] \"/"
      echo "${x} ${IPTABLES[$x]}"
    else
      echo -e "${IPTABLES[$i]}" >> $FILE
  fi
done
```
**/mnt/data/scripts/ipt-enable-logs-launch.sh**

```bash
#!/bin/sh

# Copy the file to a location usable by the unifi-os container.
SCRIPT=/mnt/data/unifi-os/ipt-enable-logs.sh
if test -f "$SCRIPT"
  then
    echo -e "SCRIPT exists at destination."
  else
    echo -e "SCRIPT doesn't exists at destination."
    cp /mnt/data/scripts/ipt-enable-logs.sh $SCRIPT
fi

podman exec -it unifi-os /bin/bash /data/ipt-enable-logs.sh && iptables-restore -c < /mnt/data/unifi-os/ipt-save
```
---

## Handle DNS filters after the change of UI

The **enablement** of DNS filters has now been moved to the **Network** section.  Specifically under the column **CONTENT FILTER**.  Unfortunately we have lost the capability to add exceptions and can only select the type of filter.  With a little of CLI we can not only compensate, but improve! :-)

The scripts that control the __personalization__ of the filters can be fount at:
```bash
# ls -last /usr/share/ubios-udapi-server/utm/bin/
total 9
     0 drwxr-xr-x    2 root     root           125 Dec  3 08:03 .
     0 drwxr-xr-x    3 root     root            49 Dec  3 07:54 ..
     1 -rwxr--r--    1 root     root           555 Dec  3 07:54 ubios-dns-filter-blacklist.sh
     6 -rwxr--r--    1 root     root          6634 Dec  3 07:54 ubios-dns-filter-category.sh
     1 -rwxr--r--    1 root     root           805 Dec  3 07:54 ubios-dns-filter-whitelist.sh
```
The configuration files controlled by these filters can be found at:
```bash
# ls -last /run/dnsfilter/
total 20
     0 drwxr-xr-x   29 root     root          2520 Jan  6 08:51 ..
     4 -rw-r--r--    1 root     root           667 Jan  6 08:41 dns-192.168.1.1-white.list
     0 drwxr-xr-x    2 root     root           160 Jan  6 08:41 .
     4 -rw-r--r--    1 root     root             6 Dec 18 17:06 dns-192.168.1.1.pid
     0 -rw-r--r--    1 root     root             0 Dec 18 17:06 dns-192.168.1.1-black.list
     4 -rw-r--r--    1 root     root           194 Dec 18 17:06 dns-192.168.1.1-conf.conf
     4 -rw-r--r--    1 root     root            27 Dec 18 17:06 dns-192.168.1.1-resolv.conf
     4 -rw-r--r--    1 root     root            19 Dec 18 17:06 dnsfilter
``` 
To add a domain exception to the white list:
```bash
/usr/share/ubios-udapi-server/utm/bin/ubios-dns-filter-whitelist.sh add youtu.be 192.168.1.1
# Note that this exception is applied to the 192.168.1.0/24 LAN with 192.168.1.1 gateway
# To apply the exception to any segment, simply omit the third parameter to make the configuration "GLOBAL":
/usr/share/ubios-udapi-server/utm/bin/ubios-dns-filter-whitelist.sh add youtu.be 
``` 
## Wireguard Install

### Requirements
1. [wireguard-kmod](https://github.com/tusc/wireguard-kmod)
2. [on-boot-script](https://github.com/boostchicken-dev/udm-utilities/tree/master/on-boot-script)

### Installation
1. Follow installation instructions for on-boot-script
2. Follow installation instructions for wireguard-kmod
3. Configure Wireguard
```bash
# generate a private/public key pair
cd /etc/wireguard
mkdir server_keys
wg genkey | tee privatekey | wg pubkey > publickey
# view keys
cat publickey
cat privatekey
# create wg0.conf
cp /etc/wireguard/wg0.conf.sample /etc/wireguard/wg0.conf
vim /etc/wireguard/wg0.conf
# modify as needed - replace <private key>
```
4. Verify on-boot-script is enabled
```bash
# enter the unifi-os shell:
unifi-os shell
# check udm-boot status with:
systemctl status udm-boot
# if not enabled, run:
systemctl enable udm-boot
# verify output:
systemctl status udm-boot.service
exit
```
5. Automate wg0 interface up
```bash
echo "wg-quick up wg0" >> /mnt/data/on_boot.d/xx-setup_wireguard.sh
```
