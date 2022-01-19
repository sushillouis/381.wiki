This tutorial will cover the necessary steps to create and compile a project using Ogre3D Rendering Engine and associated libraries.

Here is the [video tutorial](https://www.youtube.com/watch?v=S-jU5LNgZik) for these steps.  

[![supplementary video](https://img.youtube.com/vi/S-jU5LNgZik/maxresdefault.jpg)](https://www.youtube.com/watch?v=S-jU5LNgZik)

## Prerequisites

Before proceeding to further steps you should verify your environment matches the following. *If you are using the ECC machines or a provided VM these should be installed already.*

* You are working in a LinuxOS
* Ogre (1.9.1) is installed
* Eclipse IDE is installed with CDT Tools
* GCC and cmake is installed

## Setting up an C++ Project Using Ogre Libraries in Eclipse IDE

1. Create new C/C++ project folder
    - Click File New
    - Select `C++ Project`
    - Click `[Next]`
        - Option Project name: `Project`
        - Option Executable: `Empty Project`
        - Option Toolchains: `Linux GCC`
    - Click `[Next]`
        - Option Make sure `Debug` and `Release` are checked
    - Click `[Finish]`
        - Open Perspective (if prompted)

2. Create `src` and `inc` folders in project folder
    - Right click on your project folder
        - Hover over `New`
        - Select `Folder`

3. Add your source code to the `src` and `inc` folders
    - For example you can use the [intro tutorial source code located here.](https://github.com/sushillouis/381/tree/main/tutorials/intro)
4. Set the project properties
    - Right click on your project folder
    - Click `Properties`
    - Drop down `C/C++ Build`
        - Select `Settings`
            - Set `Configuration` to `[All configurations]`
            - Select `Includes` under `GCC C++ Compiler`
            - Add the following `Include paths (-l)`
                - `"${workspace_loc:/${ProjName}/inc}"`
                - `/usr/local/include/OGRE`
                - `/usr/local/include/OGRE/Overlay`
                - `/usr/include/ois`
            - Select `Libraries` under `GCC C++ Linker`
            - Add the following `Libraries (-l)`
```
                + OgreMain
                + OgreOverlay
                + OIS
                + boost_system 
```
            - Add the following `Library search path (-L)`
                - `/usr/local/lib`
                - `/usr/lib/x86_64-linux-gnu`

5. Clone `resource.cfg` and `plugin.cfg` config files into your project root directory
    - /usr/local/share/OGRE/resource.cfg
    - /usr/local/share/OGRE/plugin.cfg
6. Build and Run