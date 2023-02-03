Tested in Ubuntu versions:
- Ubuntu 18.04 LTS
- Ubuntu 20.04 LTS

Install the following dependencies

```bash
sudo apt-get install automake cmake cmake doxygen doxygen doxygen freeglut3-dev git graphviz graphviz libboost-all-dev libboost-all-dev libcppunit-dev libfontconfig1-dev libfreeimage-dev libfreeimage-dev libfreetype6-dev libfreetype6-dev libgl1-mesa-dev libgles2-mesa-dev libglu1-mesa-dev libois-1.3.0v5 libois-dev libois-dev libpng16-16 libpoco-dev libpoco-doc libsdl2-2.0 libsdl2-dev libsdl2-dev libtbb-dev libtool libxaw7-dev libxaw7-dev libxrandr-dev libxt-dev libxt-dev libzzip-dev mercurial mercurial ninja-build nvidia-cg-toolkit nvidia-cg-toolkit nvidia-cg-toolkit pugixml-doc subversion xclip zlib1g zlib1g-dev zziplib-bin -y 
```

Download Ogre version 1.9.1

```bash
git clone --depth 1 --branch v1.9.1 https://github.com/OGRECave/ogre.git
```

Navigate into the newly downloaded ogre folder

Make build directory and move into it, stage the installation with cmake
```bash
mkdir build && cd build && cmake -G "Ninja" -DOGRE_BUILD_SAMPLES=off ..
```

Build with ninja, which is similar to make but multi-threaded by default! (takes a while)

```bash
ninja
```

Install the Ogre content into your system directories

```bash
sudo ninja install
```

Finally, update the cache for the linker in a UNIX environment with libraries found in the paths specified in “/etc/ld.so.conf”.

```bash
sudo ldconfig
```