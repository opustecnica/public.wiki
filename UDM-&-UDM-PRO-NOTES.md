### Address Firewall Logs Missing "DROP" and "ACCEPT" Tags

For reasons that I frankly don't understand, while both **UDM** and **UDMP** have the capability to log any firewall action, none of the generated logs include `"tagging"` that allow to discriminate **DROP** vs **ALLOW** packets and even more importantly which rule/flow generated the log.
Lack of tagging makes any meaningful firewall configuration quite difficult if not impossible. What follows is my solution.  Not perfect, but it enables me to perform appropriate debugging.  The solution encompasses two scripts `ipt-enable-logs-launch.sh` and `ipt-enable-logs-launch.sh`.  Respectively the performer and the caller. 

My preference is to store these two scripts in a writable area of the **UDM/UDMP**: `/mnt/data/scripts/`.  The caller script require execution every time a firewall change is performed.  I am looking for a _"hook"_ in order to call the script automatically every time the iptables are modified.  For convenience purposes, the launcher should be called at boot time in order to make log reporting useful.  To achieve this I suggest heading to [boostchicken](https://github.com/boostchicken/udm-utilities/blob/master/on-boot-script/README.md).  Following the _on-boot-script_ installation, I suggest creating a symbolic link like `ln -s /mnt/data/scripts/ipt-enable-logs-launch.sh /mnt/data/on_boot.d/30-ipt-enable-logs-launch.sh`.  One more note, when executed interactively, a summary of the implemented changes is displayed to STDIO.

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