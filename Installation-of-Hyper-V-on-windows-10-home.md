## Installation of Hyper-V on windows 10 home

Create a file, anywhere, using a text editor and copy the following into that file:

```cmd
 pushd "%~dp0"
 dir /b %SystemRoot%\servicing\Packages\*Hyper-V*.mum >hv.txt
 for /f %%i in ('findstr /i . hyper-v.txt 2^>nul') do dism /online /norestart /add-package:"%SystemRoot%\servicing\Packages\%%i"
 del hv.txt
 Dism /online /enable-feature /featurename:Microsoft-Hyper-V -All /LimitAccess /ALL
 pause
```

Now save that as hv.bat from your text editor. 

The desktop or download folder are good destinations for which to save and easily located for the next step.

After exiting the editor, open file manager and right mouse click the file and choose run as administrator.

-----

If the Hyper-V PowerShell module is really the only thing that you want to install, then you can do so easily enough. Just open an administrative PowerShell window and enter this command:

Enable-WindowsOptionalFeature -Online -FeatureName  Microsoft-Hyper-V-Management-PowerShell
While that command will certainly get the job done, I would actually recommend using a slightly different command:
Enable-WindowsOptionalFeature -Online -FeatureName  Microsoft-Hyper-V-Tools-All
Like the previous command, this one installs the Hyper-V PowerShell module. What makes this command different from the other command, however, is that it also installs the Hyper-V Manager. The Hyper-V Manager is the GUI tool that is used to manage Hyper-V VMs. You can connect the Hyper-V Manager to a remote Hyper-V host and manage that host and its VMs through the GUI tool without having to delve into PowerShell (unless you just want to).

Keep in mind that this technique does not actually install Hyper-V onto your machine. It only installs the Hyper-V Manager and the Hyper-V PowerShell Module.

If you decide that you want to install the full-blown Hyper-V service, then that can also be accomplished by using PowerShell. Here is the command:

Enable-WindowsOptionalFeature -Online -FeatureName  Microsoft-Hyper-V-All

-----


Once complete it will reboot your machine and you can turn on Hyper-v from programs and features.
