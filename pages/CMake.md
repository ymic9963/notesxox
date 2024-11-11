## General
- **CMake** or **Cross Make**, is a build tool for building software, commonly for C/C++. It translates the CMake markup language into the a build language like [[Make]] and [[ninja]].
- **NOT** case sensitive.
- Default file name is `CMakeLists.txt`.
- GNU Autotools is also used instead of CMake sometimes but CMake is better!
-
- ## CMake Options
- `-S <path-to-source>`: Path to root directory of the CMake project to build.
- `-B <path-to-build>`: Path to directory which CMake will use as the root of build directory. If the directory doesn't already exist CMake will make it.
- `-G"My Generator"` or `-GMyGenerator`: Used to select a generator, `make` is used by default.
- [Source](https://cmake.org/cmake/help/latest/manual/cmake.1.html)
-
- ## Using CMake
- `cmake -S . -B build`: Uses the current directory as source, and build at `/build`.
- `cmake --build build`: To build the files in the `/build` directory with the currently used build tool.
-
- ## Picking a generator
- Can have several build directories.
- Can can set the environment variable `CMAKE_GENERATOR` to control the default generator (CMake 3.15+).
- `make -j2` will let `make` run in parallel, while `ninja` will automatically run in parallel. Can use `cmake --build . -j2` command in recent versions of CMake.
- [Docs](https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html)
-
- ## Checking Version
- All projects should start with a minimum version using,
  
  ```
  cmake_minimum_required(VERSION 3.7...3.29)
  ```
- `cmake_minimum_required()` sets the minimum required CMake version. It checks if it's between 3.7 and 3.29, if it's not then it reports an error.
- ```
  if(${CMAKE_VERSION} VERSION_LESS 3.12)
      cmake_policy(VERSION ${CMAKE_MAJOR_VERSION}.${CMAKE_MINOR_VERSION})
  endif()
  ```
- The if statement checks if current version is 3.12, and if its not then it sets it to the currently installed version.
- [Docs](https://cmake.org/cmake/help/latest/command/cmake_minimum_required.html)
-
- ## Setting up a project
- Can just have `project(projName)` but there's also other options,
- ```
  project(CMake-Test  VERSION 1.0 
                      DESCRIPTION "Testing CMake in this project!" 
                      LANGUAGES C)
  ```
- Then the project should be defined using `project`.
- [Docs](https://cmake.org/cmake/help/latest/command/project.html)
-
- ## Adding/Creating executable
- Can add/create an executable using,
  ```
  add_executable(test main.c other1.c header.h)
  ```
- Then can use,
  ```
  cmake -S . -B build
  cmake --build build
  ```
  to build the `text.exe` executable from the location of the `CMakeLists.txt`, i.e. the source directory.
-
- #### Project Structure so far
- Steps so far have been with all source and header files being in the same directory. The structure is as follows,
- ```
  project
  |   CMakeLists.txt
  |   main.c
  |
  \---inc
          CMakeLists.txt
          header.h
          other1.c
  ```
- With `project/CMakeLists.txt` containing,
  ```
  cmake_minimum_required(VERSION 3.7...3.29.2)
  
  project(CMake-Test  VERSION 1.0 
                      DESCRIPTION "Testing CMake in this project!" 
                      LANGUAGES C)
  
  add_subdirectory(inc)
  add_executable(test main.c)
  target_link_libraries(test PUBLIC inc)
  target_include_directories(test PUBLIC inc)
  ```
  This creates the project and adds the `inc/` subdirectory, adds the executable, links the executable to the library in the directory, and includes the directory for `main.c`.
- File `project/inc/CMakeLists.txt` contains only `add_library(inc other1.c)`.
-
- ## Adding Subdirectories
- ### Method 1
- ```
  cmake_minimum_required(VERSION 3.7...3.29.2)
  
  project(CMake-Test  VERSION 1.0 
                      DESCRIPTION "Testing CMake in this project!" 
                      LANGUAGES C)
  
  include_directories(
          ${PROJECT_SOURCE_DIR}/inc
          ${PROJECT_SOURCE_DIR}/src
  )
  
  
  file(GLOB all_SRCS
          "${PROJECT_SOURCE_DIR}/*.c"
          "${PROJECT_SOURCE_DIR}/*.h"        
          "${PROJECT_SOURCE_DIR}/*.cpp"
          "${PROJECT_SOURCE_DIR}/*.hpp"
          "${PROJECT_SOURCE_DIR}/inc/*.h"
          "${PROJECT_SOURCE_DIR}/inc/*.hpp"
          "${PROJECT_SOURCE_DIR}/src/*.cpp"
          "${PROJECT_SOURCE_DIR}/src/*.c"
          )
  
  add_executable(test ${all_SRCS})
  ```
- Method 1 uses a single `CMakeLists.txt` in the main project directory. It works regardless of where `main.c` is in the project.
-
- ### Method 2
- ```
  cmake_minimum_required(VERSION 3.7...3.29.2)
  
  project(CMake-Test  VERSION 1.0 
                      DESCRIPTION "Testing CMake in this project!" 
                      LANGUAGES C)
  
  add_subdirectory(src)
  add_executable(test main.c)
  target_link_libraries(test PUBLIC src)
  target_include_directories(test PUBLIC inc)
  ```
- Method 2 uses two `CMakeLists.txt`, one in the main project directory and one in the `/src` which contains,
  
  ```
  include_directories(../inc)
  add_library(src other1.c)
  ```
- [Source](https://stackoverflow.com/questions/8304190/cmake-with-include-and-source-paths-basic-setup)
-
- ### Typical Personal Project Structure
- ```
  project
  |   CMakeLists.txt
  |   main.c
  |
  +---inc
  |       header.h
  |
  \---src
          CMakeLists.txt
          other1.c
  ```
- Using Method 2, project should be structured as shown above.
- Method 1 would not require the `src/CMakeLists.txt` file.
- This will probably change as I continue to understand C/C++ dev...
-
- ## Adding a library
- Used `libsndfile`,
- ```
  cmake_minimum_required(VERSION 3.7...3.29.2)
  
  project(CMake-Test  VERSION 1.0 
                      DESCRIPTION "Testing CMake in this project!" 
                      LANGUAGES C)
  
  find_package(SndFile REQUIRED)
  add_subdirectory(src)
  add_executable(test main.c)
  target_link_libraries(test 
                          PUBLIC src
                          PRIVATE SndFile::sndfile)
  target_include_directories(test PUBLIC inc)
  ```
  Using `find_package()` and by linking the libraries, the library header file can be included in main!#
- This is only the case if the library is installed.
-
- ## Installing
- ```
  cmake --build build --target install
  cmake --install build # CMake 3.15+ only
  ```
- Installs the library to the `\usr` directories as specified.
- [Docs](https://cmake.org/cmake/help/latest/manual/cmake.1.html#install-a-project)
-
- ## Debugging
- Use `cmake --trace` to print every in detail what happens when building the project.
- Can be file-specific with `--trace-source="filename"`
-
- ## Sources
- [Introduction to Modern CMake](https://cliutils.gitlab.io/modern-cmake/)
- [CMake Tutorial](https://cmake.org/cmake/help/book/mastering-cmake/cmake/Help/guide/tutorial/index.html#)
- [CMake Tutorial](https://medium.com/@onur.dundar1/cmake-tutorial-585dd180109b)
- (Book) Professional CMake - A Practical Guide by Craig Scott
-
- ## More info
- Better explanation of building executables [here](https://cmakebyexample.dev/build-executable/)