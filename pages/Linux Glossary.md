## Desktop Environment (DE)
- [Article on ArchWiki](https://wiki.archlinux.org/title/Desktop_environment).
- [Comparison of desktop environments on ArchWiki](https://wiki.archlinux.org/title/Comparison_of_desktop_environments).

## Window Manager (WM)
- [Article on ArchWiki](https://wiki.archlinux.org/title/Window_manager).
- Different types,
    - **Stacking**, which is like Windows.
    - **Tiling**, which tile the windows so that none are overlapping. Also rely on keybindings.
    - **Dynamic**, which can switch between **tiling** and **floating**.

## Display Manager
A graphical login manager which starts a login session on the host computer's windowing system.

## Display Server
A display server communicates over a **display server communications protocol** to the client/user. The display server provides services of a display and input devices. It co-ordinates and input/output of the clients to the system.

![display-server](../assets/Schema_of_the_layers_of_the_graphical_user_interface.svg.png)
Most known communication protocols are X11 and Wayland. In X11 an X server is started and it is much more extensible than Wayland. A compositor can be added ontop of the display server to make the windows prettier. In Wayland a Wayland compositor is started which is standalone and cannot be used with other DEs. ([Source](https://en.wikipedia.org/wiki/Windowing_system#Display_server_communications_protocols))