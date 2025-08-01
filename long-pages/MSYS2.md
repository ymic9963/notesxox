# MSYS2
- `MSYS2` focuses on building native Windows software with no external dependencies.
- Provides a collection of tools, e.g. `bash`, `ls`, `cd`, `find`, `pushd`, `popd` etc.
- Provides `MinGW-w64`.
- [Environments](https://www.msys2.org/docs/environments/) allow for different toolchains and C libraries.
    - MinGW [packages](https://packages.msys2.org/queue), details on package management [here](https://www.msys2.org/docs/package-management/) and how the package naming works [here](https://www.msys2.org/docs/package-naming/).

## MSYS2 Observations
- Installing a package with a specific environment, only installs it in that directory, and can therefore not be used if it's not in the enviromental variables.
- Use `pacman -Runs <package>` to uninstall packages.
- Use `pacman -Qe` to list all installed packages
- Installing from **ANY** environment, places the files in the correct directory
- Packages with **nothing** before or after their name, get installed in `usr/bin/`
- **MAKE SURE TO USE THE SAME ENVIRONMENT FOR EVERYTHING!**
    - i.e. `/clang64` should have its own `make`, `cmake`, etc.
 
## Make
To use `make` install it using `pacman -S make` and it will be in `C:\msys64\usr\bin`.

## Packages
- Can download the toolchain depending on the environment [here](https://packages.msys2.org/basegroups/mingw-w64-toolchain).
- [libsndfile](packages.msys2.org/base/mingw-w64-libsndfile)