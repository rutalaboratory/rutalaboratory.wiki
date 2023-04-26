# Installing Fictrac

### Installing on Ubuntu 18 using FlyCap (as opposed to Spinnaker)

- install vcpkg

```bash
$ git clone https://github.com/microsoft/vcpkg
$ ./vcpkg/bootstrap-vcpkg.sh
```

- use vcpkg to install other dependencies
    - Go into the directory `/vcpkg/` and you’ll see an executable called vcpkg. Call the following command

```bash
./vcpkg install nlopt:x64-linux boost-asio:x64-linux
```

- Navigate back to the home directory (`cd ..`)
- Download fictrac

```bash
git clone https://github.com/rjdmoore/fictrac.git
cd fictrac
mkdir build
cd build
```

- In the build folder,

```bash
cmake -D CMAKE_TOOLCHAIN_FILE=~/vcpkg/scripts/buildsystems/vcpkg.cmake -D PGR_USB2=ON -D PGR_DIR="/usr/bin/FlyCap2" ..
```

```bash
sudo cmake -D CMAKE_TOOLCHAIN_FILE=~/vcpkg/scripts/buildsystems/vcpkg.cmake -D PGR_USB2=ON -D PGR_DIR=/usr/bin/flycap ..
```

### Jan 17 2023 - building on my system

- Ran this configuration command…

```
sudo cmake -G "Unix Makefiles" -D CMAKE_CXX_COMPILER=/usr/bin/g++ -D CMAKE_C_COMPILER=/usr/bin/gcc -D CMAKE_TOOLCHAIN_FILE=~/vcpkg/scripts/buildsystems/vcpkg.cmake -D PGR_USB3=ON -D PGR_DIR="/opt/spinnaker/bin" ..
```

- I repeatedly got the following error…

```
CMake Error at CMakeLists.txt:2 (project):
  Generator

    Unix Makefiles

  does not support platform specification, but platform

    x64

  was specified.

CMake Error: CMAKE_C_COMPILER not set, after EnableLanguage
CMake Error: CMAKE_CXX_COMPILER not set, after EnableLanguage
-- Configuring incomplete, errors occurred!
See also "/home/mark/repositories/fictrac/build/CMakeFiles/CMakeOutput.log".
```

- This was because I had erroneously included `-A x64` in an earlier cli configuration step. My new input only worked once I had deleted the fictrac directory and downloaded it again. ************************************************************************************************this tells me that even if a cmake configuration step fails, it can cache information that can doody up your next steps!!************************************************************************************************