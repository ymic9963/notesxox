# ninja
Ninja [website](https://ninja-build.org/)
- ## What is it?
  Incremental build system that focuses on efficient edit-compile cycles. Different to Make where it compiles everything from scratch each time
- ## How to use?
  `ninja` command looks for a `build.ninja` file. Uses CMake to generate the file.
- CMake is used at the project generation stage like so,
	- ```
	  cmake -S . -B build -G Ninja
	  ```
	  and the `build.ninja` is generated under `/build`!
	-
- **Examples**:
  ```
   cflags = -Wall
   
   rule cc
       command = gcc $cflags -c $in -o $out
   
   build foo.o: cc foo.c
  ```
  `cflags` is a variable containing the compiler flags
  `rule cc` is the command to compile with `gcc`
  
  ```
   build special.o: cc special.c
     cflags = -Wall
  ```
- Here `cflags` is only for this build