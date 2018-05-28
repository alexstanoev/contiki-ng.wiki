We provide a Docker image for Contiki-NG hosted on DuckerHub, as `simonduq/contiki-ng`.
The `Dockerfile` can be found in the Contiki-NG repository under `tools/docker`.
As all Continuous Integration tests in Travis are run in a Docker container, it is easy to reproduce the testing environment locally via Docker.

# Setup

To get started, install Docker. On Ubuntu for instance (you'll need set up the repository; see [install-docker-ce] for details):
```bash
$ sudo apt-get install docker-ce
```

Make sure your user is added to the unix group `docker`:
```bash
sudo usermod -aG docker <your-user>
```

Log out, and log in again.
Then, download the Contiki-NG image:
```bash
$ docker pull simonduq/contiki-ng
```

This will automatically download `simonduq/contiki-ng:latest`, which is the image used in Travis and which we recommend for development.
The image is meant for use with Contiki-NG as a bind mount, which means you make the Contiki-NG repository on the host accessible from inside the container.
This way, you can work on the codebase using host tools / editors, and build/run commands on the same codebase from the container.
If you do not have it already, you need to check out Contiki-NG:
```bash
$ git clone https://github.com/contiki-ng/contiki-ng.git
$ cd contiki-ng
$ git submodule update --init --recursive
```

Then, it is a good idea to create an alias that will help start docker with all required options.
On Linux, you can add the following to `~/.profile`:
```bash
export CNG_PATH=<absolute-path-to-your-contiki-ng>
alias contiker="docker run --privileged --mount type=bind,source=$CNG_PATH,destination=/home/user/contiki-ng -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix -v /dev/bus/usb:/dev/bus/usb -ti simonduq/contiki-ng"
```

# Usage

To start a bash inside a new container, simply type:
```bash
$ contiker
```

You will be under `/home/user/contiki-ng` in the container, which is mapped to your local copy of Contiki-NG.
To exit a container, use `exit`.

From the container, you can directly go to an example project and build it (see [tutorial:hello-world]).
It is also possible to run CI tests, e.g.:
```bash
$ cd tests/14-rpl-lite
$ make 01-rpl-up-route.testlog
Running test 01-rpl-up-route with random Seed 1.................... OK
```

You can even start Cooja from the container:
```bash
$ cd tools/cooja
$ ant
```

Or use the shortcut located in the home directory:
```bash
$ ~/cooja
```

Or directly from the host (outside the container)
```bash
$ contiker cooja
```

It is also possible start a container to just run one command, e.g.:
```bash
$ contiker bash -c ls
```

To run a CI test:
```bash
$ contiker bash -c "make -C tests/14-rpl-lite 01-rpl-up-route.testlog"
```

If you need multiple terminal sessions within a given container, e.g. to run a tunslip6 on one and other commands on another one, you can simply install and use `tmux` or `screen` in the container using `apt-get`. 
The user has `sudo` rights with no password (obviously sandboxed in the container).

# Standalone image

In addition to the default image, we provide a tag `standalone` which is intended for use without a bind mount, but rather contains its own Contiki-NG copy. A downside is that it becomes then impossible to edit the codebase directly from the host. To download this image, use:
```bash
$ sudo docker pull simonduq/contiki-ng:standalone
```

# On Windows

Testing only on Windows 10. To get started, install Docker. On Windows for instance (see [install-windows-docker-ce] for details):
1. Install VcXsrv v1.19.6.0 ([download-vcxsrv])
2. Open PowerShell and set variable for DISPLAY
```
PS> Set-Variable -name DISPLAY <YOUR_LOCAL_IP:0.0>
```
3. Running your docker
```
PS> docker run --privileged --mount type=bind,source=/d/contiki-ng,destination=/
home/user/contiki-ng -e DISPLAY=$DISPLAY -v /d/.X11-unix:/tmp/.X11-unix -v //dev/bus/usb:/dev/bus/usb -ti simonduq/contiki-ng
```
`source=/d/contiki-ng` is your D:\contiki-ng directory on Windows contains contiki-ng repository.

[tutorial:hello-world]: https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-Hello,-World!
[install-docker-ce]: https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce
[install-windows-docker-ce]:https://docs.docker.com/docker-for-windows/install/
[download-vcxsrv]:https://sourceforge.net/projects/vcxsrv/