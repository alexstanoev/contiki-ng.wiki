## OMA Lightweight M2M and IPSO Smart Objects
OMA have defined a new suggested standard for IoT or M2M devices. The OMA part is focused around bootstrap and device management but the standards define an object model that can be used by other standards to define all sorts of objects. IPSO Alliance have defined a set of IPSO Smart Objects that describe common sensors and actuators.

<img src="images/lwm2m-object-model.png" alt="LWM2M illustration" width="400px">

Each object in LWM2M has a 16-bit object id that is unique and each object can have one or multiple instances. Each of the instances also have a 16-bit id that is set when creating the instance. Each of
the instances have a number of resources defined by the object's type (object id). Resources also have a 16-bit id that is unique - each resource is of a specific type and OMA allow ints, floats, string and opaque byte arrays. OMA LWM2M defines a set of objects such as security object with security related information, server object that describe LWM2M servers - both these are typically written during the bootstrap process. Then there are objects for access control, firmware upgrade, network/connection monitoring and other management related things.

### LWM2M in Contiki-NG
In the Contik-NG we have developed a OMA LWM2M implementation on top of Erbium CoAP engine. It supports bootstrapping and works with both Leshan and Wakaama LWM2M servers. The current implementation supports TLV and JSON data format for the objects.

<img src="images/lwm2m-modules.png" alt="LWM2M illustration" width="400px">

The illustration show the LWM2M data object to the right and the implementation modules to the left. The object instance data is resource values. These can either be constants or the can be variables or callbacks if there is processing needed to create the value (sensor reading, etc). There are callbacks for all the LWM2M operations: read, write and execute.

### Creating an IPSO Object
Using the LWM2M engine and the IPSO object support it is fairly easy to create a new IPSO Object. The implementation is partly code that is used for reading out data values or setting control values or configurations. The other part is a section that set-up the data model for the object. This section is setting
values in a IPSO sensor or control struct.

**For Sensors**
An example of a temperature sensor could look like:

```c
IPSO_SENSOR(temp_sensor, 3303, read_temp_value,`
              `.max_range = 100000, /* 100 cel milli celcius */`
              `.min_range = -10000, /* -10 cel milli celcius */`
              `.unit = "Cel",`
              `.update_interval = 30`
              `);
```

Where the first argument is the name of the sensor, then the LWM2M object ID
- in this case 3303, followed by the function to call when reading out the data
and finally max, min range and unit type. After this is defined you will need
to have a function providing the temperature data.

This looks like the following snippet:

```c
static lwm2m_status_t
read_temp_value(const ipso_sensor_t *s, int32_t *value)
{
  *value = 10 * hdc_1000_sensor.value(HDC_1000_SENSOR_TYPE_TEMP);
  return LWM2M_STATUS_OK;
}
```

This examples reads out the temperature value from a HDC_1000 sensor which is
available on the CC2650 SensorTag. The value in this case should be in milli
Celsius but comes from the driver in percent so it is multiplied by 10 to get
milli Celsius.

The final piece of code needed to set this sensor up is to call an add function
to add this LWM2M object into the LWM2M engine. 

```c
ipso_sensor_add(&temp_sensor);
```

The complete IPSO object example is available as examples/ipso-objects/example-ipso-objects.c

This example includes several sensors and also a control object in the form of a LED controller.

## Testing the LWM2M / IPSO objects
For making an application in Contiki that enable the IPSO Object and LWM2M functionality you can 
build the above mentioned example, e.g. examples/ipso-objects/example-ipso-objects.c
The platform that have most sensors available is the TI Sensortag - and that can be programmed
using the following:

     > make TARGET=srf06-cc26xx BOARD=sensortag/cc2650
     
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
wget https://hudson.eclipse.org/leshan/job/leshan/lastSuccessfulBuild/artifact/leshan-server-demo.jar
java -jar ./leshan-server-demo.jar
```

This will setup the leshan LWM2M server which makes it possible for your device to register.
Default address for registration is fd00::1 so the IPSO object example should register with
the leshan sever.

NOTE: on OS-X you will need to add -lh fd00::1 to make it bind to the correct interface - otherwise
the registration will not work well.

To access the demo server go to http://localhost:8080 and you should see the registration page
of the leshan server.

## References
Here are some references to used standards and LWM2M servers.

* [OMA LWM2M](http://technical.openmobilealliance.org/Technical/technical-information/release-program/current-releases/oma-lightweightm2m-v1-0)
* [IPSO Smart Object Guidelines](http://www.ipso-alliance.org/smart-object-guidelines)
* [Wakaama LWM2M Server](https://github.com/eclipse/wakaama)
* [Leshan LWM2M Server](https://github.com/eclipse/leshan)