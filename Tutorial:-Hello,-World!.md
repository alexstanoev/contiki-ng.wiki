A number of example applications for Contiki-NG are provided under `examples` in the root directory. In this tutorial, we will show how the `hello-world` example works. This classic programming example will just print "Hello, World!" to the serial port. It illustrates how processes are defined, and how to make sure that the operating system automatically starts a process after booting up. To find out how this example is implemented, visit our [Contiki-NG Programming documentation](https://github.com/sics-iot/contiki/wiki/Introduction-to-Contiki-NG-Programming).

# Running the example

Type the following commands in a shell to run the example in native mode, i.e., directly in on your workstation.

```shell
cd examples/hello-world
make TARGET=native
./hello-world.native
```

To run it on an IoT device such as the Zolertia RE-Mote, you can instead run the following shell commands.

```shell
make TARGET=zoul hello-world.upload login
```

This will first program the IoT device with the compiled system firmware, and the connect to the first available serial port. Note that you may have to make arrangements in your OS to give permission to your user to access a particular serial port.

To connect to a specific serial port (e.g., `/dev/ttyUSB3`), change the above command to

```shell
make TARGET=zoul MOTES=/dev/ttyUSB3 hello-world.upload login
```

The block below shows the output of the example when running in native mode. You first see the Contiki-NG boot messages and then a line with the string "Hello, world". After executing the application, the system will continue to run, but you will not receive any user application output. Once the only remaining user application process has exited, it will mainly be the network stack that continues to generate system activity, and it will not print anything unless debugging has been enabled. Note that the warning regarding opening the tun device can be ignored, as this example does not depend on the networking functionality.

    Contiki-3.x-3638-gc1a917a started with IPV6, RPL
    Contiki started with address 1.2.3.4.5.6.7.8
    Warning: failed to open tun device (you may be lacking permission). Running without network.
    MAC nullmac NETWORK tun6
    Tentative link-local IPv6 address fe80:0000:0000:0000:0302:0304:0506:0708
    IPv6 addresses: fd00::302:304:506:708
    fe80::302:304:506:708
    Hello, world