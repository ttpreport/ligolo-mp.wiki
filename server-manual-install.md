If [quick install](https://github.com/ttpreport/ligolo-mp/wiki/server-quick-install) didn't work as intended or you want to tweak something along the way, here's what you need to do for a completely manual installation:

## Install system dependencies

The only important dependency is `mingw` - it is required to cross-compile agent for Windows-based targets. You will need the toolchain itself, utils, headers and so on, the list is slightly different per distribution, but here's how it looks like for the most common ones:

| Distro  | Dependencies |
| ------------- | ------------- |
| Debian-based (Debian, Ubuntu, etc) | build-essential mingw-w64 binutils-mingw-w64 g++-mingw-w64  |
| Redhat-based (Fedora, CentOS, RHEL) | gcc gcc-c++ make mingw64-gcc  |
| Arch-based (Manjaro, Garuda, Blackarch) | mingw-w64-gcc mingw-w64-binutils mingw-w64-headers  |

