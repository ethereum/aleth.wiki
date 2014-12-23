Ethereum C++ client has been built and tested in ArchLinux. Below are the instructions for building the client in Arch.

# Building for ArchLinux

## Get the required packages

These are the required packages from the official repositories:
```
sudo pacman -Sy
sudo pacman -S base-devel cmake scons clang llvm boost leveldb crypto++ qt5-base qt5-quick1 jsoncpp
```

These are packages that you can get from the [AUR(Arch User Repositories)](https://aur.archlinux.org/). I would suggest using [yaourt](https://wiki.archlinux.org/index.php/yaourt) or any other of the [AUR helpers](https://wiki.archlinux.org/index.php/AUR_helpers).

```
yaourt -S argtable
```

As of the writting of this document libjsonrpc-cpp in the AUR does not properly work with ethereum and as such the recommended way is to build from source. Directions for this are below:
```
git clone https://github.com/cinemast/libjson-rpc-cpp
cd libjson-rpc-cpp
git checkout b441bd3e8d8635e8220926486fe83370dbeb43c2
mkdir -p build
cd build
cmake .. && make
sudo make install
sudo ldconfig
cd ../../
```

## Building the client

The instructions for building the client from here and on are identical with Ubuntu so the reader should refer to the [relevant page](https://github.com/ethereum/cpp-ethereum/wiki/Building-on-Ubuntu#choose-your-source)

