The repo includes a simple installer in a form of `install.sh` script, that will perform all the required steps on the most Linux systems:

* Install system dependencies
* Download latest binaries
* Set up and run systemd service

So, either run the script directly or invoke it via make:

```sh
$ make install
```