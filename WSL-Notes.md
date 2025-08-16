# Share FS across Distributions
Put the following in ~/.profile (well technically my .bash_profile).
```
if [[ -n "${WSL_DISTRO_NAME}" ]]; then
   if [[ -d "/mnt/wsl/${WSL_DISTRO_NAME}" ]]; then
      ls "/mnt/wsl/${WSL_DISTRO_NAME}"
   else 
      mkdir "/mnt/wsl/${WSL_DISTRO_NAME}"
      # note the terminating / on the directory name below!
      wsl.exe -d ${WSL_DISTRO_NAME} -u root mount --bind / "/mnt/wsl/${WSL_DISTRO_NAME}/"
   fi
fi
```
---
# Upgrade WSL Ubuntu to 24.04
Upgrading your Ubuntu distribution on Windows Subsystem for Linux (WSL) to version 24.04 can be done either via an in-place upgrade or a fresh installation. 
Below are the steps for both methods.

## In-Place Upgrade

This method upgrades your existing Ubuntu instance while retaining files and configurations.

#### Step 1: Backup Your Current Instance

Before upgrading, create a backup to avoid data loss:
```
wsl --export Ubuntu-22.04 C:\backups\Ubuntu_22_04.tar
```
#### Step 2: Update Current System

Open your WSL instance:
```
wsl -d Ubuntu
```
Update and upgrade packages:
```
sudo apt update && sudo apt upgrade -y
```
#### Step 3: Enable Release Upgrades

Edit the release-upgrades configuration file:
```
sudo nano /etc/update-manager/release-upgrades
```
Change ***Prompt=never*** to ***Prompt=lts***, then save and exit.

#### Step 4: Upgrade to 24.04

Run the following commands sequentially:

Upgrade to the next intermediate release (if needed):
```
sudo do-release-upgrade
```
Upgrade to Ubuntu 24.04:
```
sudo do-release-upgrade -d
```
#### Step 5: Restart WSL

Terminate and restart the instance:
```
wsl --terminate Ubuntu
wsl -d Ubuntu
```
Verify the upgrade:
```
lsb_release -a
```

## Fresh Installation

This method installs a clean version of Ubuntu 24.04.

#### Step 1: Install from Microsoft Store

Open the Microsoft Store.

Search for ***"Ubuntu 24.04 LTS"*** and click Get.

Launch the new instance and configure it.

#### Step 2: Migrate Data

Copy files from your old instance using tar or manually transfer them.

Best Practices

Always back up your data before upgrading.

Use the in-place upgrade if you need to retain configurations; otherwise, opt for a fresh installation for a clean slate.

Ensure WSL is updated by running:
```
wsl --update
```
By following these steps, you can successfully upgrade your WSL Ubuntu to version 24.04!
---
## USB Storage on WSL2
[USB-Storage-on-WSL2](https://github.com/jovton/USB-Storage-on-WSL2)
[wsl2-mount-disk](https://learn.microsoft.com/en-us/windows/wsl/wsl2-mount-disk)

## Install WSL2
https://docs.microsoft.com/en-us/windows/wsl/install-win10#step-4---download-the-linux-kernel-update-package

```cmd
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
# Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -NoRestart
wsl --set-default-version 2
# Convert Ubuntu on WSL 1 to WSL 2
wsl.exe --set-version Ubuntu 2
```
https://docs.microsoft.com/en-us/windows/wsl/wsl-config#set-wsl-launch-settings
https://medium.com/@gulfsteve/hacking-with-wsl2-ede3e649e08d
https://github.com/shayne/wsl2-hacks

## WSL2 Distribution Upgrade
```bash
sudo apt update && sudo apt upgrade
# restart Ubuntu
sudo do-release-upgrade
```

## SSH  
```bash
# Copy pub key
ssh-copy-id -i ~/.ssh/other_key.pub user@remote-host
# OR
cat ~/.ssh/id_rsa.pub | ssh user@hostname 'cat >> .ssh/authorized_keys'
# Agent
eval $(ssh-agent -s)
ssh-add — < ~/.ssh/other_key
```
---

## PowerShell 

```bash
# Update the list of packages
sudo apt-get update
# Install pre-requisite packages.
sudo apt-get install -y wget apt-transport-https software-properties-common
# Download the Microsoft repository GPG keys
wget -q "https://packages.microsoft.com/config/ubuntu/$(lsb_release -rs)/packages-microsoft-prod.deb"
# Register the Microsoft repository GPG keys
sudo dpkg -i packages-microsoft-prod.deb
# Update the list of packages after we added packages.microsoft.com
sudo apt-get update
# Install PowerShell
sudo apt-get install -y powershell
# Start PowerShell
pwsh
```
## Powershell Remote Session

```bash
sudo vim /etc/ssh/sshd_config
sudo echo 'Subsystem powershell /usr/bin/pwsh -sshs -NoLogo -NoProfile' >> /etc/ssh/sshd_config
'Subsystem powershell /usr/bin/pwsh -sshs -NoLogo -NoProfile' | sudo tee -a /etc/ssh/sshd_config
echo 'Subsystem powershell /usr/bin/pwsh -sshs -NoLogo -NoProfile' | sudo tee -a /etc/ssh/sshd_config
sudo vim /etc/ssh/sshd_config
sudo service sshd restart
```
## Automatically Configuring WSL

[Windows Command Line Tools For Developers](https://blogs.msdn.microsoft.com/commandline/)

[Automatically Configuring WSL](https://blogs.msdn.microsoft.com/commandline/2018/02/07/automatically-configuring-wsl/)

[The Windows Subsystem for Linux Guide](http://wsl-guide.org/en/latest/)
***
## Server Install
[install-on-server](https://docs.microsoft.com/en-us/windows/wsl/install-on-server)

[wsl-install-manual](https://docs.microsoft.com/en-us/windows/wsl/install-manual)

[Forum on Install Location](https://github.com/Microsoft/WSL/issues/449)

[Interesting Windows Setup Scripts](https://github.com/zloeber/WindowsSetupScripts/tree/master/Scripts)

[AutoMount VHDX](https://www.mysysadmintips.com/windows/clients/408-automatically-attach-virtual-hard-disk-vhd-on-system-startup)

```
select vdisk file="D:\Distros\Ubuntu.18.4.vhdx"
attach vdisk
assign mount="C:\Distros\Ubuntu.18.04"
```
## Enable Feature
Open PowerShell as Administrator and run:
```posh
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
```
***
## Updating Packages in WSL
Because WSL uses a standard Ubuntu installation, upgrading your packages should look very familiar:
```bash
$ sudo apt-get update
$ sudo apt-get upgrade
```
## Updating the Ubuntu OS
You can aso upgrade to the latest version of Ubuntu with the following command (caution, this will take quite some time)!:
```bash
$ sudo -S apt-mark hold procps strace sudo
$ sudo -S env RELEASE_UPGRADER_NO_SCREEN=1 do-release-upgrade
```
***
## Common Gotchas
#### VIM Arrow Keys Don’t Work
You may notice that by default, VIM’s arrow keys don’t work on your computer. To fix this, add the following to your _~/.vimrc_:
```bash
$ cat ~/.vimrc
set term=builtin_ansi
```
#### Sudo ‘Unable to Resolve Host’ Warning
You may notice that every time you run sudo something, your system complains that it cannot resolve it’s own hostname, but then continues on anyway. To fix this annoyance, you need to add your system’s hostname to /etc/hosts:
```bash
$ cat /etc/hosts
127.0.0.1 localhost
127.0.0.1 nova
```
Connecting to the Linux subsystem via SSH
In order to be able to ssh into your Linux subsystem instance follow the steps
```bash
sudo apt-get remove openssh-server
sudo apt-get install openssh-server
sudo nano /etc/ssh/sshd_config and disallow root login by setting PermitRootLogin no
```
Then add a line beneath it that says: _AllowUsers yourusername_ and make sure _PasswordAuthentication_ is set to **yes** if you want to login using a password.
Disable privilege separation by adding/modifying : _UsePrivilegeSeparation_ **no**
```bash
sudo service ssh --full-restart
```

## CONEMU workaround for vim, both local and remote

Make sure ctrl+v isn't bound to paste in conemu
use ctrl+shift+v or something.

**In *.bashrc*:**
```bash
if [ -d /mnt/c/Windows ] || [ $LC_WINDOWS10 ]; then
  export WINDOWS10=0
fi
if [ $WINDOWS10 ]; then
  export LC_WINDOWS10=$WINDOWS10
fi
```
**In local *.vimrc*:**
```bash
let windows10=$WINDOWS10
if windows10 == '0'
  set t_ku=(ctrl+v , UP arrow)
  set t_kd=(ctrl+v , DOWN arrow)
  set t_kr=(ctrl+v , RIGHT arrow)
  set t_kl=(ctrl+v , LEFT arrow)
endif
```
In vim, this will appear as **"set t_ku=^[[A"** or something like that.
With both the bashrc and vimrc changes in place, local and remote vim both have working arrow keys, 
without breaking arrow keys in non-windows10 shells.

**Ubuntu_Login**
```
%windir%\system32\bash.exe -c "sudo /bin/login -p -f UserName" -cur_console:p:/mnt
```
**Ubuntu_NoLogin**
```
"%windir%\system32\bash.exe --login -i" -cur_console:p:/mnt
```
***
## Disable beep on bash 

1. To disable beep of the bash you need to uncomment/add ```set bell-style none``` in your **/etc/inputrc** file.

1. To disable beep of programs like vim (I've tested only with that) you need to create - if it's not already there - a .bash_profile and add ```setterm -blength 0```

1. To disable beep specifically in vim, add ```set visualbell``` to your _.vimrc_ file. 
***
## Installation Locations


**Pre 1709**
```dos
%localappdata%\Lxss
``` 
(e.g., _C:\Users\<username>\AppData\Local\Lxss_ )

**From 1709**
```dos
%localappdata%\Packages
``` 
(e.g. _C:\Users\<username>\AppData\Local\Packages_ )

**For the Ubuntu on Windows app the location is:**
```dos
C:\Users\%USERNAME%\AppData\Local\Packages\CanonicalGroupLimited.UbuntuonWindows_79rhkp1fndgsc\LocalState\rootfs\
```
**Convenience Link**
```DOS
mklink /D C:\rootfs C:\Users\root\AppData\Local\Packages\CanonicalGroupLimited.Ubuntu18.04onWindows_79rhkp1fndgsc\LocalState\rootfs
```
***

## Management

**From 1709**
```dos
PS C:\> wslconfig.exe /l
Performs administrative operations on Windows Subsystem for Linux

Usage:
    /l, /list [/all] - Lists registered distributions.
        /all - Optionally list all distributions, including distributions that
               are currently being installed or uninstalled.
    /s, /setdefault <DistributionName> - Sets the specified distribution as the default.
    /u, /unregister <DistributionName> - Unregisters a distribution.
```

**Pre 1709**
```
PS c:\> lxrun
Warning: lxrun.exe is only used to configure the legacy Windows Subsystem for Linux distribution.
Distributions can be installed by visiting the Windows Store:
https://aka.ms/wslstore

Usage:
    /install - Installs the subsystem
        Optional arguments:
            /y - Do not prompt user to accept or create a subsystem user
    /uninstall - Uninstalls the subsystem
        Optional arguments:
            /full - Perform a full uninstall
            /y - Do not prompt user to confirm
    /setdefaultuser - Sets the default subsystem user. If the user account does not exist it will be created.
        Optional arguments:
            username - Supply the username
            /y - If username is supplied, do not prompt to create a password
```
***

## Move Profiles 

**Compress**
```
tar --exclude=/home/user/folder -czvf user.tar.gz /home/user/
tar -czvf user.tar.gz /home/user/
tar -czvf root.tar.gz /root/
```
**Decompress**
```
tar -xhzvf user.tar.gz -C /
tar -xhzvf root.tar.gz -C /
```
***
## CONEMU

**With Login**
```
%windir%\system32\bash.exe -c "sudo /bin/login -p -f username"  -cur_console:pm:/mnt
```
**Without Login**
```
%windir%\system32\bash.exe --login -i -cur_console:pm:/mnt
```
***
# Configuration

## wslconfig.exe
```
Performs administrative operations on Windows Subsystem for Linux

Usage:
    /l, /list [/all] - Lists registered distributions.
        /all - Optionally list all distributions, including distributions that
               are currently being installed or uninstalled.
    /s, /setdefault <DistributionName> - Sets the specified distribution as the default.
    /u, /unregister <DistributionName> - Unregisters a distribution.
```
## ubuntu.exe
```
Launches or configures a linux distribution.

Usage:
    <no args>
      - Launches the distro's default behavior. By default, this launches your default shell.

    run <command line>
      - Run the given command line in that distro, using the default configuration.
      - Everything after `run ` is passed to the linux LaunchProcess call.

    config [setting [value]]
      - Configure certain settings for this distro.
      - Settings are any of the following (by default)
        - `--default-user <username>`: Set the default user for this distro to <username>

    clean
      - Uninstalls the distro. The appx remains on your machine. This can be
        useful for "factory resetting" your instance. This removes the linux
        filesystem from the disk, but not the app from your PC, so you don't
        need to redownload the entire tar.gz again.

    help
      - Print this usage message.
```
### Switch Default user to root ###
```
C:\> ubuntu config --default-user root
```
***

**Change Directory Colors**
```bash
LS_COLORS=$LS_COLORS:'ow=31:tw=31:' ; export LS_COLORS
```
[Configuring LSCOLORS](http://www.bigsoft.co.uk/blog/index.php/2008/04/11/configuring-ls_colors)
***
## Adding a name server to the auto-generated /etc/resolv.conf

At times it is useful to share your internet connection via ICS (e.g. while tethering and using an RPI at the same time).  Unfortunately WSL does not import the "sharing" interface in /etc/resolv.conf making it difficult to resolve internal addresses (e.g. raspberrypi.mshome.net).  Assuming your internal "sharing" address is the default "192.168.137.1", run this little SED command to correct the issue.

### WSL2
```bash
sudo sed -i '/# g/a nameserver 192.168.137.1' /etc/resolv.conf
sudo sed -i '/# g/a search abs.domain.net fgh.domain.net mshome.net' /etc/resolv.conf
```

```bash
sudo sed -i '/#/a nameserver 192.168.137.1' /etc/resolv.conf
```
Find the line with the "#" sign and "add" something immediately after. Substitution in place.

While at it, add another domain to the search line:

```bash
sudo sed -i '/^search/ s/$/ mshome.net/' /etc/resolv.conf
``` 
***
## Mount Drives

### How to mount a disk in WSL 2
Once Windows 10 preview build 20211 is installed, you can use the wsl --mount command to mount a disk in WSL 2.

To mount a drive, you should first open a PowerShell command prompt with Administrative privileges and run the following command to get a list of available drives.
```
wmic diskdrive list brief
# OR
Get-CimInstance Win32_diskdrive | select Caption,DeviceID,BytesPerSector,InterfaceType,Size | Format-Table -AutoSize
```
If a disk has a single partition, you can mount it using the command:
```
wsl --mount [DiskPath]
wsl --mount \\.\PHYSICALDRIVE0
```
Otherwise, if you wish to mount a particular partition, you would use the commands:
```
wsl --mount [DiskPath] --partition [PartitionNumber]
wsl --mount \\.\PHYSICALDRIVE0 --partition 1
```
Finally, to unmount a disk from WSL 2, you would use the following commands:
```
wsl --unmount [Diskpath]
wsl --unmount \\.\PHYSICALDRIVE0
```
By default, wsl --mount will attempt to mount the partition using ext4. To specify a different filesystem, you can use the following command:
```
wsl --mount [Diskpath] -p [PartitionNumber] -t [filesystem_type]
wsl --mount \\.\PHYSICALDRIVE0 -p 1 -t vfat
```

To mount a non-fixed H drive:
```bash
sudo mkdir /mnt/h
sudo mount -t drvfs h: /mnt/h
```
To Mount a network share:
```bash
sudo mount -t drvfs '\\server\share' /mnt/share
```
Volumes mounted on empty NTFS folders
If your system has any volumes that do not have drive letters but are instead mounted on an empty NTFS folder, you are now able to mount those as well. WSL only automounts volumes with drive letters, so up to this change volumes mounted on a directory could not be accessed.

To now mount such a volume in WSL, simply use the path to its mount point:
```bash
$ sudo mount -t drvfs 'C:\mountpoint' /mnt/myvolume
```
Note that the path you specify must be a mount point; you cannot use an arbitrary directory as the root of a drvfs instance. If you wish to accomplish this, you can already do so using bind mounts.

[WSL Mount](https://blogs.msdn.microsoft.com/wsl/2017/04/18/file-system-improvements-to-the-windows-subsystem-for-linux/)
***
## NMAP
```
alias nmap='"/mnt/c/Program Files (x86)/Nmap/nmap.exe"'
```
[How-Tos](https://docs.microsoft.com/en-us/windows/wsl/connect-usb)