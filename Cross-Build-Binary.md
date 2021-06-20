
# Cross-compile and Build binaries
Cross-compile and build binaries for other OS from Linux

First, install the general dependencies:
```
sudo apt-get install build-essential libtool autotools-dev automake pkg-config bsdmainutils curl
```
**Note:** Also install all dependencies mentioned [here](Build-Unix), if not done already.

Follow the steps given below to cross-compile and generate binaries for respective OS. The binaries will be generated at the following locations: 
- `flo-cli`, `flo-tx` ,`flod`  in `src/`
- `flo-qt` in `src/qt/`

# Windows

## Building for 64-bit Windows
To build executables for Windows 64-bit, install the following dependencies:
```
sudo apt-get install g++-mingw-w64-x86-64 mingw-w64-x86-64-dev
```
Then build using:
```
cd depends
make HOST=x86_64-w64-mingw32
cd ..
./autogen.sh
./configure --prefix=`pwd`/depends/x86_64-w64-mingw32
make clean
make
```

## Building for 32-bit Windows
To build executables for Windows 32-bit, install the following dependencies:
```
sudo apt-get install g++-mingw-w64-i686 mingw-w64-i686-dev 
```
Then build using:
```
cd depends
make HOST=i686-w64-mingw32
cd ..
./autogen.sh
./configure --prefix=`pwd`/depends/i686-w64-mingw32
make clean
make
```

# Linux

## Building for 32-bit Linux
To build executables for Linux 32-bit, install the following dependencies:
```
sudo apt-get install gcc-multilib g++-multilib
```
Then build using:
```
cd depends
make HOST=i686-pc-linux-gnu
cd ..
./autogen.sh
./configure --prefix=`pwd`/depends/i686-pc-linux-gnu
make clean
make
```

## Building for 64-bit Linux
To build executables for Linux 64-bit, install the following dependencies:
```
sudo apt-get install gcc-multilib g++-multilib
```
Then build using:
```
cd depends
make HOST=x86_64-pc-linux-gnu
cd ..
./autogen.sh
./configure --prefix=`pwd`/depends/x86_64-pc-linux-gnu
make clean
make
```