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

This script assumes that you will have source code in a `src` directory and header files in a `inc` directory! If there are no .cpp files in `src` the cmake command will fail so either add in a simple "hello world" program or get the code for one of the tutorials/assignments first! **Additionally the paths in to your resources.cfg file will need to point to the parent directory (..) instead of the current directory (.)**

It is customary to create a new folder called `build` where all of the files CMake creates (including your executable) can live. 
**Please make sure you don't submit this folder!!**

If you haven't yet create a new folder called build. Then from within that folder run: 
```sh
cmake .. # Creates a makefile for our project
make # Compile the program!
```

You should now be able to run your program (which should be named as0!)

## Visual Studio Code Integration (optional)

With VSCode open, go to the extension tab on the left, search for C++ and select the C/C++ Extension Pack:

![With VSCode open, go to the extension tab on the left, search for C++ and select the C/C++ Extension Pack](https://raw.githubusercontent.com/sushillouis/381/main/tutorials/VSCode0.PNG)

On this page click install:

![On this page click install](https://raw.githubusercontent.com/sushillouis/381/main/tutorials/VSCode1.PNG)

After it has been installed make sure you restart VSCode! Then open your project with a CMakeLists.txt file in it... It should ask if you would like to configure the project in the bottom right:

![It should ask if you would like to configure the project in the bottom right](https://raw.githubusercontent.com/sushillouis/381/main/tutorials/VSCode2.PNG)

Once you click yes, it will bring up a list of the compilers installed on your machine... It shouldn't really matter which one you select, but prefer newer version of GCC:

![Once you click yes, it will bring up a list of the compilers installed on your machine... It shouldn't really matter which one you select, but prefer newer version of GCC:](https://raw.githubusercontent.com/sushillouis/381/main/tutorials/VSCode3.PNG)

You should now be able to use VSCode to build and run your project. In the blue bar which runs along the bottom of the screen, there should now be build, debug, and run buttons available: 

![There should now be build, debug, and run buttons available](https://raw.githubusercontent.com/sushillouis/381/main/tutorials/VSCode4.PNG)

## Next
[Ogre Basic Tutorial Intro](https://github.com/sushillouis/381/wiki/Basic-Tutorial-Introduction)