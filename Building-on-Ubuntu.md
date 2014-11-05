(NOTE: These are the client build instructions. For building just the language components, see [[Serpent LLL Only Build]])

Below are the build instructions for the latest versions of Ubuntu. Older versions or Ubuntu-based distributions like [Linux Mint](http://www.linuxmint.com/) should work very similarly, but they may need updated buildtools.

Note: The best supported platform as of June 2014 is Ubuntu 14.04. Documentation for older versions may be patchy and you are encouraged to update this guide with improvements according to your experiences.

### Table of Contents
- [Install dependencies](#user-content-install-dependencies)
	- [From repositories](#user-content-from-repositories)
		- [Trusty 14.04](#user-content-trusty-1404)
		- [Wheezy 13.04 and Saucy 13.10](#user-content-wheezy-1304-and-saucy-1310)
			- [Web Install Qt version >= 5.2](#user-content-web-install-qt-version--52)
		- [Precise 12.04](#user-content-precise-1204)
- [Compile additional dependencies](#user-content-compile-additional-dependencies)
	- [Cryptopp 5.6.2 (from source)](#user-content-cryptopp-562-from-source)
	- [JSONRPC (from source)](#user-content-jsonrpc-from-source)
	- [Unit tests support](#user-content-unit-tests-support)
- [Choose your source](#user-content-choose-your-source)
- [Build](#user-content-build)
	- [Building Serpent/LLL tools](#user-content-building-serpentlll-tools)
	- [Building the client](#user-content-building-the-client)
- [Start your client](#user-content-start-your-client)

# Install dependencies

Before you can build the source, you need several tools and dependencies for the application to get started.

## From repositories

Before you begin, update your repositories:
```
sudo apt-get update && sudo apt-get upgrade
```

Install the package dependencies. This is slightly different between Ubuntu versions.

### Trusty 14.04 

For the essentials; you need only this if you're only wanting the LLL & Serpent tools:
```
sudo apt-get install build-essential g++-4.8 git cmake libboost-all-dev libleveldb-dev
```

For the main Ethereum library and GUI clients:
```
sudo apt-get install automake unzip libgmp3-dev libgmp-dev libtool yasm libminiupnpc-dev libreadline-dev scons
```

For the NCurses-based GUI:
```
sudo apt-get install libncurses5-dev 
```

For the Qt-based GUIs:
```
sudo apt-get install qtbase5-dev qt5-default qtdeclarative5-dev libqt5webkit5-dev
```

To enable the remote-JavaScript API:
```
sudo apt-get install libcurl4-openssl-dev libjsoncpp-dev libargtable2-dev libboost-test-dev cmake
```

For convenience, here's all the above compacted into a single command:
```
sudo apt-get install build-essential g++-4.8 git cmake libgmp-dev \
libboost-all-dev automake unzip libtool libleveldb-dev yasm libminiupnpc-dev \
libreadline-dev scons libncurses5-dev qtbase5-dev qt5-default qtdeclarative5-dev \
libqt5webkit5-dev \
libcurl4-openssl-dev libjsoncpp-dev libargtable2-dev libboost-test-dev cmake
```

### Wheezy 13.04 and Saucy 13.10

Here the necessary packages are almost the same, however since some dependencies are not available in these releases, the installation is a little different:

```
sudo apt-get install build-essential g++-4.8 git cmake libboost1.53-all-dev # for build
sudo apt-get install libncurses5-dev automake libtool unzip libgmp-dev libleveldb-dev yasm libminiupnpc-dev libreadline-dev scons # for ethereum
sudo apt-get install libcurl4-openssl-dev # for json-rpc serving client
```
#### Web Install Qt version >= 5.2
Qt is for the GUI. It's not needed for the headless build. 
You can download it from their [website](http://qt-project.org/downloads), or use:

```
# For 32-bit:
wget http://download.qt-project.org/official_releases/online_installers/qt-opensource-linux-x86-1.6.0-5-online.run
# For 64-bit:
wget http://download.qt-project.org/official_releases/online_installers/qt-opensource-linux-x64-1.6.0-5-online.run
```

Run with:
```
chmod +x qt-opensource-linux-???-1.6.0-5-online.run
./qt-opensource-linux-???-1.6.0-5-online.run
```
When the installer asks you for the desired version, make sure to install at minimum version 5.2 and not any older version. For the location, put `/opt/Qt`.

To prepare the environment for the new Qt installation (and prevent it using any previous Qt install), we'll tell cmake we prefer this version:
```
export CMAKE_PREFIX_PATH=/opt/Qt/5.*/gcc
```

### Precise 12.04
Pretty problematic building/installation, with plenty of issues. Highly recommended to upgrade to the 14.04 (which is also a LTS version). Still, an intense review (aiming to be complete) of the possible issues can be found in the "[Compatibility Info and Build Tips](https://github.com/ethereum/cpp-ethereum/wiki/Compatibility-Info-and-Build-Tips)" of this wiki. 

Other advises:
For this release we need some backports. See http://www.swiftsoftwaregroup.com/upgrade-gcc-4-7-ubuntu-12-04/ for GCC 4.7, which is required. You will need these PPAs and these libleveldb libraries:
```
sudo apt-add-repository ppa:ubuntu-sdk-team/ppa && sudo apt-add-repository ppa:apokluda/boost1.53
wget http://launchpadlibrarian.net/148520969/libleveldb-dev_1.13.0-1_amd64.deb && wget http://launchpadlibrarian.net/148520968/libleveldb1_1.13.0-1_amd64.deb && sudo dpkg -i libleveldb*1.13.0-1*deb
```
More info in the "[Compatibility Info and Build Tips](https://github.com/ethereum/cpp-ethereum/wiki/Compatibility-Info-and-Build-Tips)" of this wiki. 

# Compile additional dependencies

## Cryptopp 5.6.2 (from source)

*NOT NEEDED IF YOU JUST WANT SERPENT/LLL TOOLS*

You'll need to grab, build, and install the latest Crypto++ library. Note that even on Ubuntu 14.04, ubuntu package for `libcrypto++-dev` has Crypto++ v5.6.1 only. You definitely need 5.6.2.

Install cryptopp from https://github.com/mmoss/cryptopp and build it with SCons:
```
git clone https://github.com/mmoss/cryptopp.git
cd cryptopp
sudo scons --shared --prefix=/usr
cd ..
```

## JSONRPC (from source)

*NOT NEEDED IF YOU JUST WANT SERPENT/LLL TOOLS*

*REQUIRED FOR ALETHZERO*

To enable the remote-JavaScript API functionality, you must have the JSON-RPC library installed.

If you have jsonrpc-cpp installed and have issues with building. Please remove jsonrpc-cpp library and follow this steps again:

```
git clone https://github.com/cinemast/libjson-rpc-cpp
cd libjson-rpc-cpp
git reset --hard d7b561eb48360ed031c2096ee9a4e1a4a6a7f360
mkdir -p build
cd build
cmake .. && make
sudo make install   #Not required, but makes it easier to use
sudo ldconfig       #only required for linux
cd ../../
```

To test this is working after you launched `eth`, check the coinbase with cURL:
```
curl -X POST --data '{"jsonrpc": "2.0","method": "coinbase","params": null,"id": 1}' http://localhost:8080
```

## Unit tests support

*NOT NEEDED IF YOU JUST WANT SERPENT/LLL TOOLS*

To enable support for the common Ethereum unit tests (CEUT), clone the tests repository into the same path as cpp-ethereum and checkout the develop branch:

```
git clone https://github.com/ethereum/tests
cd tests
git checkout develop
cd ..
```

# Choose your source

First grab/unpack the sources. If you want to build the latest version, clone the repository:
```
git clone https://github.com/ethereum/cpp-ethereum
cd cpp-ethereum
git checkout develop
```

If you have a prepackaged source distribution from code.ethereum.org, then simply unpack:
```
tar xjf cpp-ethereum-<version>.tar.bz2
cd cpp-ethereum-<version>
```

# Build

You can decide to either build just the serpent/lll tools or the full client.

## Building Serpent/LLL tools

*IF YOU JUST WANT SERPENT/LLL TOOLS:*

Create and configure the build environment and the build inside the cpp-ethereum directory:
```
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DLANGUAGES=1 && make
```

## Building the client
*NOT NEEDED IF YOU JUST WANT SERPENT/LLL TOOLS*

If you want to build the full client, first create the build directory:
```
mkdir build
cd build
```

Then run cmake and make:
```
cmake .. -DCMAKE_BUILD_TYPE=Release && make
```

If you're not interested in the GUI parts of Ethereum, then you can compile the command line interface (CLI) client with a headless build:
```
cmake .. -DCMAKE_BUILD_TYPE=Release -DHEADLESS=1 && make
```

If you do a headless build, there's no need to install the Qt dependencies mentioned earlier.

If later, you change your mind and you want to build the full version with the GUI, use:
```
cmake .. -DCMAKE_BUILD_TYPE=Release -DHEADLESS=0 && make
```

To build a debug build, exchange `Release` for `Debug`:
```
cmake .. -DCMAKE_BUILD_TYPE=Debug && make
```

VM tracing (useful for cross-implementation VM debugging) and additional run-time checks can be enabled with the `VMTRACE` and `PARANOIA` flags:
```
cmake .. -DCMAKE_BUILD_TYPE=Debug -DVMTRACE=1 -DPARANOIA=1 && make
```

# Start your client

Command line interface client (see [[Using Ethereum CLI Client]]):

```
cd ~/cpp-ethereum/build/eth
./eth
```

Once done, you might then [[Configure a Server]] and start a [[Local Test Net]].

Start AlethZero to run the experimental Ethereum GUI client (also see [[Using AlethZero]]).

```
cd ~/cpp-ethereum/build/alethzero
./alethzero
```
If you're updating from a previous version and you find you get errors when running, delete your old block chain before restarting:

```
rm -rf ~/.ethereum
```