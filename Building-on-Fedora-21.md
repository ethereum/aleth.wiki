This page is based on the [Fedora 20 install instructions](https://github.com/ethereum/cpp-ethereum/wiki/Building-on-Fedora-20) and assumes you want to build the bleeding-edge version of Ethereum on Fedora 21 (x86_64 tested).

First install the required packages and dependencies:

```
yum install git automake autoconf libtool cmake gcc gcc-c++ xkeyboard-config \
            leveldb-devel boost-devel gmp-devel cryptopp-devel miniupnpc-devel \
            qt5-qtbase-devel qt5-qtdeclarative-devel qt5-qtquick1-devel qt5-qtwebkit-devel \
            mesa-dri-drivers snappy-devel ncurses-devel readline-devel curl-devel \
            python-devel jsoncpp-devel argtable-devel
```
Build json-rpc from github as per https://github.com/ethereum/cpp-ethereum/issues/617

```
git clone https://github.com/cinemast/libjson-rpc-cpp
cd libjson-rpc-cpp
git checkout tags/v0.3.2
mkdir -p build
cd build
cmake .. && make
sudo make install
sudo ldconfig

```

Then build the client:

```
git clone https://github.com/ethereum/cpp-ethereum
cd cpp-ethereum
cmake ./
make
```

If you're updating from a previous version and you get errors when running, delete your old block chain before restarting:

```
rm -rf ~/.ethereum
```

On Fedora 20 the configuration file of alethzero and waleth (which rely on QT) is located in  `~/.config/ethereum/alethzero.conf` and `~/.config/ethereum/walleth.conf` respectively

You might then [[Configure a Server]].

Once done, you can run your Ethereum client with `./alethzero/alethzero`.