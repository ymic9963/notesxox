- [Docs](https://clangd.llvm.org/)
- It is a language server that I'm trying to use with nvim!
- Downloaded the required libraries to MSYS2 `/clang64` (can be in any environment).
	- [clang-tools-extra](https://packages.msys2.org/package/mingw-w64-clang-x86_64-clang-tools-extra?repo=clang64)
	- [make](https://packages.msys2.org/package/mingw-w64-clang-x86_64-make?repo=clang64)
	- [clang](https://packages.msys2.org/package/mingw-w64-clang-x86_64-7zip?repo=clang64)
		- mason.nvim core utils:
			- [gzip](https://packages.msys2.org/package/gzip?repo=msys&variant=x86_64)
			- [unzip](https://packages.msys2.org/package/unzip?repo=msys&variant=x86_64) (only msys)
			- [wget](https://packages.msys2.org/package/mingw-w64-clang-x86_64-wget?repo=clang64)
-
- ## Using CMake
- Can use CMake to generate the `compile-commands.json` file,
  ```
  cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=1
  cmake --build build
  ```
- Variable can also be set in the main `CMakeLists.txt` file.
-
- ## Change to Clang Compiler
- ```
  cmake -S . -B build -D CMAKE_EXPORT_COMPILE_COMMANDS=1 -D CMAKE_CXX_COMPILER="clang++.exe" -D CMAKE_C_COMPILER="clang.exe"  
  cmake --build build
  ```
- Sets the compilers under `C:\msys64\clang64\bin`, which is in PATH.
- Variables can be set in the `CMakeLists.txt` file.
- [Docs](https://cmake.org/cmake/help/latest/variable/CMAKE_LANG_COMPILER.html)
-
- ## Issues
- Doesn't recognise standard or any libraries,
	- Mason issue is fully resolved and the sndfile-test project can build with clang or gcc.
	- Try and create a `.clangd` file.
	- If that doesn't work then write the log in an issue on the GitHub. Make sure to isolate the log and to remove the username!