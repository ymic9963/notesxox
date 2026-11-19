# Linux
Linux notes index. See here for [[Linux Glossary]].

## Software
- [Bottles](https://usebottles.com/) ([flatpak](https://flathub.org/apps/com.usebottles.bottles))
- [Lutris](https://lutris.net/)
    - Can use for games, use FitGirl?
- [Wine](https://www.winehq.org/)

## Audio
Linux for audio

- [LinuxMusicians](https://linuxmusicians.com/index.php)
- [LinuxAudio.org](https://wiki.linuxaudio.org/wiki/start)
    - [System configuration](https://wiki.linuxaudio.org/wiki/system_configuration)
    - [Music-making distros](https://wiki.linuxaudio.org/wiki/distributions)
- [ArchProAudio](https://github.com/chmaha/ArchProAudio) repo (download the README)
### DAW
Options for Linux

[Linux as a Pro Audio Workstation in 2025](https://gearspace.com/threads/linux-as-a-pro-audio-workstation-in-2025-the-complete-no-nonsense-guide.1458002/)

#### Ardour
- Open source
- Requires X11
- One time payment or subscription

#### Reaper
- Free trial that always works but can buy
- [ReaScript](https://www.reaper.fm/sdk/reascript/reascript.php) in Lua

#### FL Studio
Can use Wine or Bottles for using Windows software on Linux. See [FL Studio Linux Setup Guide](https://github.com/Torbuntu/fl-studio-linux-setup).

- [On Lutris](https://lutris.net/games/fl-studio/)
- [On Bottles](https://flathub.org/apps/com.usebottles.bottles)
- [On Wine](https://appdb.winehq.org/objectManager.php?sClass=application&iId=178)

## Distros
- [[Ubuntu]]
- [[Arch]]
- [Manjaro](https://manjaro.org/)
- PopOS seems nice.
- Bazzite for gaming?
- AV Linux MX Edition
    - [Bandshed](https://www.bandshed.net/avlinux/)
    - [Distrowatch](https://distrowatch.com/table.php?distribution=avlinux)

## Desktop Environments
- [KDE Plasma](https://wiki.archlinux.org/title/KDE#Plasma) - Wayland default but X11 support (for now).
- GNOME
- [Hyprland](https://github.com/hyprwm/Hyprland) - uses Wayland and says it's 'a set of tools to allow you to create your own Desktop Environment'.
- Common Desktop Environment (CDE) very classic looking

## Window Managers
- [i3](https://i3wm.org/)
- [sway](https://swaywm.org/) - i3 but with Wayland.

## Utilities
- Use `sudo lsusb` to list USB devices, and do `sudo mount <device partition> <location>` to mount a USB flash drive to access it.
    - Usually you would make a new directory under `/mnt`, e.g. `/mnt/usb` and mount the device partition there. 
- To use the Serial ports,
    - Execute `ls -l /dev/serial/by-id/` to list the serial ports.
    - On a second terminal execute the command `cat -v < /dev/ttyX`  which reads the data from one of the ports listed in the previous command.
    - On the first terminal execute the command `screen /dev/ttyUSB0 19200,cs` which allows us to write to the serial port. A blank screen should appear but typing the letters should make them show up in the second temrinal that was opened.
    - To exit the screen utility do CTRL+A and then press \\. Confirm by pressing `y`.
- Find files and directories,
    - Note that the option order effects how the command is processed,
    - `find <dir> -type d -name "foo"` finds in `<dir>` all of the directories with the name `foo`.
    - `find <dir> -type f -name “*.dtsi”` find in `<dir>` all files with the extension `.dtsi`.
- [pv](https://man7.org/linux/man-pages/man1/pv.1.html) -> monitor progress of data through a pipe

## Forensics
[Linux LEO](https://linuxleo.com/)

[A Comprehensive Practitioner’s Guide to Linux as a Digital Forensics Platform](https://linuxleo.com/Docs/LinuxLEO_4.98.pdf)

