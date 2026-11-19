# Creating CLI Tools
Started creating the [[edect]] project and decided to make some notes as to how to create such tools. Tools like Git ([here](https://github.com/git/git/blob/master/git.c) and [here](https://github.com/git/git/blob/master/common-main.c)) and CMake ([here](https://github.com/Kitware/CMake/blob/master/Source/cmakemain.cxx)) use `strcmp()`...

Informative write ups about CLI tools,
- [Conventions for Command Line Options](https://nullprogram.com/blog/2020/08/01/)
- [Command Line Interface Guidelines](https://clig.dev/)
- [The Open Group Base Specifications Issue 8 Chapter 12. Utility Conventions](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap12.html)

## Using `strcmp()`
- Use `strcmp()` for simple CLI tools.
- Make sure to have a `--help` and `--version`.

## Using `getopt()`
- `getopt()` is the simplest way of efficiently getting the arguments and options from the CLI.
- Using `::` for optional doesn't really work unless you do `-xopt` where `opt` is the argument.
- [Docs](https://www.gnu.org/software/libc/manual/html_node/Using-Getopt.html)
- [Example](https://www.gnu.org/software/libc/manual/html_node/Example-of-Getopt.html)

## Using `getopt_long()`
- Pretty neat
- [Docs](https://www.gnu.org/software/libc/manual/html_node/Getopt-Long-Options.html)
- [Examples](https://www.gnu.org/software/libc/manual/html_node/Getopt-Long-Option-Example.html)

## Using Argp
- Seems cool but I haven't seen anything using it.
- [Docs](https://www.gnu.org/software/libc/manual/html_node/Argp.html)

## Using Gengetopt
- idk
- [Docs](https://www.gnu.org/software/gengetopt/gengetopt.html#Basic-Usage)

## POSIX Compatibility
- Doesn't have to be but no need to have crazy stuff for simple CLI tools.
- [Docs](https://www.gnu.org/software/libc/manual/html_node/POSIX.html)
- [OpenGroup Docs](https://pubs.opengroup.org/onlinepubs/9699919799/nframe.html)
