# MSYS, Cygwin and MinGW-w64

`MSYS2` and `Cygwin` are tools required to build C/C++ programs (and more) on Windows. `MinGW` is a port of the `gcc` compiler to Windows. All created because Windows wanted to special and have a CLI like `cmd.exe` and almost no POSIX (Portable Operating System Interface).  

## MSYS2
- `MSYS2` focuses on building native Windows software with no external dependencies.
- Provides a collection of tools, e.g. `bash`, `ls`, `cd`, `find`, `pushd`, `popd` etc.
- Provides `MinGW-w64`.
- [Environments](https://www.msys2.org/docs/environments/) allow for different toolchains and C libraries.
- MinGW [packages](https://packages.msys2.org/queue), details on package management [here](https://www.msys2.org/docs/package-management/) and how the package naming works [here](https://www.msys2.org/docs/package-naming/).
  
### MSYS2 Observations
- Installing a package with a specific environment, only installs it in that directory, and can therefore not be used if it's not in the enviromental variables.
- Use `pacman -Runs <package>` to uninstall packages.
- Use `pacman -Qe` to list all installed packages
- Installing from **ANY** environment, places the files in the correct directory
- Packages with **nothing** before or after their name, get installed in `usr/bin/`

## MinGW-w64
- Uses native Windows APIs to compile programs.
- A port of `gcc`.
- Does **NOT** require any external dependencies for executing the compiled programs.

## Cygwin
- Adds a UNIX emulation POSIX layers ontop of a typical Windows installation.
- Requires a compatibility layer `cygwin1.dll` to be shipped with the software executable to ensure the POSIX works.
- Can use flags to remove dependencies
- Cygwin [packages](https://www.cygwin.com/packages/)
## Sources
- [Reddit comment](https://www.reddit.com/r/learnprogramming/comments/k0gelm/what_are_msys2_and_mingw/gdihpuz/)
- Stack Overflow [answer](https://stackoverflow.com/a/771774/14501587)
- Another Stack Overflow [answer](https://stackoverflow.com/a/19199444/14501587)
- More SO [answers](https://stackoverflow.com/a/62804324/14501587)
- [What is MSYS2?](https://www.msys2.org/docs/what-is-msys2/)
- [Cygwin FAQ](https://www.cygwin.com/faq.html#faq.programming.win32-no-cygwin)
- Cygwin [User Manual](https://www.cygwin.com/cygwin-ug-net/cygwin-ug-net.pdf)
