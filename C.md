# C
Notes for using the C language!

## Links
- [How to Write Portable C Without Complicating Your Build](https://nullprogram.com/blog/2017/03/30/).
- [C++ book on SO](https://stackoverflow.com/questions/388242/the-definitive-c-book-guide-and-list/388282#388282)
- [C documentation Devdocks.io](https://devdocs.io/c/)
- [Area Allocators](https://www.gingerbill.org/article/2019/02/08/memory-allocation-strategies-002/)
- [Asterisk in pointers](https://www.reddit.com/r/C_Programming/comments/3tbfd8/question_regarding_asterisk_in_pointer/)
- [(Video) How to Actually Learn C (2027 Edition)](https://youtu.be/GqEeOrDk5DI?si=OJtwbW-MLvxav34p)
- [Modern-C-Guidelines](https://github.com/jetm/Modern-C-Guidelines)
- [cdecl.org](https://cdecl.org/)
- [Duff's device](https://en.wikipedia.org/wiki/Duff%27s_device)
- [(PDF) C - A Modern Approach (2nd Edition)](<assets/C - A Modern Approach (2nd Edition).pdf>)
- Use `man 3` with `man-pages` package (pacman) for documentation on C functions
- [Compiler Explorer godbolt.org](https://godbolt.org/)

## int main(int argc, char** argv)
`int argc` is the **argument count** which is the number of strings pointed to by `char **argv`, the **argument vector**. First value is always the file location

Using one parameter and only outputting index 0,
```c
#include <stdio.h>

int main(int argc, char *argv[]) {
  printf("%d, %s \n", argc, argv[0]);
  return 0;
}
```

Using two parameters and outputting index 1,
```c
#include <stdio.h>

int main(int argc, char *argv[]) {
  printf("%d, %s \n", argc, argv[1]);
  return 0;
}
```

Output,
```
PS > .\build\ninja-test.exe a b
3, a 
```

## Keywords
### restrict
Tells the compiler that for the lifetime of the declared pointer,no other pointer will be used to access the object it points to.
- Limits the effects of [pointer](https://www.intel.com/content/www/us/en/developer/articles/technical/pointer-aliasing-and-vectorization.html) [aliasing](https://stackoverflow.com/questions/98650/what-is-the-strict-aliasing-rule?noredirect=1&lq=1) (?)
- [Source](https://en.wikipedia.org/wiki/Restrict)
- [Examples](https://stackoverflow.com/questions/745870/realistic-usage-of-the-c99-restrict-keyword)

### inline
Integrates the code of the inline function in the place of the call. Faster performance but increased code size.

- [Docs](https://en.cppreference.com/w/c/language/inline)
- [Examples](https://stackoverflow.com/questions/31108159/what-is-the-use-of-the-inline-keyword-in-c)

## The ... parameter
Called variadic functions. Used to allow variable length parameters with unspecified types, e.g. used when not sure about number of parameters and their types.

Example,
```c
#include <stdio.h>
#include <stdarg.h>

int sum(int count, ...) {
  int total, i, temp;
  total = 0;
  va_list args;
  va_start(args, count);
  for(i=0; i<count; i++) {
      temp = va_arg(args, int);
      total += temp;
  }
  va_end(args);
  return total;
}

int main() {
  int numbers[3] = {5, 10, 15};

  // Get summation of all variables of the array
  int sum_of_numbers = sum(3, numbers[0], numbers[1], numbers[2]);
  printf("Sum of the array %d\n", sum_of_numbers);

  // Get summation of last two numbers of the array
  int partial_sum_of_numbers = sum(2, numbers[1], numbers[2]);
  printf("Sum of the last two numbers of the array %d\n", partial_sum_of_numbers);
  return 0;
}
```
- [Source](https://stackoverflow.com/questions/2735587/in-a-c-function-declaration-what-does-as-the-last-parameter-do)

## Function pointers
Pass functions as arguments to be used for callback functions. Examples format is `void (*function)(void,void)` 

To return a function pointer from a function, `int (*ret_func_name(void ret_func_par, void ret_func_par)) (void, void);`

Applications,
- Have array of function pointers to choose a function based on the index.
- Return a function pointer from a function.

Really good guide,  [Guru99](https://www.guru99.com/c-function-pointers.html)

[Docs](https://www.gnu.org/software/c-intro-and-ref/manual/html_node/Function-Pointers.html)

- [What is the use of function pointers?](https://stackoverflow.com/questions/8975208/what-is-the-use-of-function-pointers)
- [What is the point of function pointers?](https://stackoverflow.com/questions/2592137/what-is-the-point-of-function-pointers)

## Compiler optimisations
- Using `-O` flag with, `-O0`, `-O1`, `-O2`, `-O3` being from no optimisation to max optimisation.
    - `-O0` is the default.
- Use `-Os` to optimise for size and `-Oz` to aggressivley optimise for size.
- Using specific keywords like `restrict` or `inline` can also help the compiler figure out how to optimise.

## Macros
Act as code inline substitutions for the specified code. Faster but no type checking, and can lead to weird behaviour for more complex stuff. 

Also see [X macros](https://en.wikipedia.org/wiki/X_macro).

- [Source](https://en.wikibooks.org/wiki/C_Programming/Preprocessor_directives_and_macros)
- [GNU Macros docs](https://gcc.gnu.org/onlinedocs/cpp/Macros.html)
- [Examples](https://stackoverflow.com/questions/9104568/macro-vs-function-in-c)

## Endinaness
C is little endian. Apparent when writing the entire value as a binary in a file (`wb`) and the LSB is written first.

## Flexibility of void*
Pointers of type `void` can be casted and have memory allocated to them for any data type. For example a `void *x` variable can be passed in the function and casted internally to a data type depending on the function. This is good for using function pointers which demand the same definition for each function set to them. Can be used to pass an array to the function. The array type changes depending on the function. Passing the address of a `void*` using a `void**` parameter. Memory and datatype gets allocated depending on the function like so,

```c
*samples = (double*) malloc(total_number_of_samples * sizeof(double));
```

## Bitfields
- [TutorialsPoint](https://www.tutorialspoint.com/cprogramming/c_bit_fields.htm)
- [StackOverflow](https://stackoverflow.com/questions/24933242/when-to-use-bit-fields-in-c)
- [cpp-reference](https://en.cppreference.com/w/cpp/language/bit_field)

## Platform Independent Data Types
Make sure to use types from `stdint.h` like `int8_t` so that the size of the variable is specified and not left to the interpretation of `char`.

## Declaring variables outside `main()`
Use `extern` to declare the variable in the header file that will link main to the source file where it's defined.

## printf() Format Specifiers
[Link](https://en.wikipedia.org/wiki/Printf#Format_specifier)

Format is `%[flag][minimumFieldWidth][.precision]conversionSpecifier` See [this SO answer](https://stackoverflow.com/questions/29919113/e-notation-in-c).

Notable,
- `%e` for scientific notation.
- `%.*` for dynamic precision.

## Pointer Arithmetic
Let's say there's an array with some numbers, which is a pointer to a memory block.

You can take the address of that memory block and increment the size of the data type in the memory block.
```c
int a[2] = { 1, 2 };
void* ptr = &a;
ptr = ptr + sizeof(int);
```

For arrays this would be,

```c
int arr[1]
// is same as
*(arr + 1)
```
The type of pointer tells the compiler how many bytes to move by in each iteration.

## Type Agnostic Functions
This can be accomplished by passing the item count and data size to the function, and use void pointers or casting for the variables or data blocks.

See the [qsort()](https://en.cppreference.com/w/c/algorithm/qsort) function as an example.

Also this [SO question](https://stackoverflow.com/questions/72469867/how-to-make-c-functions-agnostic-to-data-type).

Arithmetic CANNOT be done on `void*`, therefore there can't be type agnostic functions that use data. This is because a void pointer has an undefined size and the
 
## Include Guards
This is using, 
```c
#ifndef GRANDPARENT_H
#define GRANDPARENT_H

struct Foo {
    int member;
};

#endif /* GRANDPARENT_H */
```
An alternative to this is to use `#pragma once` which is not a standard implementation but is widely supported.

## Testing
For testing I use [[Unity]] with LLVM-COV for coverage.

To make any `*alloc()` fail, allocate a really large number like `(size_t) -1` and it will fail. This allows you to test failure conditions.

When handling files, do `FILE* file = fopen(".", "w");` to open a directory to force it to fail to check the failure condition.

Looking at [Tsoding's olive.c testing](https://github.com/tsoding/olive.c/blob/master/test.c), I may not need Unity for testing simple programs.

## Weird Memory Problems
Use Address Sanitisation (ASan) and don't waste your time!!! ASan doesn't work well on Windows so use a command like this on WSL,
```bash
gcc -fsanitize=address -g TestDFTT.c ./dftt.c  -lsndfile -lm -o test.a
```

## Unions

[Reddit explanation](https://www.reddit.com/r/C_Programming/comments/8ryf53/can_someone_explain_unions/)

They take up the same space and represent the value in that memory location for all the values in the union.

## Generic Programming

- [Reddit post](https://www.reddit.com/r/C_Programming/comments/1bgn8is/generic_programming_in_c/)
- [_Generic keyword](https://www.geeksforgeeks.org/c/_generic-keyword-c/)

## Function Attributes

[GCC Docs for this](https://gcc.gnu.org/onlinedocs/gcc-4.7.2/gcc/Function-Attributes.html)

An example is `__attribute__ ((weak)) void function();` where it allows the re-definition of this function, thus allowing function overrides.

## Manipulating Bit Values
In C it is common to have to set and clear bit values, and there are some standard ways to do it.

### Set
Set bit `n` in `x` to 1.
```c
x |= 1 << n
```
The longer form would be `x = x | (1 << n)`. This utilises an OR gate which has the logic of `1 + 1 = 1` and `1 + 0 = 1`.

### Clear
Clear bit `n` in `x` to 0.
```c
x &= ~(1 << n)
```
The longer form would be `x = x & ~(1 << n)`. This utilises an AND gate which has the logic of `1 + 1 = 1` and `1 + 0 = 0`. The ANDed number is inverted which allows all 1s to stay at 1 and the required number will be inverted to a 0.

### Toggle
Toggle bit `n` in `x`.
```c
x ^= 1 << n
```
The longer form would be `x = x ^ (1 << n)`. This utilises an XOR gate which has the logic of `1 + 1 = 0` and `1 + 0 = 1`.

## Bit packing
[Every embedded Engineer should know this trick](https://www.reddit.com/r/embedded/comments/1q8xpxy/every_embedded_engineer_should_know_this_trick/) with [this comment](https://www.reddit.com/r/embedded/comments/1q8xpxy/comment/nyrbbid/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button) showing the non-union way
[Project showcasing this](https://github.com/jhynes94/C_BitPacking)

Using unions with bitfields to pack bits together. Example below,

Replace code like this,
```c
reg |= (1u << 4);                   // turn on party mode
reg &= ~(1u << 3);                  // turn off high brightness
if (reg & (1u << 7)) { ... }        // check factory test mode
```

with this
```c
union {
    uint8_t raw;
    struct {
        uint8_t idle              : 1;  // [0]
        uint8_t low_brightness    : 1;  // [1]
        uint8_t normal_brightness : 1;  // [2]
        uint8_t high_brightness   : 1;  // [3]
        uint8_t party_mode        : 1;  // [4]
        uint8_t debug_mode        : 1;  // [5]
        uint8_t reserved          : 1;  // [6]
        uint8_t factory_test      : 1;  // [7] MSB
    } bits;
} status_reg;

status_reg.bits.party_mode = 1;      // readable!
status_reg.bits.high_brightness = 0;
```

## Debugging
Use `gdb` with a frontend like [gf](https://github.com/nakst/gf). Compile the program with the `-g` flag and run the `gdb`. Once loaded run the program with the `run` command.

Breakpoints are inserted with the `break` command followed by the filename and line number `break main.c:3`. Print variables at the point using `print <var>`.

Use `printf("here")` for a basic look at which line gets executed.

For big loops, can declare a testing variable called `char test` and use `scanf("%c",test)` to pause between each loop iteration and press `Enter` to continue the loop.

Can use `__LINE__` or `__FILE__` for debugging.

Using `__asm__("int3")` you can set a software interrupt. See [Wikipedia](https://en.wikipedia.org/wiki/INT_(x86_instruction)#INT3).

- [GNU 3.11 Options for Debugging Your Program](https://gcc.gnu.org/onlinedocs/gcc/Debugging-Options.html)
- [Guide](https://www.cs.toronto.edu/~krueger/csc209h/tut/gdb_tutorial.html)

## stb-style header only libraries
Based on [stb](https://github.com/nothings/stb) where the function definitions are defined using an implementation macro that gets defined at the top of the file.

## String Views
See Tsoding's string view [repo](https://github.com/tsoding/sv) for an example

## Dynamic Arrays
See Tsoding's [video](https://www.youtube.com/watch?v=95M6V3mZgrI) and make notes on it. This [video](https://www.youtube.com/watch?v=gtk3RZHwJUA) as well shows some interesting dynamic array stuff.

Article on dynamic arrays [dev.to](https://dev.to/pauljlucas/a-simple-dynamic-array-for-c-1k24)
