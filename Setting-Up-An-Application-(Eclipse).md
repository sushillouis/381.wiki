This tutorial will cover the necessary steps to create and compile a project using Ogre3D Rendering Engine and associated libraries.

Here is the [video tutorial](https://www.youtube.com/watch?v=S-jU5LNgZik) for these steps.  

[![supplementary video](https://img.youtube.com/vi/S-jU5LNgZik/maxresdefault.jpg)](https://www.youtube.com/watch?v=S-jU5LNgZik)

## Prerequisites

Before proceeding to further steps you should verify your environment matches the following. *If you are using the ECC machines or a provided VM these should be installed already.*

* You are working in a LinuxOS
* Ogre (1.9.1) is installed
* Eclipse IDE is installed (possibly without CDT Tools)
* GCC and cmake is installed

## Installing Eclipse CDT tools

> You might already have Eclipse CDT tools installed so this step is optional if you have already verified CDT tools is installed.

[Eclipse CDT (C/C++ Development Tooling)](https://www.eclipse.org/cdt/) is a set of Ecplise plugins that provide C and C++ extensions to Eclipse.

To install CDT:
* Open Eclipse
* Navigate to the `Help` option and Click `Marketplace`
* Search "CDT"
* Look for the Official Eclipse CDT plugin "Ecplise C/C++ IDE CDT X.XX (202X-XX)"
* Click `Install`

# Creating a New C/C++ Project Folder
- Click File New
- Select `C++ Project`
- Click `[Next]`
    - Option Project name: `Project`
    - Option Executable: `Managed C/C++ Project`
    - Option Toolchains: `Linux GCC`
- Click `[Next]`
    - Option Make sure `Debug` and `Release` are checked
- Click `[Finish]`
    - Open Perspective (if prompted)

### Create `src` and `inc` folders in project folder
- Right click on your project folder
     - Hover over `New`
     - Select `Folder`

### Add the required configuration files 

Clone `resource.cfg` and `plugin.cfg` config files into your project root directory. We provide these configurations in our [tutorial source code](https://github.com/sushillouis/381/tree/main/tutorials/intro) and the necessary resources vary from project to project.

Ogre also provides examples of these, found in the Ogre install here:
```
/usr/local/share/OGRE/
```

### Add your source code to the `src` and `inc` folders
- For example you can find .cpp and .h files to use from the initial tutorial [Ogre Basic Tutorial Introduction](https://github.com/sushillouis/381/wiki/Basic-Tutorial-Introduction).

# Setting the project settings

* Navigate to your project ->`Properties`->`C/C++ Build`->`Settings`  

* Set `Configuration` to `[All configurations]`

* Select `Includes` under `GCC C++ Compiler`

* Add the following `Include paths (-l)`
   * `"${workspace_loc:/${ProjName}/inc}"`
   * `/usr/local/include/OGRE`
   * `/usr/local/include/OGRE/Overlay`
   * `/usr/include/ois`

- Select `Libraries` under `GCC C++ Linker`

- Add the following `Libraries (-l)`
   * `OgreMain`
   * `OgreOverlay`
   * `OIS`
   * `boost_system`

- Add the following `Library search path (-L)`  
   * `/usr/local/lib`
   * `/usr/lib/x86_64-linux-gnu`

### Build and Run

## Next
[Ogre Basic Tutorial Intro](https://github.com/sushillouis/381/wiki/Basic-Tutorial-Introduction)