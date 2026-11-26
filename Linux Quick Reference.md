# Linux Quick Reference
Collection of a variety of Linux things that helped me in certain situations.

## General
- CTRL+ALT+F1-F6 changes the Linux tty session, listed with `loginctl list-sessions`
- `find <dir> -type d -name "foo"` finds in `<dir>` all of the directories with the name `foo`.
- `find <dir> -type f -name “*.dtsi”` find in `<dir>` all files with the extension `.dtsi`.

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

## Commands
- Shutdown `sudo shutdown now`
- Restart `sudo reboot` or `sudo shutdown -r now`
- Logout `loginctl terminate-session`
- Pipe a command to grep to search the command's output `ls | grep "file"`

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

