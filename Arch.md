# Arch
Notes on Arch

## Links
- [Professional audio](https://wiki.archlinux.org/title/Professional_audio)

## AUR Helpers
- [ArchWiki Article](https://wiki.archlinux.org/title/AUR_helpers)

Help automate using the Arch User Repository. An AUR helper does more than what `pacman` does by resolving dependencies and re-building packages. An example of that is `yay`.

## Installation
- [Download](https://archlinux.org/download/) the Arch ISO and use [Rufus](https://rufus.ie/en/) to create an installation image. ([ArchWiki Entry](https://wiki.archlinux.org/title/USB_flash_installation_medium#Using_Rufus)).
- Make sure to disable `Boot Order Lock` and `Secure Boot` if your BIOs has that feature.
- Boot from the image.
- Connect to the internet. If using a wireless connection then use `iwctl`. ArchWiki Entry for `iwctl` [here](https://wiki.archlinux.org/title/Iwd#iwctl). Make sure to `ping` to a website to confirm the connection.
- Partition the disks ([ArchWiki Entry](https://wiki.archlinux.org/title/Installation_guide#Partition_the_disks)) by doing,
```bash
fdisk /dev/the_disk_to_be_partitioned
```
and use the following table to use a UEFI with GPT layout,

|Mount point on the installed system|Partition                |Partition type       |Suggested size                                |
|-----------------------------------|-------------------------|---------------------|----------------------------------------------|
|/boot1                             |/dev/efi_system_partition|EFI system partition |1 GiB                                         |
|[SWAP]                             |/dev/swap_partition      |Linux swap           |At least 4 GiB                                |
|/                                  |/dev/root_partition      |Linux x86-64 root (/)|Remainder of the device. At least 23–32 GiB.|

In my case I partition the drives sequentially so it ends up being something like this,

| Mount point on the installed system | Partition | Partition type|
|-|-|-|
| /boot1                              | /dev/sda1 |EFI system partition|
| [SWAP]                              | /dev/sda2 |Linux swap|
| /                                   | /dev/sda3 |Linux file system|

**Remember to set the partition type!**

This concludes the **Pre-Installation**. Might be worth to checkout [archinstall](https://wiki.archlinux.org/title/Archinstall) but some people recommend to just continue manually.

- Format the partitions and mount them ([ArchWiki Entry](https://wiki.archlinux.org/title/Installation_guide#Format_the_partitions)) depending on what partitions were done.
- Now it's time to connect to the internet using `iwctl`. Follow this process,

First scan for networks
```bash
station name scan
```
You can then list all available networks:
```bash
iwd station name get-networks
```
Finally, to connect to a network:
```bash
station name connect SSID
```
- At this point, download the basic packages and other important packages. This could be ucode, manpages, sudo, network manager, bootloader,  wireless daemon, git, vim, shell, curl, etc. Do this by using,
```bash
pacstrap -K /mnt base linux linux-firmware vim git intel-ucode sudo man grub efibootmgr networkmanager zsh curl
```
Choose to install any packages at this stage, which will be used later when you do `arch-chroot \mnt`. If you don't dowload a later required package here, you will have to install it with `pacman -S` at the `arch-chroot /mnt` stage. If installing a new shell (e.g. zsh), make sure to switch to it by using `chsh -s $(which zsh)` and it will be selected at next login. Maybe even install [Oh My Zsh](https://github.com/ohmyzsh/ohmyzsh) with,
```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```
- Configure the system ([ArchWiki Entry](https://wiki.archlinux.org/title/Installation_guide#Configure_the_system)),
    - Generate `fstab` with `genfstab -U /mnt >> /mnt/etc/fstab`.
    - Change root with `arch-chroot /mnt` (STAY IN ROOT UNTIL STATED).
    - Set the time zone, Region is Europe and City is London.
    - Edit `/etc/locale.gen` and uncomment the needed locales. For me it's `en_GB.UTF-8 UTF-8` and `el_GR.UTF-8 UTF-8`.
- Set the hostname, which is the machine name.
- Add a new user with `useradd -mG wheel USERNAME` and create a password with `passwd USERNAME`.
- Install bootloader, which in this case is [GRUB](https://wiki.archlinux.org/title/GRUB). To install GRUB ([ArchWiki Entry](https://wiki.archlinux.org/title/GRUB#Installation)) make sure to download `grub` and `efibootmgr` first, then execute,
```bash
grub-install --target=x86_64-efi --efi-directory=esp --bootloader-id=GRUB
```
where `esp` is the EFI mount point, which in this case is `/boot`. Then generate the grub configuration file ([ArchWiki Entry](https://wiki.archlinux.org/title/GRUB#Generate_the_main_configuration_file)) using,
```bash
grub-mkconfig -o /boot/grub/grub.cfg
```
**Then Arch should be installed!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! (?)**

- Finally, exit from arch-chroot with `exit`, unmount everything with `umount -R /mnt`, and `restart now`.

- Enable and start NetworkManager with,
```bash
systemctl enable NetworkManager
systemctl start NetworkManager
```
- Then to connect to the internet use `nmcli`,
```bash
nmcli device wifi connect "SSID" password "password"
```
Show device and connection status with `nmcli device status` and scan for WiFi networks with `nmcli device wifi list`. Check active connections with `nmcli connection show --active`. Disconnect from a network with `nmcli device disconnect wlan0`. Connect to a wired network with `nmcli device connect eth0`. 

## Installing a DE
Install KDE with,
```bash
pacman -S plasma 
```
and then make sure a display manager is installed. Install SDDM with,
```bash
pacman -S sddm
```
and enable the SDDM service to start on boot,
```bash
systemctl enable sddm
```
Recommended if using KDE to install this to set the SDDM configuration from the KDE settings,
```bash
pacman -S --needed sddm-kcm
```

## Troubleshooting
### Username not in sudoers file
```bash
su root
visudo /etc/sudoers
```
add `username ALL=(ALL:ALL) ALL` under the `root` user. If you don't have `vi` installed then user the `EDITOR` variable with your editor of choice. See the [visudo documentation](https://wiki.archlinux.org/title/Sudo#Using_visudo).

### Kitty
To install kitty run the install script and then create a simlink for kitty and kitten to /usr/bin. Copy the app's kitty.desktop in ~/.local/share/applications/ and edit the file to add the icon. Commands are for all of this are [here](https://sw.kovidgoyal.net/kitty/binary/). 

TODO:
- keymaps for fuzzel?
- make note of what programs i installed: firefox, kitty, vim, neovim, fastfetch
