**Note: cpp-ethereum is still under heavy development, and also the install procedure will improve over time. Please file an [issue](https://github.com/ethereum/cpp-ethereum/issues ) if you have problems with installing. For the time being most tests are done on the Ubuntu client, so this should be the most stable. The Windows client has had the least amount of tests.**

# Installing cpp-ethereum on Ubuntu 14.04, 64 bit

For the latest stable version:
```
sudo add-apt-repository ppa:ethereum/ethereum
sudo apt-get update
sudo apt-get install ethereum
```

If you want to use the latest developer version:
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
brew tap caktux/ethereum
```

For the latest stable version:
```
brew install ethereum
brew linkapps
```

For the latest developer version:
```
brew reinstall ethereum --devel
brew linkapps
```

Then open `AlethZero.app` from your Applications folder. You can also run `eth` (CLI) or `neth` (ncurses interface).

For options and patches, see: https://github.com/caktux/homebrew-ethereum

### Downloading .app package directly

You can grab the latest developer version of the GUI client AlethZero from [build.ethdev.com](http://build.ethdev.com/builds/OSX%20C%2B%2B%20develop%20branch/latest/app/). You'll get the same client as if you used `brew reinstall ethereum --devel` from above.


# Installing cpp-ethereum on Windows

This will work on Windows 8.1. Other versions of Windows should work, but haven't been tested.

Get the [Visual C++ Redistributable Package for Visual Studio 2013](http://www.microsoft.com/en-US/download/details.aspx?id=40784). Download the 32 bit version (vcredist_x86.exe) even when you have a 64 bit Version of Windows.

Then, download the binary from [build.ethdev.com](http://build.ethdev.com/builds/Windows%20C%2B%2B%20develop%20branch/latest/app/). Unzip with 7-zip and launch alethzero

