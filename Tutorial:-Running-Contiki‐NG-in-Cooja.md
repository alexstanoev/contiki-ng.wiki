This tutorial shows how to use Cooja, a network simulator. First, make sure you have Cooja installed (see [doc:toolchain-installation]). Make sure the right Java virtual machine is installed along with Ant, the right environment variables set, and the Cooja submodule downloaded (`git submodule update --init --recursive`).

Go to the Cooja directory, build and start it with `ant`.
Cooja will start with an empty window:
![Cooja](https://contiki-ng.github.io/images/Cooja1.png)

To create a new simulation, click on `File->New Simulation`.
Choose a name for the simulation, set other optional parameters, and click `Create`.
You should see a new empty simulation window:
![Cooja](https://contiki-ng.github.io/images/Cooja2.png)

By default, the simulation contains an number of panels:
* The 'Network' panel will show the network toplogy.
* The 'Simulation control' panel is used to start/pause/reload simulations.
* The 'Notes' panel is for your own notes.
* The 'Mote output' panel shows the serial line output of every node in the network.
* The 'Timeline' visualizes communication in the network.

There are many other views available, try for instance `Tools->Radio messages` to add a panel that shows all packets sent during a simulation.

You can save your simulation with `File->Save simulation as...`.
Cooja simluation files are have the extension `.csc`.
Many of the examples provided in Contiki-NG come with their own `.csc` file, which one can open with `File->Open simulation`.

We will proceed and create a simulation involving RPL and UDP communication. First, we need to create mote types. Go to `Motes->Add motes->Create new mote type`. Select a mote type, either `Cooja mote` or `Sky mote`.
* Cooja motes have the advantage of running as native processes inside Cooja: they are fast and not memory constrained. However, they do not simulate a mote hardware precisely, and only work on Linux.
* Sky motes have the advantage of emulating the hardware in a cycle-accurate way with MSPSim. They also work on OSX or Windows in addition to Linux.

Below, with Cooja motes:
![Cooja](https://contiki-ng.github.io/images/Cooja3.png)

Then select a Contiki-NG project. We will go to `examples/rpl-udp/udp-server.c`. Then click on `Compile`, and `Create`. A prompt will ask how many such nodes we want -- let's create just one server. Now repeat for the clients. Add a new mote type again, but this time, select `examples/rpl-udp/udp-client.c`. Add maybe 8 of them.

The nodes should now show on the Network panel. In the Network panel, explore the `view` tab to visualize things such as the Mote ID or the Radio Environment. With Radio Environment enabled, clicking on a node will show its radio range and interference range (in green and gray, respectively):
![Cooja](https://contiki-ng.github.io/images/Cooja4.png)

Now is the time to press `Start` (or `ctrl+s`) on the `Simulation control` panel!
After a little while, just pause the simulation and inspect it.
There are plenty of messages in the `Mote output` window.
At the bottom of it, you can type regexp filters.
Just type `App` and press enter to only show messages that contain `App`:
![Cooja](https://contiki-ng.github.io/images/Cooja5.png)

Great, our RPL network is running and nodes are sending requesting and responding to one another!
In the `Mote output` panel, you can click on messages, and press space.
This will synchronize the `Timeline` (and `Radio messages` panel if present) to the log message you selected.
From the timeline, double-click to get the `Mote output` to synchronize to a given point in time.

In the timeline, you can zoom in/out by holding `ctrl` and mouse scrolling.
Blue boxes show packet transmissions.
Green boxes are receptions.
Red boxes are collisions. Here we see plenty of them because nodes are in the interference range of one another (gray in the Network view).

Cooja is most useful for troubleshooting applications, do not hesitate to explore the menus, there are more tools to discover! You can also try the `.csc` files provided with some examples. Also note that many of our continuous integration tests run on Cooja. For your next contribution, consider including your own test to ensure non-regression!

[doc:toolchain-installation]: https://github.com/contiki-ng/contiki-ng/wiki/Toolchain-installation