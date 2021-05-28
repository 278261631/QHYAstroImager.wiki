Welcome to the QHYAstroImager wiki!

## Qt versions 
### version check 

    qmake -v

you may need to install qtchooser to use different version of Qt

    sudo apt install qtchooser 

example

    sudo nano /usr/lib/x86_64-linux-gnu/qt-default/qtchooser/default.conf

then type Qt path  
using https://download.qt.io/archive/qt/5.14/5.14.1/

    /home/path/Qt5.14.1/5.14.1/gcc_64/bin
    /home/path/Qt5.14.1/5.14.1/gcc_64/lib


## Qt5 cmake package

cmake may can not find these files

    Qt5Config.cmake
    qt5-config.cmake

one way to solve this is add -DCMAKE_PREFIX_PATH to cmake command

    cmake -DCMAKE_PREFIX_PATH="/home/path/Qt5.14.1/5.14.1/gcc_64/" ../..

## C++ error -Wnull-dereference -Wduplicated-branches

according to https://askubuntu.com/questions/781972/how-can-i-update-gcc-5-3-to-6-1
but gcc-6 is not enough!

    sudo add-apt-repository ppa:ubuntu-toolchain-r/test
    sudo apt update
    sudo apt install gcc-7

    sudo apt install g++-7
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 70 --slave /usr/bin/g++ g++ /usr/bin/g++-7


## Windows CMake

show where CMake find packages

    set(CMAKE_FIND_DEBUG_MODE 1) 
https://github.com/278261631/QHYAstroImager/wiki/Home/_history
* CMAKE_MODULE_PATH  is not tested for now