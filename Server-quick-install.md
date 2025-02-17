The repo includes a simple installer in a form of `install_server.sh` script, that will perform all the required steps on the most Linux systems:

* Install system dependencies
* Download latest binaries
* Set up and run systemd service

So, either run the script directly or invoke it via make:

```sh
$ sudo make install
```

The script will create the initial admin user. You can connect to the local instance by running the server binary, as it can also work as a client:

```sh
$ sudo ligolo-mp
```

Then proceed to [admin panel overview](https://github.com/ttpreport/ligolo-mp/wiki/admin-overview) or dive deeper into available [server configuration options](https://github.com/ttpreport/ligolo-mp/wiki/server-configuration).