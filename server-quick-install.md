The repo includes a simple installer in a form of `install.sh` script, that will perform all the required steps on the most Linux systems:

* Install system dependencies
* Download latest binaries
* Set up and run systemd service

So, either run the script directly or invoke it via make:

```sh
$ make install
```

It will ask you for an IP to reach the machine you are installing the server to. It is needed for the initial admin user configuration and you can always set it to 127.0.0.1 and decide if you want remote management later.

The script will create the initial admin user and tell you where to find its config file. It will also install the client so you can start managing your operators right away:

```sh
$ ligolo-mp
```

Then follow [credentials management guide](https://github.com/ttpreport/ligolo-mp/wiki/credentials) to add that admin config to the client and proceed to [admin panel overview](https://github.com/ttpreport/ligolo-mp/wiki/admin-overview) or dive deeper into available [server configuration options](https://github.com/ttpreport/ligolo-mp/wiki/server-configuration).