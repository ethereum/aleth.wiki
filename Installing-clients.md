**Note: cpp-ethereum is still under heavy development, and also the install procedure will improve over time. Please file an [issue](https://github.com/ethereum/cpp-ethereum/issues ) if you have problems with installing.**


# Installing cpp-ethereum on OS X

You can grab the latest developer version of the GUI client AlethZero from [here](http://build.ethdev.com/builds/OSX%20C%2B%2B%20develop%20branch/latest/app/)

# Installing cpp-ethereum on Ubuntu 14.04, 64 bit

For the latest stable version, do this:
```
sudo add-apt-repository ppa:ethereum/ethereum
sudo apt-get update
sudo apt-get install ethereum
```

If you want to use the latest developer version, do this:
```
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:ethereum/ethereum
sudo add-apt-repository ppa:ethereum/ethereum-dev
sudo apt-get update
```

(Note: Installing this still pulls in some unnecessary packages. See https://github.com/ethereum/ethereum-buildbot/issues/27 for status on this issue.)

Run alethzero for the GUI, eth for the CLI or neth for the ncurses interface.