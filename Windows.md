# Windows
Windows notes.

- Use Chris Titus Utils to setup.
- Might be worth to do [Unanttended Windows Install](https://github.com/memstechtips/UnattendedWinstall).
- [[pwsh-notes]]
- Seeing what folder is being used by what process using Resource Monitor, SO answer [here](https://superuser.com/a/643312).
- Use [MAS](https://massgrave.dev/) to activate Windows. Yes it is illegal.

## Registry
### System Environment Variables
Stored in, `HKEY_CURRENT_USER\Environment` for User and `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\Environment` for System.

[How to Recover PATH Variable After Deleting it Accidentally](https://www.winhelponline.com/blog/restore-path-environment-variable-deleted/)

## Task Scheduler
Can schedule tasks to happen on boot, example below for scheduling a PowerShell script.

### Example
- Go to Task Scheduler
- Click `Create Task`, name the task, and add a brief description.
- Go to `Actions` and select `Start a program` as the action.
- Find the path to `pwsh.exe` which should be `C:\Program Files\PowerShell\7\pwsh.exe`.
- Add path to script as the argument.
- Create a Trigger for the task by going to `Triggers` and pressing `New...`.
- From there, can select `At log on` from the drop-down menu or specify a time for it to happen daily.
