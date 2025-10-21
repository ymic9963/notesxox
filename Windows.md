# Windows
Windows notes.

- Use Chris Titus Utils to setup.
- Might be worth to do [Unanttended Windows Install](https://github.com/memstechtips/UnattendedWinstall).
- [[Registry]]
- [[pwsh-notes]]
- Seeing what folder is being used by what process using Resource Monitor, SO answer [here](https://superuser.com/a/643312).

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