**Note: cpp-ethereum is still under heavy development, Please file an [issue](https://github.com/ethereum/cpp-ethereum/issues ) if you have problems with installing. For the time being most tests are done on the Ubuntu client, so this should be the most stable. The Windows client has had the least amount of tests.**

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

## Installing the Mix IDE

Mix, the developer IDE is still in its infancy and still needs a lot of work. If you are adventurous, you can try to run MIX by installing the cutting edge developer version of cpp-ethereum (see above) and then add this:
```
sudo add-apt-repository ppa:beineri/opt-qt54-trusty
sudo apt-get update
sudo apt-get install qt54-meta-full
source /opt/qt54/bin/qt54-env.sh
mix
```

## Installing an ethereum node server
To run a node server on Ubuntu, follow [these instructions](https://github.com/ethereum/cpp-ethereum/wiki/Building-on-Ubuntu#building-and-installing-a-cpp-ethereum-node-server-on-ubuntu-1404-64-bit).

# Installing cpp-ethereum on OS X

### Using Homebrew

First tap the ethereum brew:
```
brew tap ethereum/ethereum
```

For the stable version:
```
brew install ethereum
brew linkapps ethereum
```

For the latest cutting edge developer version:
```
brew reinstall ethereum --devel
brew linkapps ethereum
```

Then open `AlethZero.app`, the `Mix.app` IDE or the `Third.app` browser from your Applications folder.
You can also run `eth` (CLI) or `neth` (ncurses interface).

For options and patches, see: https://github.com/ethereum/homebrew-ethereum

### Downloading .app package directly

If you're just interested in the GUI client AlethZero without the command line interfaces, download the latest [stable](https://build.ethdev.com/builds/OSX%20C%2B%2B%20master%20branch/AlethZero-OSX-latest.tar.bz2) or [cutting edge](https://build.ethdev.com/builds/OSX%20C%2B%2B%20develop%20branch/AlethZero-OSX-latest.tar.bz2) version.

# Installing cpp-ethereum on Windows
## Using the chocolatey package
Tested on Windows 7 and Windows 8.1, installing using the [Chocolatey package for AlethZero](https://github.com/chevdor/ethereum-chocolatey) is very similar to using homebrew, apt-get and Co.

First install chocolatey. You can find a one-liner to do so at http://chocolatey.org

Finally install AlethZero in an admin shell:
```
cinst -pre alethzero
```

That´s it!

If you wish to reinstall to get the latest version on top of the previous, use:
```
cinst -pre -force alethzero
```

To uninstall:
```
cuninst alethzero
```

## Manual install
This will work on Windows 8.1. Other versions of Windows should work, but haven't been tested.

Get the [Visual C++ Redistributable Package for Visual Studio 2013](http://www.microsoft.com/en-US/download/details.aspx?id=40784). Download the 32 bit version (vcredist_x86.exe) even when you have a 64 bit Version of Windows.

Then, download the latest [stable](https://build.ethdev.com/builds/Windows%20C%2B%2B%20master%20branch/AlethZero-Win32-latest.7z) or [cutting edge](https://build.ethdev.com/builds/Windows%20C%2B%2B%20develop%20branch/AlethZero-Win32-latest.7z) binary version.

