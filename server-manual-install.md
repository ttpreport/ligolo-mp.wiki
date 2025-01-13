If [quick install](https://github.com/ttpreport/ligolo-mp/wiki/server-quick-install) didn't work as intended or you want to tweak something along the way, here's what you need to do for a completely manual installation:

## Install system dependencies

The only important dependency is `mingw` - it is required to cross-compile agent for Windows-based targets. You will need the toolchain itself, utils, headers and so on, the list is slightly different per distribution, but here's how it looks like for the most common ones:

| Distro  | Dependencies |
| ------------- | ------------- |
| Debian-based (Debian, Ubuntu, etc) | build-essential mingw-w64 binutils-mingw-w64 g++-mingw-w64  |
| Redhat-based (Fedora, CentOS, RHEL) | gcc gcc-c++ make mingw64-gcc  |
| Arch-based (Manjaro, Garuda, Blackarch) | mingw-w64-gcc mingw-w64-binutils mingw-w64-headers  |

## Installing binaries

Fetch pre-compiled server binary from [releases page](https://github.com/ttpreport/ligolo-mp/releases) or [build it yourself](https://github.com/ttpreport/ligolo-mp/wiki/server-build-sources).

It doesn't really matter where you put it, but let's say you put it in `/root/ligolo-mp-server`.

## Bootstrapping the server

First, unpack the assets (agent template, golang runtime, etc):

```sh
$ /root/ligolo-mp-server -unpack
```

You need to create the initial administrative user to start managing the rest, you can create it with:

```sh
$ /root/ligolo-mp-server -init-operators -operator-addr "$SERVER_ADDR:58008"
``` 

Replace `$SERVER_ADDR` with the IP of your server. It's needed only to generate the initial admin's config file, so you can set it to 127.0.0.1 to start managing locally and decide on remote admin access later.

It will tell you where to find generated admin's config file - you will need it to connect to the server later.

## Running the server

Now, everything is ready to run the server - use any service manager you prefer to run the binary with `-daemon` flag. Here's a sample systemd service config you can use:

```systemd
[Unit]
Description=Ligolo-mp
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
Restart=on-failure
RestartSec=3
User=root
ExecStart=/root/ligolo-mp-server -daemon

[Install]
WantedBy=multi-user.target
```

## Next steps

All the management is done via client interface, so you probablly want to jump into [setting up the client guide](https://github.com/ttpreport/ligolo-mp/wiki/client-quick-install) and then follow [credentials management guide](https://github.com/ttpreport/ligolo-mp/wiki/credentials) to add that admin config to the client and proceed to [admin panel overview](https://github.com/ttpreport/ligolo-mp/wiki/admin-overview) or dive deeper into available [server configuration options](https://github.com/ttpreport/ligolo-mp/wiki/server-configuration).