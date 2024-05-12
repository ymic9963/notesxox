## What is it?
- [Clang](https://clang.llvm.org/) works with LLVM to create a compiler front-end
- Compatible with GCC and has similar flags
-
- ## LLVM?
- [Repo](https://github.com/llvm/llvm-project)
- From the repository README,
	- This repository contains the source code for LLVM, a toolkit for the
	  construction of highly optimized compilers, optimizers, and run-time
	  environments.
	  
	  The LLVM project has multiple components. The core of the project is
	  itself called "LLVM". This contains all of the tools, libraries, and header
	  files needed to process intermediate representations and convert them into
	  object files. Tools include an assembler, disassembler, bitcode analyzer, and
	  bitcode optimizer.
	  
	  C-like languages use the [Clang](https://clang.llvm.org/) frontend. This
	  component compiles C, C++, Objective-C, and Objective-C++ code into LLVM bitcode
	  -- and from there into object files, using LLVM.