[[MSYS2]] and [[Cygwin]] are tools required to build C/C++ programs (and more) on Windows. [[MinGW]] is a port of the `gcc` compiler to Windows. All created because Windows wanted to be special and have a CLI like `cmd.exe` and almost no POSIX (Portable Operating System Interface).

Might be worth to just use WSL instead of installing these if on Windows (more info [here](https://learn.microsoft.com/en-us/cpp/porting/porting-from-unix-to-win32?view=msvc-170)). Can use MinGW on WSL to compile for Windows.

## Sources
- [Reddit comment](https://www.reddit.com/r/learnprogramming/comments/k0gelm/what_are_msys2_and_mingw/gdihpuz/)
- Stack Overflow [answer](https://stackoverflow.com/a/771774/14501587)
- Another Stack Overflow [answer](https://stackoverflow.com/a/19199444/14501587)
- More SO [answers](https://stackoverflow.com/a/62804324/14501587)
- [What is MSYS2?](https://www.msys2.org/docs/what-is-msys2/)
- [Cygwin FAQ](https://www.cygwin.com/faq.html#faq.programming.win32-no-cygwin)
- Cygwin [User Manual](https://www.cygwin.com/cygwin-ug-net/cygwin-ug-net.pdf)