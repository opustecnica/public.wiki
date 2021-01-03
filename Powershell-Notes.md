## Powershell Notes
[Code Repository](https://github.com/opustecnica/public/tree/master/powershell)
---
## You can use this single command to install PowerShell 6 or 7.
```posh
iex "& { $(irm https://aka.ms/install-powershell.ps1) } -UseMSI"
# OR 
Invoke-Expression "& { $(Invoke-RestMethod https://aka.ms/install-powershell.ps1) } -UseMSI"
```
#### There are additional parameters to for example install daily builds of the latest PowerShell previews.

**-Destination**

The destination path to install PowerShell Core to.

**-Daily**

Install PowerShell Core from the daily build.

Note that the ‘PackageManagement’ module is required to install a daily package.

**-Preview**

Install the latest preview.

**-UseMSI**

Use MSI installer.

**-Quiet**

Quiet command for the MSI installer.

**-DoNotOverwrite**

Do not overwrite the destination folder if it already exists.

**-AddToPath**

On Windows, add the absolute destination path to the 'User' scope environment variable 'Path'

On 'Linux', make the symlink '/usr/bin/pwsh' points to '$Destination/pwsh'

On 'MacOS', make the symlink '/usr/local/bin/pwsh' points to '$Destination/pwsh'
