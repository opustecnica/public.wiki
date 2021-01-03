[All Windows CLI commands](https://www.microsoft.com/en-us/download/confirmation.aspx?id=56846)
---
## Set Power Options
```
powercfg /S GUID

OR

powercfg /setactive GUID

Substitute GUID in the command above with the actual GUID from step 2 above for the power plan you want to choose.

For example:

(Balanced)
powercfg /S 381b4222-f694-41f0-9685-ff5bb260df2e

(High performance)
powercfg /S 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c

(Power saver)
powercfg /S a1841308-3541-4fab-bc81-f71556f20b4a

(Ultimate Performance)
powercfg /S e9a42b02-d5df-448d-aa00-03f14749eb61
```
---
## List all Programs in StartUp
```posh
Get-CimInstance Win32_StartupCommand | Select-Object Name, command, Location, User | Format-Table -AutoSize
```
---
## Temporarily change DNS server
```posh
Get-NetIPInterface
Get-DnsClientServerAddress -InterfaceIndex 12 
Set-DnsClientServerAddress -InterfaceIndex 12 -ServerAddresses ("10.0.0.1","10.0.0.2")
Get-DnsClientServerAddress -InterfaceIndex 12
Set-DnsClientServerAddress -InterfaceIndex 12 -ResetServerAddresses
Get-DnsClientServerAddress -InterfaceIndex 12
```
---
## Install Chocolatey
```posh
Invoke-Expression ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```
#### Install Windows Terminal
```posh
choco install microsoft-windows-terminal
```
---
## SetUp Helpers
* [Win10-Initial-Setup-Script](https://github.com/Disassembler0/Win10-Initial-Setup-Script)
* [Windows-10-Setup-Script](https://github.com/farag2/Windows-10-Setup-Script)