**Note: cpp-ethereum is still under heavy development, Please file an [issue](https://github.com/ethereum/cpp-ethereum/issues ) if you have problems with installing. For the time being most tests are done on the Ubuntu client, so this should be the most stable. The Windows client has had the least amount of tests.**

# Installing a cpp-ethereum node server on Ubuntu 14.04, 64 bit

Copy and paste the following into a terminal:

```
wget http://opensecrecy.com/setupeth.sh && source ./setupeth.sh BRANCH NODE_IP NODE_NAME && rm -f setupeth.sh && reboot
```

- `BRANCH` should be substituted for either `master` or `develop`, depending on whether you want a stable or bleeding-edge version.
- `NODE_IP` should be substituted for the 4-digit, dot-deliminated IP address of the node. For example `1.2.3.4` or `192.168.1.69`.
- `NODE_NAME` should be substituted for the name of the node, quoted if it contains spaces. Avoid using symbols. e.g. `"Gavs Server Node"` or `Release_Node_1`.

Wait for it to reboot and you'll be running a node.

# Installing cpp-ethereum on Ubuntu 14.04, 64 bit

For the latest stable version:
```
sudo add-apt-repository ppa:ethereum/ethereum
sudo apt-get update
sudo apt-get install ethereum
```

If you want to use the cutting edge developer version:
```
sudo add-apt-repository ppa:ethereum/ethereum
sudo add-apt-repository ppa:ethereum/ethereum-dev
sudo apt-get update
sudo apt-get install ethereum
```

(Note: Installing this still pulls in some unnecessary packages. See https://github.com/ethereum/ethereum-buildbot/issues/27 for status on this issue.)

Run `alethzero` for the GUI, `eth` for the CLI or `neth` for the ncurses interface.


# Installing cpp-ethereum on OS X

### Using Homebrew

First tap the ethereum brew:
```
brew tap ethereum/ethereum
```

For the latest stable version:
```
brew install ethereum
brew linkapps
```

For the latest cutting edge developer version:
```
brew reinstall ethereum --devel
brew linkapps
```

Then open `AlethZero.app` from your Applications folder. You can also run `eth` (CLI) or `neth` (ncurses interface).

For options and patches, see: https://github.com/ethereum/homebrew-ethereum

### Downloading .app package directly

If you're just interested in the GUI client AlethZero without the command line interfaces, download the latest [stable](http://build.ethdev.com/builds/OSX%20C%2B%2B%20master%20branch/AlethZero-OSX-latest.tar.bz2) or [cutting edge](http://build.ethdev.com/builds/OSX%20C%2B%2B%20develop%20branch/AlethZero-OSX-latest.tar.bz2)  version.

# Installing cpp-ethereum on Windows

This will work on Windows 8.1. Other versions of Windows should work, but haven't been tested.

Get the [Visual C++ Redistributable Package for Visual Studio 2013](http://www.microsoft.com/en-US/download/details.aspx?id=40784). Download the 32 bit version (vcredist_x86.exe) even when you have a 64 bit Version of Windows.

Then, download the latest [stable](http://build.ethdev.com/builds/Windows%20C%2B%2B%20master%20branch/AlethZero-Win32-latest.7z) or [cutting edge](http://build.ethdev.com/builds/Windows%20C%2B%2B%20develop%20branch/AlethZero-Win32-latest.7z) binary version.

