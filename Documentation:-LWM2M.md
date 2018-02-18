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

Read the LWM2M and IPSO object tutorial for instructions on how to test LWM2M. It is available here:
[LWM2M and IPSO Object Tutorial](https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-LWM2M-and-IPSO-Objects)