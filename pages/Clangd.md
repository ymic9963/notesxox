- [Docs](https://clangd.llvm.org/)
- It is a language server that I'm trying to use with nvim!
- Downloaded the required libraries to MSYS2 `/clang64`.
-
- ## Using CMake
- Can use CMake to generate the `compile-commands.json` file,
  ```
   cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=1
  cmake --build build
  ```
-
- ## Change to Clang Compiler
- ```
  cmake -S . -B build -D CMAKE_EXPORT_COMPILE_COMMANDS=1 -D CMAKE_CXX_COMPILER="clang++.exe" -D CMAKE_C_COMPILER="clang.exe"  
  cmake --build build
  ```
- Sets the compilers under `C:\msys64\usr\bin`.
-
- ## Variables
- Variables can be set in the `CMakeLists.txt` file.
- [Docs](https://cmake.org/cmake/help/latest/variable/CMAKE_LANG_COMPILER.html)
-
- ## Issues
- Try and create a `.clangd` file.