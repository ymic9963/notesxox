- [Source](https://makefiletutorial.com/)
- ## What is Make?
- `Make` is a build automation tool that is used to assist compilation or re-compilation of a project. It uses a file called a `Makefile` which is created with specific targets and commands for correct execution. Uses the file timestamps to know which files need to be re-compiled.
- ## How does Make?
- In a `Makefile` rules are used in this syntax,
  
  ```
  targets: prerequisites
  	command
  ```
  where `targets` are the filenames, `commands` are a series of steps used to make the targets, and `prerequisites` (or `dependencies`) are files that need to exist before the commands for the target are run.
- First one is the default i.e. `make`
- Adding the dependency to a `target` makes it check for any updates when the command is executed again
-
- ## Example 1
- ```
  main: main.c
      gcc main.c -o main
  clean: 
      rm -f main.exe
  ```
- `make clean` executed to execute its commands
- `make main` or just `make` is executed to compile `main.c`. It depends on the file `main.c` existing.
- ## Example 2
-