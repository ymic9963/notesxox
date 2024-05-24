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
- ```
  files := main.c other.o
  
  all: main other.o
  
  main: $(files) 
  	gcc main.c -o main
  	echo "Compiled main.c"
  
  other.o: 
  	echo "int main(){return 0;}" > other.c
  	gcc other.c -c -o other.o
  	echo "Compiled other.c object"
  
  clean:
  	rm -f main.exe other.c other.o
  ```
- `files` is a variable which contains the dependencies required to compile the `main` target, referened with `$(files)`.
- `other.c` is the first target to be executed to create the file, then `other.o` is executed to create the object, then `main` is executed to create the executable.
- `all` gets executed by default since it is the first rule.
- **Only have rules that need to be built**
- ## Example 3
- ```
  all: main other.o
  
  main: main.c other.o
  	gcc main.c -o main
  	echo "Compiled main.exe"
  
  other.c:
  	touch $@
  	echo "int main(){return 0;}" > $@
  	echo "Created $@"
  
  other.o: other.c
  	gcc $< -o $@
  	echo "Compiled $@"
  
  print: $(wildcard *.c)
  	ls -la  $?
  
  clean:
  	rm -f main.exe other.o other.c
  ```
- Modified from Example 2. Here [automatic variables](https://www.gnu.org/software/make/manual/html_node/Automatic-Variables.html) are used. Some examples are,
	- `$@` :: The file name of the target of the rule.
	- `$%` :: The target member name, when the target is an archive member.
	- `$<` :: The name of the first prerequisite.
	- `$?` :: The names of all the prerequisites that are newer than the target, with spaces between them.
- Wildcards must be contained in `$(wildcard X)` functions and are used like all wildcards.
-
- ## Example 4
- ```
  # The "default" target, because the first target in the makefile
  # is what make will use when no target is specified
  default: main other
  
  # Build the main executable program from the main.c source
  main: main.c
  
  # Build the other executable program from the other.c source
  other: other.c
  
  # Create the other.c source file
  other.c:
  	echo "int main(){return 0;}" > $@
      
  # The clean target isn't for creating a "clean" file, it's phony, fake
  .PHONY: clean
  clean:
      -rm -f main other other.c
  ```
- Another example taken from the Stack Overflow question I [asked](https://stackoverflow.com/questions/78528457/why-does-make-automatically-execute-a-cc-command)
- Showcases a simple makefile using the implicit rules, ow it should be structured, as well as how to declare commands.