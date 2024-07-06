## General
- **CMake** or **Cross Make**, is a build tool for building software, commonly for C/C++. It translates the CMake markup language into the a build language like [[Make]] and [[ninja]].
- **NOT** case sensitive.
- Default file name is `CMakeLists.txt`.
- GNU Autotools is also used instead of CMake sometimes but CMake is better!
-
- ## CMake Options
- `-S <path-to-source>`: Path to root directory of the CMake project to build.
- `-B <path-to-build>`: Path to directory which CMake will use as the root of build directory. If the directory doesn't already exist CMake will make it.
- [Source](https://cmake.org/cmake/help/latest/manual/cmake.1.html)
-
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
- ```
  project(CMake-Test  VERSION 1.0 
                      DESCRIPTION "Testing CMake in this project!" 
                      LANGUAGES C)
  ```
- Then the project should be defined using `project`
- [Docs](https://cmake.org/cmake/help/latest/command/project.html)
-
-
- ## Sources
- [Introduction to Modern CMake](https://cliutils.gitlab.io/modern-cmake/)
-