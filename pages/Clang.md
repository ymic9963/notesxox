## What is it?
- [Clang](https://clang.llvm.org/) works with LLVM to create a compiler front-end.
- Compatible with GCC and has similar flags.
- Usually comes with [[Clangd]]
-
- ## Why?
- " *Development of the new front-end was started out of a need for a compiler that allows better diagnostics, better integration with IDEs, a license that is compatible with commercial products, and a nimble compiler that is easy to develop and maintain.  All of these were motivations for starting work on a new front-end that could meet these needs.* " - From https://clang.llvm.org/
-
- ## LLVM?
- [Repo](https://github.com/llvm/llvm-project)
  " *This repository contains the source code for LLVM, a toolkit for the construction of highly optimized compilers, optimizers, and run-time environments. The LLVM project has multiple components. The core of the project is itself called "LLVM". This contains all of the tools, libraries, and header files needed to process intermediate representations and convert them into object files. Tools include an assembler, disassembler, bitcode analyzer, and bitcode optimizer. C-like languages use the [Clang](https://clang.llvm.org/) frontend. This component compiles C, C++, Objective-C, and Objective-C++ code into LLVM bitcode -- and from there into object files, using LLVM.* " - From the repository README
-
- ## Examples
- See [here](https://clang.llvm.org/diagnostics.html) on their website.
-
- ## Use
- [Link](https://clang.llvm.org/get_started.html)
  Can use [[ninja]]!
- Use MSYS2 -- [[MSYS2, Cygwin and MinGW-w64]] -- and downloaded the libraries to the `/clang64` environment.