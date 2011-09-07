## Why CMake?

With CMake one can easily

* generate project files for all supported version of MS VC++
* utilize all CPU cores with jom (a drop-in nmake replacement for parallel builds) to build everything faster

## Why not to use official building system?

One has to use autotools to build gcc version first. On the way you'll get files for MS VC++ build. It takes twice time to build everything.

## How is it done

Once git repo is cloned/updated as well as gtk+ submodule, CMake pulls prerequisites for gtk+ from Fedora MinGW team repository using Maarten Bosmans' script. Then source code archives are downloaded from gnome server and NTFS hard links are created for corresponding CMakeLists.txt files inside of unpacked source code archives. Then some patches are applied.