**(NOTE: As of December, 14th these are documentations for the develop branch of cpp-ethereum and the upcoming master branch. We are changing the build process, and fixing any errors on the way.)**

Below are the build instructions for the latest versions of Ubuntu. The best supported platform as of December 2014 is Ubuntu 14.04, 64 bit. All our tests are done with this version. Community contributions for other versions are welcome!

# Install from PPA

For the latest development snapshot, both `ppa:ethereum/ethereum` and `ppa:ethereum/ethereum-dev` are needed. If you want the stable version from the last PoC release, simply omit the `-dev` one.

```
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:ethereum/ethereum
sudo add-apt-repository ppa:ethereum/ethereum-dev
sudo apt-get update
sudo apt-get install ethereum
```
Run `alethzero` for the GUI, `eth` for the CLI or `neth` for the ncurses interface.

# Building for Ubuntu 14.04, 64 bit

## Install dependencies

Before you can build the source, you need several tools and dependencies for the application to get started.

Before you begin, update your repositories:
```
sudo apt-get update && sudo apt-get upgrade
```

You'll need to install the following develop packages.

```
sudo apt-get install build-essential g++-4.8 git cmake libboost-all-dev
sudo apt-get install automake unzip libgmp-dev libtool libleveldb-dev yasm libminiupnpc-dev libreadline-dev scons
sudo apt-get install libncurses5-dev libcurl4-openssl-dev wget
sudo apt-get install qtbase5-dev qt5-default qtdeclarative5-dev libqt5webkit5-dev
sudo apt-get install libjsoncpp-dev libargtable2-dev
```

Not all packages are provided in the main Ubuntu repository, those you'll get from the Ethereum PPA:
```
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:ethereum/ethereum
sudo add-apt-repository ppa:ethereum/ethereum-dev
sudo apt-get update
sudo apt-get install libcryptopp-dev libjson-rpc-cpp-dev
```

## Choose your source

First grab/unpack the sources. If you want to build the latest version, clone the repository:

```
git clone https://github.com/ethereum/cpp-ethereum
cd cpp-ethereum
git checkout develop 
```

If you have a prepackaged source distribution, then simply unpack:
```
tar xjf cpp-ethereum-<version>.tar.bz2
cd cpp-ethereum-<version>
```

## Build

Create and configure the build environment and the build inside the cpp-ethereum directory:
```
mkdir build
cd build
cmake ..
```

Optional: You can configure the build in several ways by passing parameters to the cmake command above:
```
cmake .. -DCMAKE_BUILD_TYPE=Release # Compile without debugging support, enable Compiler optimizations
cmake .. -DCMAKE_BUILD_TYPE=Debug -DVMTRACE=1 -DPARANOIA=1 && make # VM tracing (useful for cross-implementation VM debugging) and additional run-time checks can be enabled
```


Now, build the full source tree: 
```
make
```

## Start your client

Command line interface client (see [[Using Ethereum CLI Client]]):

```
cd ~/cpp-ethereum/build/eth
./eth
```

Once done, you might then [[Configure a Server]] and start a [[Local Test Net]].

Optional: To test that the JSON RPC interface is working after you launched `eth`, check the coinbase with cURL:
```
curl -X POST --data '{"jsonrpc": "2.0","method": "coinbase","params": null,"id": 1}' http://localhost:8080
```


Start AlethZero to run the experimental Ethereum GUI client (also see [[Using AlethZero]]).

```
cd ~/cpp-ethereum/build/alethzero
./alethzero
```
If you're updating from a previous version and you find you get errors when running, delete your old block chain before restarting:

```
rm -rf ~/.ethereum
```

Optional: To enable support for the common Ethereum unit tests (CEUT), clone the tests repository into the same path as cpp-ethereum and checkout the develop branch:

```
git clone https://github.com/ethereum/tests
cd tests
git checkout develop
cd ..
```



# Instructions for other versions


**As of December 2014, we have changed the build system. The following instructions are untested. We welcome any contributions to verify or enhance the build process for these versions.**

## Wheezy 13.04 and Saucy 13.10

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

## Precise 12.04
Pretty problematic building/installation, with plenty of issues. Highly recommended to upgrade to the 14.04 (which is also a LTS version). Still, an intense review (aiming to be complete) of the possible issues can be found in the "[Compatibility Info and Build Tips](https://github.com/ethereum/cpp-ethereum/wiki/Compatibility-Info-and-Build-Tips)" of this wiki. 

Other advises:
For this release we need some backports. See http://www.swiftsoftwaregroup.com/upgrade-gcc-4-7-ubuntu-12-04/ for GCC 4.7, which is required. You will need these PPAs and these libleveldb libraries:
```
sudo apt-add-repository ppa:ubuntu-sdk-team/ppa && sudo apt-add-repository ppa:apokluda/boost1.53
wget http://launchpadlibrarian.net/148520969/libleveldb-dev_1.13.0-1_amd64.deb && wget http://launchpadlibrarian.net/148520968/libleveldb1_1.13.0-1_amd64.deb && sudo dpkg -i libleveldb*1.13.0-1*deb
```
More info in the "[Compatibility Info and Build Tips](https://github.com/ethereum/cpp-ethereum/wiki/Compatibility-Info-and-Build-Tips)" of this wiki. 
