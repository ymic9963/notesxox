# C Notes
title:: c-notes
- Notes for using the C language!
- C++ book on SO [here](https://stackoverflow.com/questions/388242/the-definitive-c-book-guide-and-list/388282#388282)
- C documentation,
	- [Devdocks.io](https://devdocs.io/c/)
-
- ## The `int main(int argc, char** argv)`
- `int argc` is the **argument count** which is the number of strings pointed to by `char **argv`, the **argument vector**.
- First value is always the file location
- Examples,
	- Using one parameter and only outputting index 0,
	  ```
	  #include <stdio.h>
	  
	  int main(int argc, char * argv[]) {
	      printf("%d, %s \n", argc, argv[0]);
	      return 0;
	  }
	  ```
	  Output,
	  ```
	  PS C:\Users\yiannis\proj\ninja-test> .\build\ninja-test.exe a
	  2, C:\Users\yiannis\proj\ninja-test\build\ninja-test.exe 
	  ```
	- Using two parameters and outputting index 1,
	  ```
	  #include <stdio.h>
	  
	  int main(int argc, char * argv[]) {
	      printf("%d, %s \n", argc, argv[1]);
	      return 0;
	  }
	  ```
	  Output,
	  ```
	  PS C:\Users\yiannis\proj\ninja-test> .\build\ninja-test.exe a b
	  3, a 
	  ```