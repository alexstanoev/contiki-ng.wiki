# Using LWM2M / IPSO objects
To make an application in Contiki-NG that enable the IPSO Object and LWM2M functionality you can 
build the example: examples/ipso-objects/example-ipso-objects.c
The platform that have most sensors available is the TI Sensortag - and that can be programmed
using the following:
```bash
$ make TARGET=srf06-cc26xx BOARD=sensortag/cc2650
```
     
Note: upload must be done via the Windows and the SmartRF tools as there is no way to program
the sensortag otherwise. You can program the IPSO object example on most platform but you will
mainly have the device object since there are no sensors on many of the other platforms.

After that your node should be trying to register with the pre-set lwm2m server address (fd00::1). If you want to register with another server you can configure that in your project-config file. The config is as below:

```c
#define LWM2M_SERVER_ADDRESS "coap://[fd00::1]"
```

If you want to enable bootstrapping you can add a define like this:

```c
#define REGISTER_WITH_LWM2M_BOOTSTRAP_SERVER 1
```

Then it will bootstrap to the specified server and from the bootstrap server it will
get the registration server to register with.

NOTE: in order to get anything registered you will need to setup a 6LoWPAN network with a border-router on
an prefix and interface address such as fd00::1/64. Then also ensure that your LWM2M server is started and
also listens on this interface (the tun interface corresponding to the 6LoWPAN network). Another option is
to set up a globally routable IPv6 network so that you can register with any IPv6 enabled LWM2M server.

Assuming that you have set up a border router with the fd00::1/64 address you should do the following:

```bash
$ wget https://hudson.eclipse.org/leshan/job/leshan/lastSuccessfulBuild/artifact/leshan-server-demo.jar
$ java -jar ./leshan-server-demo.jar
```

This will setup the leshan LWM2M server which makes it possible for your device to register.
Default address for registration is fd00::1 so the IPSO object example should register with
the leshan sever.

NOTE: on OS-X you will need to add `-lh fd00::1` to make it bind to the correct interface - otherwise
the registration will not work well.

To access the demo server go to http://localhost:8080 and you should see the registration page
of the leshan server.

## References
Here are some references to used standards and LWM2M servers.

* [OMA LWM2M](http://technical.openmobilealliance.org/Technical/technical-information/release-program/current-releases/oma-lightweightm2m-v1-0)
* [IPSO Smart Object Guidelines](http://www.ipso-alliance.org/smart-object-guidelines)
* [Wakaama LWM2M Server](https://github.com/eclipse/wakaama)
* [Leshan LWM2M Server](https://github.com/eclipse/leshan)