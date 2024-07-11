- [Docs](https://clangd.llvm.org/)
- It is a language server that I'm trying to use with nvim!
-
- ## Install
- Downloaded the required libraries to MSYS2 `/clang64` (can be in any environment).
	- [clang-tools-extra](https://packages.msys2.org/package/mingw-w64-clang-x86_64-clang-tools-extra?repo=clang64)
	- [make](https://packages.msys2.org/package/mingw-w64-clang-x86_64-make?repo=clang64)
	- [clang](https://packages.msys2.org/package/mingw-w64-clang-x86_64-7zip?repo=clang64)
		- mason.nvim core utils:
			- [gzip](https://packages.msys2.org/package/gzip?repo=msys&variant=x86_64)
			- [unzip](https://packages.msys2.org/package/unzip?repo=msys&variant=x86_64) (only msys)
			- [wget](https://packages.msys2.org/package/mingw-w64-clang-x86_64-wget?repo=clang64)
- Alternatively can use the toolchains [here](https://packages.msys2.org/basegroups/mingw-w64-toolchain)
-
- ## Using [[CMake]]
- Can use CMake to generate the `compile-commands.json` file,
  ```
  cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=1
  cmake --build build
  ```
- Variable can also be set in the main `CMakeLists.txt` file.
-
- ## Change to [[Clang]] Compiler
- ```
  cmake -S . -B build -D CMAKE_EXPORT_COMPILE_COMMANDS=1 -D CMAKE_CXX_COMPILER="clang++.exe" -D CMAKE_C_COMPILER="clang.exe"  
  cmake --build build
  ```
- Sets the compilers under `C:\msys64\clang64\bin`, which is in PATH.
- Variables can be set in the `CMakeLists.txt` file.
- [Docs](https://cmake.org/cmake/help/latest/variable/CMAKE_LANG_COMPILER.html)
-
- ## Issues
- To use `clangd` with MSYS2, the required libraries must be downloaded (mainly the clang tools) to get the MSYS2 version of `clangd`.
- To use with nvim, edit the file in `C:\Users\USER\AppData\Local\nvim-data\mason\bin\clangd.cmd` to point to the MSYS2 package clangd like so,
  ```
  @ECHO off
  GOTO start
  :find_dp0
  SET dp0=%~dp0
  EXIT /b
  :start
  SETLOCAL
  CALL :find_dp0
  - endLocal & goto #_undefined_# 2>NUL || title %COMSPEC% & "C:/msys64/clang64/bin/clangd.exe" %*
  ```
- Non-standard header files can be detected by using the full relative path or by editing `compile_commands.json` as shown below,
	- From,
	  ```
	  [
	  {
	    "directory": "/c/Users/USER/proj/sndfile-test/build",
	    "command": "/clang64/bin/clang.exe  -I/c/Users/USER/proj/sndfile-test/inc -isystem /clang64/include  -o CMakeFiles/test.dir/main.c.o -c /c/Users/USER/proj/sndfile-test/main.c",
	    "file": "/c/Users/USER/proj/sndfile-test/main.c",
	    "output": "CMakeFiles/test.dir/main.c.o"
	  },
	  {
	    "directory": "/c/Users/USER/proj/sndfile-test/build/src",
	    "command": "/clang64/bin/clang.exe  -I/c/Users/USER/proj/sndfile-test/src/../inc  -o CMakeFiles/src.dir/other1.c.o -c /c/Users/USER/proj/sndfile-test/src/other1.c",
	    "file": "/c/Users/USER/proj/sndfile-test/src/other1.c",
	    "output": "src/CMakeFiles/src.dir/other1.c.o"
	  }
	  ]
	  ```
	- Edited to,
	  ```
	  [
	  {
	    "directory": "C:/Users/USER/proj/sndfile-test/build",
	    "command": "C:/msys64/clang64/bin/clang.exe  -IC:/Users/USER/proj/sndfile-test/inc -isystem /clang64/include  -o CMakeFiles/test.dir/main.c.o -c C:/Users/USER/proj/sndfile-test/main.c",
	    "file": "C:/Users/USER/proj/sndfile-test/main.c",
	    "output": "CMakeFiles/test.dir/main.c.o"
	  },
	  {
	    "directory": "C:/Users/USER/proj/sndfile-test/build/src",
	    "command": "C:/msys64/clang64/bin/clang.exe  -IC:/Users/USER/proj/sndfile-test/src/../inc  -o CMakeFiles/src.dir/other1.c.o -c C:/Users/USER/proj/sndfile-test/src/other1.c",
	    "file": "C:/Users/USER/proj/sndfile-test/src/other1.c",
	    "output": "src/CMakeFiles/src.dir/other1.c.o"
	  }
	  ]
	  ```
- My Github issue [here](https://github.com/clangd/clangd/issues/2088)