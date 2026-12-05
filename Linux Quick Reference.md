# Linux Quick Reference
Collection of a variety of Linux things that helped me in certain situations.

## General
- CTRL+ALT+F1-F6 changes the Linux tty session, listed with `loginctl list-sessions`

## Terminal/Bash
- CTRL+A moves to start of line
- CTRL+E moves to end of line
- CTRL+U clears line
- CTRL+L clears screen
- `!!` runs sudo with previous command
- `!^` first argument of previous command
- `!$` last argument of previous command
- `!*` all arguments of previous command
- See [Word Designators](https://www.gnu.org/software/bash/manual/html_node/Word-Designators.html)
- any command then `> file.txt` outputs command to file
- any command then `>> file.txt` appends command output to file

## Commands
- Shutdown `sudo shutdown now`
- Restart `sudo reboot` or `sudo shutdown -r now`
- Logout `loginctl terminate-session`
- Pipe a command to grep to search the command's output `ls | grep "file"`
- `find <dir> -type d -name "foo"` finds in `<dir>` all of the directories with the name `foo`.
- `find <dir> -type f -name “*.dtsi”` find in `<dir>` all files with the extension `.dtsi`.
- `sort` sorts content of files
- `cat -n <file>` shows line numbers
- Use `less` or `less -R` if it contains colour codes
- `head` and `tail` show first and last 10 lines of a file
- `ln -s` is for symlinks
- `history` to show command history
- `wc` for wordcount and `wc -l` for line count
- `ps` or `ps all` to list processes
- `kill -9 <PID>` to kill a process. The `-9` sends a SIGKILL to the OS.
- `killall -9 <process name>` to kill a process with its name.
- `lsblk` list drives
- `chmod +x app.AppImage` to turn a file into an executable. Might need `fuse

## Tars and Zips
- `tar -cf archive.tar foo bar` create archive.tar from files foo and bar.
- `tar -tvf archive.tar` list all files in archive.tar verbosely.
- `tar -xf archive.tar` extract all files from archive.tar.
- `unzip` to extract .zip files

## USB Ports
- Use `sudo lsusb` to list USB devices, and do `sudo mount <device partition> <location>` to mount a USB flash drive to access it.
- Usually you would make a new directory under `/mnt`, e.g. `/mnt/usb` and mount the device partition there. 

## Serial Ports
- Execute `ls -l /dev/serial/by-id/` to list the serial ports.
- On a second terminal execute the command `cat -v < /dev/ttyX`  which reads the data from one of the ports listed in the previous command.
- On the first terminal execute the command `screen /dev/ttyUSB0 19200,cs` which allows us to write to the serial port. A blank screen should appear but typing the letters should make them show up in the second temrinal that was opened.
- To exit the screen utility do CTRL+A and then press \\. Confirm by pressing `y`.

## Services
- `systemctl list-units --type=service` to list services
- `systemctl disable SERVICE` disable a service
- `systemctl enable SERVICE` enable a service

## Pacman
- `pacman -S <package>` installs package
- `pacman -Runs <package>` uninstalls package
- `pacman -Rs <package>` uninstalls package while preserving backups for system config files
- `pacman -Syu` updates system
- `pacman -Q` lists installed paackages
- `pacman -Qdtq` list unrequired dependencies
- `pacman -Rns $(pacman -Qdtq)` remove unrequired dependencies 
- `pacman -Ss package` searches for package

## Long Commands
Commands that do something fancy

Remove spaces, &, and _ from all files and folders in the cwd.
```bash
find . -depth \( -name '* *' -o -name '*&*' -o -name '*_*' \) -exec bash -c 'for f; do mv "$f" "${f//[ \&_]/}"; done' _ {} +
```

## Troubleshooting
### Username not in sudoers file
```bash
su root
visudo /etc/sudoers
```
add `username ALL=(ALL:ALL) ALL` under the `root` user. If you don't have `vi` installed then user the `EDITOR` variable with your editor of choice. See the [visudo documentation](https://wiki.archlinux.org/title/Sudo#Using_visudo).

### Environment Variables
If `$XDG_CONFIG_HOME` is not set, then use `/home/username/`

### WiFi
- Can use `nmtui` to connect to a network
- If wifi is not being activated on boot then delete the connection and re-connect
- `nmcli c up SSID` to connect to a saved network
- `nmcli d wifi connect SSID --ask` to connect to any network
- `nmcli d wifi list` list networks

