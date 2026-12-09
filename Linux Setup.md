# Linux Setup
Notes on how I've setup my Linux machine.

```
OS: Arch
Bootloader: GRUB
App Launcher: fuzzel
Terminal: kitty, ghostty
Desktop Environment: sway, KDE Plasma
Display Manager: emptty
File Browser: yazi, dolphin
```

Programs I installed with pacman:
```bash
pacman -Syu \
           firefox \
           kitty \
           ghostty \
           vim \
           bob \
           nvim \
           bob \
           fastfetch \
           openssh \
           git \
           archlinux-keyring \ # holds the PGP keys used by pacman
           base-devel \ # gcc and other tools
           sway \ # and extensions
           emptty \
           yazi \
           dolphin \
           stow \
           pipewire \ #  remove jack and pulseaudio stuff
           tree \
           man-pages \ # for C libary manual pages
```

with yay:

## Fonts
Installed `ttf-nerd-font-symbols` and then did a symlink to use them `sudo ln -s /usr/share/fontconfig/conf.avail/10-nerd-font-symbols.conf /etc/fonts/conf.d/`. This is important for making these symbols work in apps like waybar.

## Application Launcher
Using fuzzel. Add shortcut for using logo key. Copied config from `/etc/xdg/fuzzel/fuzzel.ini` to `.config/fuzzel/` and changed background, match, and selection-match colors.

## Terminal
Installed kitty and ghostty. To install kitty run the install script and then create a simlink for kitty and kitten to /usr/bin. Copy the app's kitty.desktop in ~/.local/share/applications/ and edit the file to add the icon. Commands are for all of this are [here](https://sw.kovidgoyal.net/kitty/binary/). Check out [urxvrt](https://software.schmorp.de/pkg/rxvt-unicode.html)?

## Desktop Environment
### KDE
Installed dolphin, and starting terminal can be konsole.
Heavily changed desktop and colorscheme. Added window specific overrides in window decorations.
### Sway
Using sway and installed swaybg for background, wl-clipboard for clipboard, changed keyboard input from eu to gb, installed waybar, and brightnessctl. Customised sway and waybar.
Copied settings in `/etc/sway/config` to `~/.config/sway/config` and changed the terminal and app launcher variables. For waybar I used this [example config](https://github.com/Alexays/Waybar/blob/master/resources/config.jsonc). 

## Display Manager
Using emptty with PRINT_MOTD=false in conf and the service enabled with `systemctl enable emptty`. See great list of DMs on [Arch Wiki](https://wiki.archlinux.org/title/Display_manager) and maybe checkout [greetd](https://sr.ht/~kennylevinsen/greetd/)?

## Filebrowser
For terminal yazi and for GUI dolphin

## Bootloader
Using GRUB and customised it to not show up by setting `GRUB_TIMEOUT=0` and `GRUB_TIMEOUT_STYLE=hidden` and then running as root `grub-mkconfig -o /boot/grub/grub.cfg`. Could also customise it a lot more.

## Dotfiles
Using `stow` and `git` for dotfiles. Clone the [repo](https://github.com/ymic9963/.dotfiles), navigate to directory and do `stow *` to symlink everything.
- [Managing dotfiles](https://www.jakewiesler.com/blog/managing-dotfiles)
- Different method= [Dotfiles: Best way to store in a bare git repository](https://www.atlassian.com/git/tutorials/dotfiles)
- [Arch Wiki](https://wiki.archlinux.org/title/Dotfiles)

## Music Player
Trying out kew, rmpc, cmus.

TODO:
- save dotfiles for KDE plasma. Checkout [konsave](https://github.com/Prayag2/konsave)
- sleep on screen close
- audio stuff. Check if audio card works
- for nvim config, check if plugins are installed before doing anyting with them in the config e.g. with mason or treesitter
- setup function keys (brightness, sound, etc.)
