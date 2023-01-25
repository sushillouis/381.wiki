[Visual Studio Code]: https://code.visualstudio.com/

This tutorial will cover the necessary steps to create and compile a project using Ogre3D Rendering Engine and associated libraries using CMake as our build system.

## Prerequisites

Before proceeding to further steps you should verify your environment matches the following. *If you are using the ECC machines or a provided VM these should be installed already.*

* You are working in a LinuxOS
* Ogre (1.9.1) is installed
* GCC and cmake is installed
* [Visual Studio Code] (or another text editor of your preference)

## Setup

You will need to create a new file in your project directory called CMakeLists.txt with the following contents:
```cmake
# Specify that this is a C++ project!
cmake_minimum_required(VERSION 3.8)
project(CS381 LANGUAGES CXX)

# Find the libraries we are using
set(CMAKE_MODULE_PATH "/usr/local/lib/OGRE/cmake")
find_package(OGRE)
find_package(OIS)

# Create our executable and set all of its libraries
file(GLOB sources "src/*.cpp" "src/*.c") # Any .cpp or .c file in src will be compiled!
add_executable(as0 ${sources})
target_include_directories (as0 PUBLIC "inc/" ${OGRE_INCLUDE_DIRS} ${OGRE_Overlay_INCLUDE_DIR} ${OIS_INCLUDE_DIRS})
target_link_libraries(as0 ${OGRE_LIBRARY} ${OGRE_Overlay_LIBRARY} ${OIS_LIBRARY})

# Copy the CFG files into our build directory
configure_file(plugins.cfg plugins.cfg COPYONLY)
configure_file(resources.cfg resources.cfg COPYONLY)
```

**Additionally the paths in to your resources.cfg file will need to point to the parent directory (..) instead of the current directory (.)**

## Compilation

It is customary to create a new folder called `build` where all of the files CMake creates (including your executable) can live. 
**Please make sure you don't submit this folder!!**

If you haven't yet create a new folder called build. Then from within that folder run: 
```sh
cmake .. # Creates a makefile for our project
make # Compile the program!
```

You should now be able to run your program (which should be named as0!)

## Next
[Ogre Basic Tutorial Intro](https://github.com/sushillouis/381/wiki/Basic-Tutorial-Introduction)