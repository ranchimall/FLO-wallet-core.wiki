
# Build guide (for Linux): FLO Core wallet
**NOTE:** Check `doc/build-unix.md` for documentation

## OS Setup

Update Linux:
```
sudo apt-get update
sudo apt-get dist-upgrade
```

## Install the Dependencies 
Build requirements:
```
sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils
```
Install all boost development packages with:
```
sudo apt-get install libboost-all-dev
```
BerkeleyDB is required for the wallet.
For Ubuntu only: db4.8 packages are available [here](https://launchpad.net/~bitcoin/+archive/ubuntu/bitcoin). You can add the repository and install using the following commands:
```
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:bitcoin/bitcoin
```
```
sudo apt-get update
sudo apt-get install libdb4.8-dev libdb4.8++-dev
```
Ubuntu and Debian have their own libdb-dev and libdb++-dev packages, but these will install BerkeleyDB 5.1 or later, which break binary wallet compatibility with the distributed executables which are based on BerkeleyDB 4.8. If you do not care about wallet compatibility, pass `--with-incompatible-bdb` to configure.
_Optional_ (see `--with-miniupnpc` and `--enable-upnp-default`):
```
sudo apt-get install libminiupnpc-dev
```
ZMQ dependencies (provides ZMQ API 4.x):
```
sudo apt-get install libzmq3-dev
```
If you want to build `flo-qt`, make sure that the required packages for Qt development are installed.
```
sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler
```
libqrencode _(optional)_ can be installed with:
```
sudo apt-get install libqrencode-dev
```
Once these are installed, they will be found by config and a `flo-qt` executable will be built by default.

## Installing FLO Core Wallet
Clone the FLO Core from a GitHub repository using git:
```
git clone git://github.com/ranchimall/FLO-wallet-core.git flo
```
Build the code
```
cd flo
./autogen.sh
./configure
make
make install
```
if the above code **fails** try using `sudo`. ie,
```
sudo make
sudo make install
```
This will build `flo-qt` as well if the dependencies are met. 
