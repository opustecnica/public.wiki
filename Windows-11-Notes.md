## SKIP OnLine account
When you get to the Microsoft Account screen, hit ```Shift-F10``` to open a command prompt.
If you’re on wireless, use this command: ```netsh wlan disconnect``` ```<Enter>```


## REGISTRY

1. **Make the taskbar icons smaller** (S = 0; M = 1; L = 2)
```posh
Set-ItemProperty -Path HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced -Name TaskBarSi -Type DWord -Value 0
```
2. **Bypass CPU/TPM check**
```posh
Set-ItemProperty -Path HKLM:\SYSTEM\Setup\MoSetup -Name AllowUpgradesWithUnsupportedTPMOrCPU -Type DWord -Value 1
```
3. **Taskbar Classic Mode** 
```posh
Set-ItemProperty -Path HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced -Name Start_ShowClassicMode -Type DWord -Value 1
```
4. **Widgets Icon on TaskBar** 
```posh
Set-ItemProperty -Path HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced -Name TaskbarDa -Type DWord -Value 0
```
5. **TaskBar Alignment** (L = 0; C = 1)
```posh
Set-ItemProperty -Path HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced -Name TaskbarAl -Type DWord -Value 0
```
6. **Enable/Disable Snap Assist Flyout** 
```posh
Set-ItemProperty -Path HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced -Name EnableSnapAssistFlyout -Type DWord -Value 0
```
7. Disable SearchBox Suggestions
```
New-Item -Path HKCU:\Software\Policies\Microsoft\Windows\Explorer
Set-ItemProperty -Path HKCU:\Software\Policies\Microsoft\Windows\Explorer -Name DisableSearchBoxSuggestions -Type DWord -Value 1
```
8. Removes Chat from the Taskbar
```
New-ItemProperty 'HKLM:\Default\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced' -Name 'TaskbarMn' -Value '0' -PropertyType Dword
```
---
## Explorer
1. **TaskBar Notification Settings**
```explorer shell:::{05d7b0f4-2121-4eff-bf6b-ed3f69b894d9}\SystemIcons```
---
## LINKS

1. [Lab Install](https://www.virtualizationhowto.com/2021/10/install-windows-11-without-tpm-registry-hack/)