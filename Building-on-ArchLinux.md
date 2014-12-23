Ethereum C++ client has been built and tested in ArchLinux. Below are the instructions for building the client in Arch.

# Building for ArchLinux

## Get the required packages

These are the required packages from the official repositories:
```
sudo pacman -Sy
sudo pacman -S boost leveldb crypto++ qt5-base qt5-quick1 jsoncpp
```

These are packages that you can get from the [AUR(Arch User Repositories)](https://aur.archlinux.org/). I would suggest using [yaourt](https://wiki.archlinux.org/index.php/yaourt) or any other of the [AUR helpers](https://wiki.archlinux.org/index.php/AUR_helpers).

```
yaourt -S argtable
```

