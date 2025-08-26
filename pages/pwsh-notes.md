# PowerShell Notes
Notes on PowerShell and its cmdlets.

- [PowerShell docs](https://learn.microsoft.com/en-us/powershell/scripting/how-to-use-docs?view=powershell-7.5)
- [If-statements](https://learn.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-if?view=powershell-7.5)
- [About topics](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about?view=powershell-7.5)
    - [Environment Variables](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_environment_variables?view=powershell-7.5)
- [[Registry]],
    - [Working with registry entries](https://learn.microsoft.com/en-us/powershell/scripting/samples/working-with-registry-entries?view=powershell-7.5)
	- [Working with registry keys](https://learn.microsoft.com/en-us/powershell/scripting/samples/working-with-registry-keys?view=powershell-7.5)
- [Working with files and folders](https://learn.microsoft.com/en-us/powershell/scripting/samples/working-with-files-and-folders?view=powershell-7.5)
- [Shell Integration](https://learn.microsoft.com/en-us/windows/terminal/tutorials/shell-integration)
	- Enable the settings shown here for more shell-like features.
	- Create a profile by executing the code [here](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_profiles?view=powershell-7.5#how-to-create-a-profile)
	- https://learn.microsoft.com/en-us/windows/terminal/tutorials/shell-integration

## General
- `$env:USERPROFILE` :: Gets the user directory.

## Commands
- Write-Output = Same as `echo`.
- Move-Item = Same as `mv`.
- [Read-Host](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/read-host?view=powershell-7.5) = Get data input from host. Can be used to prevent PowerShell window from closing.
- [Get-ItemProperty](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-itemproperty?view=powershell-7.5) = Get properties of an item. Can specify the item with `-Name`.
- [Set-ItemProperty](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/set-itemproperty?view=powershell-7.5) = Specify the item with `-Name` and the value with `-Value`.
- [Measure-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/measure-object?view=powershell-7.5) = Measure the number of objects returned.

## Operators
- [split](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_split?view=powershell-7.5) = Split a string.
- [replace](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_environment_variables?view=powershell-7.5) = Replace a string using regex.

## Using As An Installer
See installer script on repos.

## Scheduling A Task On Startup
Create a task that runs automatically on start,
```bash
schtasks /create /tn "FileMonitor" /sc onstart /delay 0000:30 /rl highest /ru USER /tr "powershell.exe -file C:\Doc\Files\FileMonitor.ps1"
```
Query the task list,
```bash
schtasks /Query /TN "FileMonitor" /V /FO List
```
Delete the task,
```bash
schtasks /Delete /TN "FileMonitor"
```
Might be worth sending the command outputs to a log? See [How to send output to a file](https://devblogs.microsoft.com/powershell-community/how-to-send-output-to-a-file/) and use,
```powershell
command | Set-Content -Path C:\Foo\AAA.txt
```
which replaces the content in the file. To append use `Add-Content`.

- [Docs](https://learn.microsoft.com/en-us/windows/desktop/taskschd/schtasks)
- ([Source](https://stackoverflow.com/questions/20575257/how-do-i-run-a-powershell-script-when-the-computer-starts))