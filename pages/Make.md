# Make
[Source](https://makefiletutorial.com/)
- [Special Built-in Target Names](https://www.gnu.org/software/make/manual/html_node/Special-Targets.html)
- Using MSYS2 Make.
- ## What is Make?
	- `Make` is a build automation tool that is used to assist compilation or re-compilation of a project. It uses a file called a `Makefile` which is created with specific targets and commands for correct execution. Uses the file timestamps to know which files need to be re-compiled.
- ## How does Make?
	- In a `Makefile` rules are used in this syntax,
	  
	  ```
	  targets: prerequisites
	  command
	  ```
	  where `targets` are the filenames, `commands` are a series of steps used to make the targets, and `prerequisites` (or `dependencies`) are files that need to exist before the commands for the target are run. First one is the default i.e. `make` and multiple targets can be run with each command, i.e. `make a b c` which will make all of them sequentially from left to right. Adding the dependency to a `target` makes it check for any updates when the command is executed again. Uses the default `/bin/sh` or `bash`shell to execute commands.
- ## Example 1
	- ```
	  main: main.c
	      gcc main.c -o main
	  clean: 
	      rm -f main.exe
	  ```
	- `make clean` executed to execute its commands. `make main` or just `make` is executed to compile `main.c`. It depends on the file `main.c` existing.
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
	- `files` is a variable which contains the dependencies required to compile the `main` target, referened with `$(files)`. `other.c` is the first target to be executed to create the file, then `other.o` is executed to create the object, then `main` is executed to create the executable. `all` gets executed by default since it is the first rule. **Only have rules that need to be built**.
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
		- `$^` :: Outputs all pre-requisites
	- Wildcards must (maybe not?) be contained in `$(wildcard X)` functions and are used like all wildcards.
-
- ## Example 4
	- ```
	  default: main other
	  
	  main: main.c
	  
	  other: other.c
	  
	  other.c:
	  	echo "int main(){return 0;}" > $@
	      
	  .PHONY: clean
	  clean:
	      -rm -f main other other.c
	  ```
	- Another example taken from the Stack Overflow question I [asked](https://stackoverflow.com/questions/78528457/why-does-make-automatically-execute-a-cc-command). Showcases a simple makefile using the implicit rules, how it should be structured, as well as how to declare commands. Also shows how `.PHONY rule` is used to tell `Make` not to use the implicit rule (compile the target) with that rule and to treat it as a command.
-
- ### Implicit Rules
	- Compiling a C program: `n.o` is made automatically from `n.c` with a command of the form `$(CC) -c $(CPPFLAGS) $(CFLAGS) $^ -o $@`.
	- Compiling a C++ program: `n.o` is made automatically from `n.cc` or `n.cpp` with a command of the form `$(CXX) -c $(CPPFLAGS) $(CXXFLAGS) $^ -o $@`.
	- Linking a single object file: `n` is made automatically from `n.o` by running the command `$(CC) $(LDFLAGS) $^ $(LOADLIBES) $(LDLIBS) -o $@`.
-
- ### Variables
	- `CC`: Program for compiling C programs; default `cc`
	- `CXX`: Program for compiling C++ programs; default `g++`
	- `CFLAGS`: Extra flags to give to the C compiler
	- `CXXFLAGS`: Extra flags to give to the C++ compiler
	- `CPPFLAGS`: Extra flags to give to the C preprocessor
	- `LDFLAGS`: Extra flags to give to compilers when they are supposed to invoke the linker
- ## Example 5
	- **Notes:** To compile and build an executable with source code split in multiple files, the object files must be generated first (more info on flags [here](https://gcc.gnu.org/onlinedocs/gcc/Overall-Options.html)),
	  
	  ```
	  gcc -c main.c
	  gcc -c other1.c
	  gcc main.o other1.o -o main
	  ```
	- Example showing the above commands,
	  ```
	  all: main.o other1.o
	  	gcc $^ -o main
	  
	  main.o: main.c
	  	gcc $< -c
	  
	  other1.o: other1.c
	  	gcc $< -c
	  
	  .PHONY: clean
	  clean:
	  	rm -f *.o 
	  ```
	  `$^` takes all of the pre-requisites, `$<` takes the first pre-requisite, `.PHONY:` used to make sure `clean` does not get generated. Wildcard `*` used to clean all of the generated files.
	- This can also be done with implicit rules like so,
	  ```
	  all: main.o other1.o
	  
	  main.o: main.c
	  
	  other1.o: other1.c
	  
	  .PHONY: clean
	  clean:
	  	rm -f *.o 
	  ```
	-
- ## Example 6
	- How to use `.PHONY` to create command-like rules and to avoid implicit rules.
	  
	  ```
	  objects := main.o other1.o
	  
	  .PHONY: all
	  all: $(objects)
	  
	  .PHONY: main
	  main: all main.o other1.o
	  
	  main.o: main.c
	  other1.o: other1.c
	  
	  .PHONY: clean
	  clean:
	  	rm -f *.o 
	  ```
	- Here `make main` or `make all` or `make` do the same thing due to implicit rules and the `.PHONY` line.
- ## Example 7
	- Carrying the same code from Example 6, it can be re-written with the `%` wildcard.
	  
	  ```
	  objects := main.o other1.o
	  
	  .PHONY: all
	  all: $(objects)
	  	gcc $^ -o main
	  
	  $(objects): %.o: %.c
	  
	  .PHONY: clean
	  clean:
	  	rm -f *.o *.exe 
	  ```
	- The pattern in the objects variable get matched using the `%` character. There's multiple uses for this character and this is one of them.
-
- ## Example 8
	- Adding `@` to silence command outputs,
	  ```
	  objects := main.o other1.o
	  
	  .PHONY: all
	  all: $(objects)
	  	@gcc $^ -o main
	  	@echo "Executable compiled"
	  
	  $(objects): %.o: %.c
	  	@gcc $< -c
	  	@echo "$@ compiled"
	  
	  .PHONY: clean
	  clean:
	  	rm -f *.o *.exe 
	  ```
	- Since `echo` outputs are required, the implicit rules are no longer executed, therefore the compile commands must be stated.
	- Can also use,
	  ```
	  ifndef VERBOSE
	  .SILENT:
	  endif
	  ```
	  and do `make VERBOSE=1` to get verbose outputs. They would be silenced by default.
-
- ## Example 9
	- ```
	  objects := main.o other1.o
	  build_dir := ./build
	  
	  .PHONY: all
	  all: $(objects)
	  	@cd $(build_dir); \
	  	gcc $^ -o main;
	  	@echo "Executable compiled"
	  	@#rm -f *.o
	  
	  $(objects): %.o: %.c build
	  	@cd $(build_dir); \
	  	gcc ../$< -c;
	  	@echo "$@ compiled"
	  
	  build:
	  	@mkdir $(build_dir); \
	  	echo "Created /build in" `pwd`; 
	  
	  .PHONY: clean
	  clean:
	  	@rm -rf ./build
	  	@echo "Project /build cleaned."
	  ```
	- This example takes all of the inputted/expected objects and compiles them to their object files. A `/build` directory is created where all of the object files are placed, then the Makefile navigates to that directory and builds the executable. The `/` character is used to signify the line change in the executed commands so that the Makefile is more readable.
-
- ## Example 10
	- Very similar to Example 9 with one small change.
	- ```
	  objects := main.o other1.o
	  build_dir := ./build
	  
	  .DELETE_ON_ERROR:
	  
	  .PHONY: all
	  all: $(objects)
	  	@cd $(build_dir); \
	  	gcc $^ -o main;
	  	@echo "Executable compiled"
	  	@#rm -f *.o
	  
	  $(objects): %.o: %.c build
	  	@cd $(build_dir); \
	  	gcc ../$< -c;
	  	@echo "$@ compiled"
	  
	  build:
	  	@mkdir $(build_dir); \
	  	echo "Created /build in" `pwd`; 
	  
	  .PHONY: clean
	  clean:
	  	@rm -rf ./build
	  	@echo "Project /build cleaned."
	  ```
	- *`.DELETE_ON_ERROR` : If `.DELETE_ON_ERROR` is mentioned as a target anywhere in the makefile, then `make` will delete the target of a rule if it has changed and its recipe exits with a nonzero exit status, just as it does when it receives a signal.* - [source](https://www.gnu.org/software/make/manual/make.html#index-removing-targets-on-failure)
-
- ## Example 11
	- Uses `src` and `inc` directories for the header and source files. `make` should be run at the location of `main.c`.
	- ```
	  objects := main.o other1.o
	  build_dir := ./build
	  include_dir := /inc
	  source_dir := /src
	  
	  vpath %.c .$(source_dir)
	  
	  .DELETE_ON_ERROR:
	  
	  .PHONY: all
	  all: $(objects)
	  	@cd $(build_dir); \
	  	gcc $^ -o main;
	  	@echo "Executable compiled"
	  	@#rm -f *.o
	  
	  $(objects): %.o: %.c build
	  	@cd $(build_dir); \
	  	gcc ../$< -c -I..$(include_dir);
	  	@echo "$@ compiled"
	  
	  build:
	  	@mkdir $(build_dir); \
	  	echo "Created /build in" `pwd`
	  
	  .PHONY: clean
	  clean:
	  	@rm -rf $(build_dir)
	  	@echo "Project /build cleaned."
	  ```
	- In this example the directories and expected objects are initially declared. `vpath` is used to tell Make where to look for dependencies. Initally `/build` is created and then the rest of the objects are built in that directory. `gcc` is executed with the pre-requisite and the `inc` directory to create the object. Due to `vpath`, `main.c` as well as any objects in `/src` get compiled. Lastly, Make moves to the `/build` directory to create the final executable.
-
- ## Recursive Use of `Make`
	- Read [here](https://www.gnu.org/software/make/manual/make.html#Recursion).
	- Can have different makefiles in different directories and use `make` recursively.
-
- ## `wildcard` Function
	- Works as if a search with wildcards was done.
	- [Docs](https://www.gnu.org/software/make/manual/html_node/Wildcard-Function.html)
-
- ## Variables
	- Recursively Expanded `=` which expands the variables as is necessary.
	- Simply Expanded `:=` which basically only assigns/expands the assignment once.
	- [Docs](https://www.gnu.org/software/make/manual/html_node/Flavors.html)
	- Can make target-specific and pattern-specific variables by specifying the target or pattern and following that with `:` and the variable declaration.
	- Adding `-` before executing an executable ingores the errors.
-
- ## More to learn!
	- Variables, functions, if-statements....etc. Check source.