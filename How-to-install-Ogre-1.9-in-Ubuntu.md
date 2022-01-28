Tested in Ubuntu versions:
- Ubuntu 18.04 LTS
- Ubuntu 20.04 LTS

Install the following dependencies

```bash
sudo apt-get install libgles2-mesa-dev libxt-dev libxaw7-dev nvidia-cg-toolkit libsdl2-dev doxygen cmake libfreetype6-dev libfontconfig1-dev xclip zlibc zlib1g zlib1g-dev zziplib-bin -y pugixml-doc libsdl2-2.0 libsdl2-dev -y libfreeimage-dev doxygen graphviz -y nvidia-cg-toolkit libboost-all-dev libpoco-doc libpoco-dev libtbb-dev libois-1.3.0v5 libois-dev mercurial libboost-all-dev automake cmake libtool libfreetype6-dev libfreeimage-dev libzzip-dev libxrandr-dev libxaw7-dev freeglut3-dev libgl1-mesa-dev libglu1-mesa-dev libxt-dev libpng16-16 nvidia-cg-toolkit libois-dev doxygen graphviz libcppunit-dev mercurial subversion git
```

Download Ogre version 1.9.1

```bash
git clone --depth 1 --branch v1.9.1 https://github.com/OGRECave/ogre.git
```

Navigate into the newly downloaded ogre folder

Make build directory and move into it, stage the installation with cmake
```bash
mkdir build && cd build && cmake ..
```

Determine how many cores your computer has and specify how many cores make should utilize. If you don't know you can check by running: 
```bash
grep -c ^processor /proc/cpuinfo
```

Build with make (takes a while)

```bash
make -j8
```
Note: `j8` is the number of cores you have, determined by the previous step. You should change this flag `-jX` if you have more or less available.

Install the Ogre content into your system directories

```bash
sudo make install
```

Finally, update the cache for the linker in a UNIX environment with libraries found in the paths specified in “/etc/ld.so.conf”.

```bash
sudo ldconfig
```